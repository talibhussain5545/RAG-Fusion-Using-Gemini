# 🤖📄 PDF Q\&A with Gemini, HuggingFace, and LangChain

Unlock insights from your PDFs using a powerful RAG (Retrieval-Augmented Generation) pipeline that combines:

- 🧠 **LangChain** – for chunking, embedding, and retrieval
- 📚 **HuggingFace MiniLM** – for high-quality sentence embeddings
- 🧱 **ChromaDB** – for fast, persistent vector storage
- ✨ **Google Gemini API** – for generating natural language answers

---

## 🚀 What This Project Does

This app allows you to query a PDF (e.g., _How We Think.pdf_) and get precise, contextual answers using AI.

**Under the hood:**

1. 📥 Loads a PDF document
2. ✂️ Splits it into semantic chunks
3. 🧬 Embeds each chunk using HuggingFace’s `all-MiniLM-L6-v2`
4. 📚 Stores embeddings in **ChromaDB**
5. 🔍 Retrieves the most relevant chunks for your query
6. 💬 Sends them to **Gemini** for answer generation

---

## 🗂️ Project Structure

```bash
RAG-Fusion-Using-Gemini/
├── rag.py                  # Main script
├── main.py                 # Entry point (optional name)
├── How We Think.pdf        # Sample PDF
├── requirements.txt        # Dependencies
├── .env                    # Gemini API key
└── chroma_db_nccn/         # Local Chroma vector store
```

---

## ⚙️ Setup Instructions

### 🐍 Prerequisites

- Python 3.8+

### 🔧 Installation Steps

```bash
# Clone the repository
git clone https://github.com/your-username/RAG-Fusion-Using-Gemini.git
cd RAG-Fusion-Using-Gemini


# Set up a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

### 🔐 Environment Configuration

Create a `.env` file in the root directory:

```bash
echo "GEMINI_API_KEY=your_actual_api_key_here" > .env
```

You can get your API key from [Google AI Studio](https://ai.google.dev/).

---

## 📦 Dependencies

### ✅ `requirements.txt`

```txt
langchain
langchain-community
chromadb
huggingface-hub
sentence-transformers
python-dotenv
google-generativeai
PyPDF2
```

> Prefer manual installation?

```bash
pip install langchain chromadb huggingface-hub sentence-transformers \
python-dotenv google-generativeai PyPDF2
```

---

## ▶️ Running the App

Launch the script:

```bash
python main.py
```

You’ll be prompted with:

```bash
What is your Query:
```

Type your question based on the PDF’s content.

---

## 💬 Example Interaction

```bash
What is your Query: What is reflective thinking according to the author?

Gemini: Reflective thinking, as described by the author, is...
```

---

## 🧠 Behind the Scenes: Prompt Structure

Example prompt sent to Gemini:

```
## Context:
<Relevant extracted content>

## Query:
Why does the author emphasize reflective thinking?

## Instructions:
- Use ONLY the provided context to answer.
- If there’s not enough information, say so clearly.
- Answer factually and concisely.
```

---

## 📌 Environment Variable

| Variable         | Description                |
| ---------------- | -------------------------- |
| `GEMINI_API_KEY` | Your Google Gemini API Key |

---

## 🙏 Acknowledgments

- 🤗 [HuggingFace](https://huggingface.co/)
- 🔗 [LangChain](https://www.langchain.com/)
- 🔮 [Google AI / Gemini](https://ai.google.dev/)
- 🧱 [ChromaDB](https://www.trychroma.com/)
