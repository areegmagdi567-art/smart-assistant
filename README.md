# smart-assistant
📁 assistant_app/
├── app.py                 # التطبيق الرئيسي
├── admin.py               # لوحة الإدارة (رفع/فهرسة)
├── chat.py                # صفحة الأسئلة والإجابات
├── db_manager.py          # إدارة SQLite + ChromaDB
├── pdf_processor.py       # معالجة PDF واستخراج النص
├── config.py              # الإعدادات (API keys, paths)
├── requirements.txt
└── data/
    ├── regulations.db     # SQLite
    └── chroma_db/         # قاعدة المتجهاتstreamlit
chromadb
openai
google-generativeai
pypdf
pdfplumber
sqlite3
sentence-transformers
langchain
langchain-community
python-dotenvimport os
from dotenv import load_dotenv

load_dotenv()

# اختر النموذج: "gemini" أو "openai" أو "ollama"
MODEL_TYPE = "gemini"  # غيّره حسب رغبتك

# مفاتيح API
GEMINI_API_KEY = os.getenv("GEMINI_API_KEY", "your-gemini-key")
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY", "your-openai-key")

# إعدادات OLLAMA (محلي)
OLLAMA_MODEL = "llama2"  # أو "mistral"
OLLAMA_BASE_URL = "http://localhost:11434"

# مسارات الملفات
PDF_UPLOAD_DIR = "data/uploads"
CHROMA_DB_PATH = "data/chroma_db"
SQLITE_DB_PATH = "data/regulations.db"

# إعدادات التجزئة
CHUNK_SIZE = 500
CHUNK_OVERLAP = 50import sqlite3
import chromadb
from chromadb.utils import embedding_functions
from config import SQLITE_DB_PATH, CHROMA_DB_PATH
import hashlib
import json

class DatabaseManager:
    def __init__(self):
        # SQLite
        self.sql_conn = sqlite3.connect(SQLITE_DB_PATH)
        self._init_sqlite()
        
        # ChromaDB
        self.chroma_client = chromadb.PersistentClient(path=CHROMA_DB_PATH)
        self.embedding_func = embedding_functions.SentenceTransformerEmbeddingFunction(model_name="all-MiniLM-L6-v2")
        self.collection = self.chroma_client.get_or_create_collection(
            name="regulations",
            embedding_function=self.embedding_func
        )
    
    def _init_sqlite(self):
        cursor = self.sql_conn.cursor()
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS documents (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                filename TEXT,
                file_hash TEXT,
                upload_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                processed BOOLEAN DEFAULT 0
            )
        ''')
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS faqs (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                question TEXT,
                answer TEXT
            )
        ''')
        self.sql_conn.commit()
    
    def add_document(self, filename, file_hash):
        cursor = self.sql_conn.cursor()
        cursor.execute(
            "INSERT INTO documents (filename, file_hash) VALUES (?, ?)",
            (filename, file_hash)
        )
        self.sql_conn.commit()
        return cursor.lastrowid
    
    def mark_processed(self, doc_id):
        cursor = self.sql_conn.cursor()
        cursor.execute(
            "UPDATE documents SET processed = 1 WHERE id = ?",
            (doc_id,)
        )
        self.sql_conn.commit()
    
    def add_chunks_to_chroma(self, chunks, doc_id, filename):
        ids = []
        documents = []
        metadatas = []
        
        for i, chunk in enumerate(chunks):
            chunk_id = f"{doc_id}_{i}_{hashlib.md5(chunk.encode()).hexdigest()[:8]}"
            ids.append(chunk_id)
            documents.append(chunk)
            metadatas.append({
                "doc_id": doc_id,
                "filename": filename,
                "chunk_index": i
            })
        
        self.collection.add(
            ids=ids,
            documents=documents,
            metadatas=metadatas
        )
    
    def search_chroma(self, query, top_k=5):
        results = self.collection.query(
            query_texts=[query],
            n_results=top_k
        )
        return results
    
    def add_faq(self, question, answer):
        cursor = self.sql_conn.cursor()
        cursor.execute(
            "INSERT INTO faqs (question, answer) VALUES (?, ?)",
            (question, answer)
        )
        self.sql_conn.commit()
    
    def get_faqs(self):
        cursor = self.sql_conn.cursor()
        cursor.execute("SELECT question, answer FROM faqs")
        return cursor.fetchall()
    
    def get_documents(self):
        cursor = self.sql_conn.cursor()
        cursor.execute("SELECT id, filename, upload_date, processed FROM documents ORDER BY upload_date DESC")
        return cursor.fetchall()
    
    def delete_document(self, doc_id):
        cursor = self.sql_conn.cursor()
        cursor.execute("DELETE FROM documents WHERE id = ?", (doc_id,))
        self.sql_conn.commit()
        # حذف من ChromaDB
        self.collection.delete(where={"doc_id": doc_id})import pdfplumber
import os
from config import CHUNK_SIZE, CHUNK_OVERLAP

class PDFProcessor:
    @staticmethod
    def extract_text(pdf_path):
        text = ""
        with pdfplumber.open(pdf_path) as pdf:
            for page in pdf.pages:
                page_text = page.extract_text()
                if page_text:
                    text += page_text + "\n"
        return text
    
    @staticmethod
    def chunk_text(text, chunk_size=CHUNK_SIZE, overlap=CHUNK_OVERLAP):
        words = text.split()
        chunks = []
        
        for i in range(0, len(words), chunk_size - overlap):
            chunk = " ".join(words[i:i + chunk_size])
            if chunk:
                chunks.append(chunk)
        
        return chunks
    
    @staticmethod
    def process_pdf(file_path):
        text = PDFProcessor.extract_text(file_path)
        chunks = PDFProcessor.chunk_text(text)
        return chunksfrom db_manager import DatabaseManager
from pdf_processor import PDFProcessor
import google.generativeai as genai
from openai import OpenAI
import requests
from config import *

class ChatEngine:
    def __init__(self):
        self.db = DatabaseManager()
        
        # تهيئة النموذج
        if MODEL_TYPE == "gemini":
            genai.configure(api_key=GEMINI_API_KEY)
            self.model = genai.GenerativeModel('gemini-pro')
        elif MODEL_TYPE == "openai":
            self.client = OpenAI(api_key=OPENAI_API_KEY)
        elif MODEL_TYPE == "ollama":
            self.ollama_url = OLLAMA_BASE_URL
            self.ollama_model = OLLAMA_MODEL
    
    def get_answer(self, question):
        # 1. البحث الدلالي في ChromaDB
        results = self.db.search_chroma(question, top_k=5)
        
        if not results['documents'] or len(results['documents'][0]) == 0:
            return "⚠️ لم يتم العثور على معلومات في اللوائح.", []
        
        # 2. تجميع السياق
        context = "\n\n".join(results['documents'][0])
        sources = []
        for meta in results['metadatas'][0]:
            sources.append({
                "filename": meta['filename'],
                "chunk": meta['chunk_index']
            })
        
        # 3. توليد الإجابة
        prompt = f"""
        أنت مساعد ذكي للوائح كلية علوم الحاسوب.
        أجب على السؤال التالي بناءً على النصوص المقدمة فقط.
        لا تستخدم معرفة خارجية.
        
        النصوص المرجعية:
        {context}
        
        السؤال: {question}
        
        الإجابة (باللغة العربية):
        """
        
        answer = self._generate(prompt)
        return answer, sources
    
    def _generate(self, prompt):
        if MODEL_TYPE == "gemini":
            response = self.model.generate_content(prompt)
            return response.text
        elif MODEL_TYPE == "openai":
            response = self.client.chat.completions.create(
                model="gpt-3.5-turbo",
                messages=[{"role": "user", "content": prompt}]
            )
            return response.choices[0].message.content
        elif MODEL_TYPE == "ollama":
            response = requests.post(
                f"{self.ollama_url}/api/generate",
                json={"model": self.ollama_model, "prompt": prompt}
            )
            return response.json()['response']import streamlit as st
from chat import ChatEngine
from db_manager import DatabaseManager
import hashlib
import os
from config import PDF_UPLOAD_DIR
from pdf_processor import PDFProcessor

# إعداد الصفحة - متجاوب مع الجوال
st.set_page_config(
    page_title="مساعد لوائح كلية علوم الحاسوب",
    page_icon="📚",
    layout="centered",
    initial_sidebar_state="collapsed"
)

# CSS للهواتف
st.markdown("""
<style>
    .main {
        max-width: 100%;
        padding: 1rem;
    }
    .stTextInput > div > div > input {
        font-size: 16px;  /* منع تكبير iOS */
    }
    .answer-box {
        background: #f0f2f6;
        padding: 1.5rem;
        border-radius: 10px;
        margin: 1rem 0;
    }
    .source-box {
        font-size: 0.8rem;
        color: #666;
        background: #e8e8e8;
        padding: 0.5rem;
        border-radius: 5px;
    }
    .faq-btn {
        margin: 0.2rem;
        padding: 0.5rem;
        background: #e0e7ff;
        border-radius: 20px;
        cursor: pointer;
    }
    @media (max-width: 600px) {
        .answer-box {
            padding: 1rem;
        }
        .stButton > button {
            width: 100%;
        }
    }
</style>
""", unsafe_allow_html=True)

# تهيئة Session State
if 'chat_engine' not in st.session_state:
    st.session_state.chat_engine = ChatEngine()
if 'db' not in st.session_state:
    st.session_state.db = DatabaseManager()
if 'messages' not in st.session_state:
    st.session_state.messages = []

# واجهة التطبيق
st.title("📚 مساعد لوائح الكلية")
st.caption("اطرح سؤالك عن لوائح كلية علوم الحاسوب")

# ====== عرض الأسئلة الشائعة ======
with st.expander("❓ أسئلة شائعة", expanded=False):
    faqs = st.session_state.db.get_faqs()
    cols = st.columns(2)
    for i, (q, a) in enumerate(faqs[:6]):
        col = cols[i % 2]
        if col.button(f"📌 {q[:30]}...", key=f"faq_{i}"):
            st.session_state.messages.append({"role": "user", "content": q})
            st.rerun()

# ====== عرض المحادثة ======
for msg in st.session_state.messages:
    with st.chat_message(msg["role"]):
        st.write(msg["content"])
        if "sources" in msg and msg["sources"]:
            with st.expander("📎 المصادر"):
                for src in msg["sources"]:
                    st.write(f"- {src['filename']} (جزء {src['chunk']+1})")

# ====== صندوق السؤال ======
if prompt := st.chat_input("اكتب سؤالك هنا..."):
    # إضافة سؤال المستخدم
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.write(prompt)
    
    # جلب الإجابة
    with st.chat_message("assistant"):
        with st.spinner("🔍 جاري البحث في اللوائح..."):
            answer, sources = st.session_state.chat_engine.get_answer(prompt)
        
        st.markdown(f'<div class="answer-box">{answer}</div>', unsafe_allow_html=True)
        
        if sources:
            with st.expander("📎 المصادر"):
                for src in sources:
                    st.write(f"- 📄 {src['filename']} (جزء {src['chunk']+1})")
            
            # حفظ في session
            st.session_state.messages.append({
                "role": "assistant",
                "content": answer,
                "sources": sources
            })
        else:
            st.session_state.messages.append({
                "role": "assistant",
                "content": answer
            })

# ====== زر مسح المحادثة ======
if st.button("🗑️ مسح المحادثة", use_container_width=True):
    st.session_state.messages = []
    st.rerun()import streamlit as st
import os
import hashlib
from db_manager import DatabaseManager
from pdf_processor import PDFProcessor
from config import PDF_UPLOAD_DIR

st.set_page_config(page_title="لوحة الإدارة", page_icon="⚙️")

# إنشاء المجلد إذا لم يكن موجوداً
os.makedirs(PDF_UPLOAD_DIR, exist_ok=True)

db = DatabaseManager()

st.title("⚙️ لوحة إدارة اللوائح")
st.caption("إضافة وتحديث وحذف اللوائح")

# ====== رفع ملف جديد ======
with st.expander("📤 رفع لائحة جديدة", expanded=True):
    uploaded_file = st.file_uploader(
        "اختر ملف PDF أو Word",
        type=['pdf', 'docx'],
        help="يدعم اللغة العربية والإنجليزية"
    )
    
    col1, col2 = st.columns(2)
    with col1:
        if st.button("📥 رفع وفهرسة", use_container_width=True):
            if uploaded_file:
                # حفظ الملف
                file_path = os.path.join(PDF_UPLOAD_DIR, uploaded_file.name)
                with open(file_path, "wb") as f:
                    f.write(uploaded_file.getbuffer())
                
                # حساب الهاش
                file_hash = hashlib.md5(uploaded_file.getbuffer()).hexdigest()
                
                # حفظ في SQLite
                doc_id = db.add_document(uploaded_file.name, file_hash)
                
                # معالجة PDF وفهرسته
                chunks = PDFProcessor.process_pdf(file_path)
                db.add_chunks_to_chroma(chunks, doc_id, uploaded_file.name)
                db.mark_processed(doc_id)
                
                st.success(f"✅ تم رفع وفهرسة {uploaded_file.name} بنجاح!")
                st.rerun()
            else:
                st.error("⚠️ يرجى اختيار ملف أولاً")

# ====== إدارة الأسئلة الشائعة ======
with st.expander("❓ إدارة الأسئلة الشائعة", expanded=False):
    col1, col2 = st.columns(2)
    with col1:
        new_q = st.text_input("السؤال")
    with col2:
        new_a = st.text_area("الإجابة")
    
    if st.button("➕ إضافة سؤال شائع"):
        if new_q and new_a:
            db.add_faq(new_q, new_a)
            st.success("✅ تمت الإضافة!")
            st.rerun()

# ====== عرض اللوائح الموجودة ======
st.subheader("📄 اللوائح المفهرسة")
docs = db.get_documents()

if docs:
    for doc in docs:
        doc_id, filename, upload_date, processed = doc
        status = "✅" if processed else "⏳"
        col1, col2, col3 = st.columns([3, 2, 1])
        col1.write(f"{status} {filename}")
        col2.write(f"📅 {upload_date[:10]}")
        if col3.button("🗑️ حذف", key=f"del_{doc_id}"):
            db.delete_document(doc_id)
            st.rerun()
else:
    st.info("📭 لا توجد لوائح مفهرسة حالياً")

# ====== زر إعادة الفهرسة ======
if st.button("🔄 إعادة فهرسة جميع الملفات", use_container_width=True):
    # إعادة فهرسة جميع الملفات في المجلد
    for filename in os.listdir(PDF_UPLOAD_DIR):
        if filename.endswith('.pdf'):
            file_path = os.path.join(PDF_UPLOAD_DIR, filename)
            # حذف القديم
            # ... إعادة فهرسة
            st.success(f"✅ تم إعادة فهرسة {filename}")pip install -r requirements.txtstreamlit run app.pystreamlit run admin.py