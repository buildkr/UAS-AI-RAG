# 🧑‍💻 UAS Artificial Intelligence – RAG Pariwisata Yogyakarta

This project is a **Retrieval-Augmented Generation (RAG) system** built for the UAS Artificial Intelligence course (SI148).  
It demonstrates how to combine document retrieval with a language model to answer questions about **Indonesian tourism**, specifically Yogyakarta.

---

## 📌 Project Overview
- **Goal**: Build a RAG pipeline that can answer user queries based on official tourism documents (PDF brochures, guides).
- **Data Sources**: Tourism PDFs (e.g., *Panduan Wisata Yogyakarta 2022*, *Kuliner 2022*).
- **Pipeline**:
  1. **Upload PDF** → OCR if needed (for scanned/image-only PDFs).
  2. **Text Cleaning** → remove noise, normalize spacing.
  3. **Chunking** → split text into manageable segments.
  4. **Embedding** → convert chunks into vector representations.
  5. **Vectorstore (FAISS)** → store and retrieve relevant chunks.
  6. **LLM Generation** → answer queries using retrieved context.
  7. **Gradio Interface** → interactive Q&A app.

---

## ⚙️ Installation
Run the following in Google Colab or local environment:

```bash
pip install langchain langchain-community sentence-transformers faiss-cpu pypdf transformers accelerate pytesseract pdf2image pillow langchain-text-splitters gradio
apt-get install -y poppler-utils
