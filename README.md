<p align="center">
  <h1 align="center">📑 Documind</h1>
  <p align="center"><strong>Your documents. Your LLM. Your machine. Zero cloud dependency.</strong></p>
  <p align="center">
    <a href="#-quickstart"><img src="https://img.shields.io/badge/get%20started-blue?style=for-the-badge" alt="Get Started"></a>
    <img src="https://img.shields.io/badge/python-3.9+-green?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9+">
    <img src="https://img.shields.io/badge/license-MIT-orange?style=for-the-badge" alt="MIT License">
    <img src="https://img.shields.io/badge/100%25-local-purple?style=for-the-badge" alt="100% Local">
  </p>
</p>

---

Documind is a privacy-first RAG (Retrieval-Augmented Generation) chatbot that lets you have natural conversations with your PDFs and web content — entirely on your own hardware. No API keys, no cloud uploads, no data leaving your machine.

Drop in a PDF, paste a URL, ask a question — Documind retrieves the most relevant passages and generates grounded answers using a local LLM through Ollama.

## 🔍 How It Works

```
┌──────────────┐     ┌──────────────────┐     ┌───────────────┐
│  PDF / URL   │────▶│  Chunk & Embed   │────▶│  FAISS Index  │
│  (your data) │     │  (LangChain)     │     │  (on disk)    │
└──────────────┘     └──────────────────┘     └───────┬───────┘
                                                      │
┌──────────────┐     ┌──────────────────┐             │
│   Answer     │◀────│  Local LLM       │◀── retrieve top-k
│              │     │  (Ollama)        │     similar chunks
└──────────────┘     └──────────────────┘
```

1. **Ingest** — Upload PDFs through the sidebar or paste website URLs. Documents are split into overlapping chunks (500 chars, 50 overlap) and embedded using the same model that generates answers.
2. **Index** — Embeddings are stored in a FAISS vector store that persists to disk, so your index survives restarts.
3. **Retrieve** — When you ask a question, the 4 most semantically similar chunks are pulled from the index.
4. **Generate** — The retrieved context + your conversation history are passed to a local LLM, which produces a concise, grounded answer.

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📄 **PDF Upload** | Drag-and-drop one or multiple PDFs — they're chunked, embedded, and indexed automatically |
| 🌐 **Website Indexing** | Paste URLs to scrape and index web pages as additional context |
| 💬 **Conversational Memory** | Chat history is maintained across messages and persisted to disk as JSON |
| 🔒 **Fully Local** | Everything runs on your machine — Ollama for the LLM, FAISS for the vector store, Streamlit for the UI |
| 🔄 **Persistent Index** | The FAISS index saves to disk so you don't re-embed documents on every restart |
| 🗑️ **One-Click Reset** | Clear conversation history and start fresh from the sidebar |

## 🏗️ Architecture

```
documind/
├── src/
│   ├── chat_ui.py          # Streamlit frontend — file upload, URL input, chat interface
│   ├── llm_rag.py          # RAG orchestrator — prompt template, retrieval chain, history
│   ├── vector_store.py     # FAISS index management — chunking, embedding, persistence
│   ├── conversation.py     # Conversation state — save/load/clear chat history as JSON
│   ├── conversation.json   # Persisted chat history
│   └── dockerfile          # Container configuration
├── resources/              # Sample documents
├── requirements.txt
└── README.md
```

**Core Components:**

- **`chat_ui.py`** — Streamlit app with sidebar for PDF uploads and URL input. Uses `st.chat_message` for a native chat experience. Handles file persistence and triggers re-indexing on new uploads.
- **`llm_rag.py`** — `LLMRAGHandler` class that ties LangChain's retrieval chain together. Maintains conversation history as a list of `HumanMessage`/`AIMessage` objects. Uses a custom `PromptTemplate` that injects retrieved context and chat history.
- **`vector_store.py`** — `VectorStore` class wrapping FAISS with `OllamaEmbeddings`. Handles document loading (PyPDF, BeautifulSoup for web), recursive text splitting, similarity search, and index persistence.
- **`conversation.py`** — `ConversationManager` for serializing LangChain message objects to/from JSON on disk.

## 🚀 Quickstart

### Prerequisites

- **Python 3.9+**
- **[Ollama](https://ollama.com)** installed and running

### Step 1 — Install Ollama & pull a model

```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh

# Pull the default model
ollama pull granite3.3

# Start it (keep this terminal open)
ollama run granite3.3
```

> 💡 You can swap `granite3.3` for any Ollama-compatible model (e.g. `llama3`, `mistral`, `phi3`). Just update the model name in `llm_rag.py` and `vector_store.py`.

### Step 2 — Clone & install

```bash
git clone https://github.com/vedantvijay/documind.git
cd documind
pip install -r requirements.txt
```

### Step 3 — Launch

```bash
cd src
streamlit run chat_ui.py
```

The app opens at `http://localhost:8501`. Upload a PDF from the sidebar and start asking questions.

### Docker (alternative)

```bash
cd src
docker build -t documind .
docker run -p 8000:8000 documind
```

> ⚠️ The container still needs access to a running Ollama instance. Point it to your host's Ollama server or run Ollama inside the container.

## 📦 Dependencies

| Package | Purpose |
|---------|---------|
| `langchain` | Orchestration framework for RAG pipeline |
| `langchain-ollama` | Ollama integration for LLM and embeddings |
| `langchain-community` | FAISS vector store and document loaders |
| `faiss-cpu` | High-speed similarity search over embeddings |
| `streamlit` | Web-based chat UI |
| `pypdf` | PDF text extraction |
| `beautifulsoup4` | HTML parsing for web page indexing |
| `ollama` | Python client for Ollama API |

## ⚙️ Configuration

Key parameters you can tweak:

| Parameter | Location | Default | Description |
|-----------|----------|---------|-------------|
| `model` | `llm_rag.py` | `granite3.3` | Ollama model for generation & embeddings |
| `chunk_size` | `vector_store.py` | `500` | Characters per document chunk |
| `chunk_overlap` | `vector_store.py` | `50` | Overlap between consecutive chunks |
| `k` | `llm_rag.py` | `4` | Number of chunks retrieved per query |
| `index_path` | `vector_store.py` | `faiss_index` | Directory for persisted FAISS index |

## 🤝 Contributing

Contributions are welcome. Fork the repo, create a feature branch, and open a pull request.

## 📄 License

MIT — see [LICENSE](LICENSE) for details.
