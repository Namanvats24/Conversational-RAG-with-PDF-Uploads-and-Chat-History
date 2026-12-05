# Conversational RAG with PDF Uploads and Chat History

A Streamlit app that lets you upload one or more PDFs and chat with their content. It uses Retrieval-Augmented Generation (RAG) with LangChain, remembers the conversation per session, and answers using an LLM served by Groq.

## Features

- Upload multiple PDF files at once
- Ask questions about the PDF content in natural language
- Chat history is kept per session, so follow-up questions work
- History-aware retriever rewrites follow-up questions into standalone queries
- Local embeddings with Hugging Face (`all-MiniLM-L6-v2`)
- Vector search with ChromaDB
- Fast LLM responses via the Groq API

## Tech Stack

| Component | Tool |
|---|---|
| UI | Streamlit |
| Framework | LangChain |
| LLM | Groq (`ChatGroq`) |
| Embeddings | Hugging Face `all-MiniLM-L6-v2` |
| Vector store | ChromaDB |
| PDF loading | PyPDF |

## How It Works

1. You enter your Groq API key and upload PDFs.
2. The PDFs are read and split into chunks (5000 characters, 500 overlap).
3. Each chunk is converted to an embedding and stored in Chroma.
4. When you ask a question, the app:
   - rewrites it into a standalone question using the chat history,
   - retrieves the most relevant chunks,
   - sends the chunks plus the question to the LLM,
   - returns a concise answer and saves it to the session history.

## Project Structure

```
.
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── .env                # Environment variables (not committed)
└── README.md
```

## Prerequisites

- Python 3.9 or higher
- A Groq API key: https://console.groq.com/keys
- A Hugging Face token (optional): https://huggingface.co/settings/tokens

## Installation

1. **Clone or open the project folder**

   ```bash
   cd "conversational q&a with pdf"
   ```

2. **Create and activate a virtual environment**

   macOS / Linux:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

   Windows:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Create a `.env` file**

   ```
   HF_TOKEN=your_huggingface_token_here
   ```

## Usage

```bash
streamlit run app.py
```

Then in the browser:

1. Paste your **Groq API key** into the input box.
2. Optionally change the **Session ID** (each ID has its own chat history).
3. Upload one or more **PDF files**.
4. Type your question and read the answer.

## requirements.txt

```
streamlit
langchain
langchain-core
langchain-community
langchain-chroma
langchain-groq
langchain-huggingface
langchain-text-splitters
chromadb
sentence-transformers
pypdf
python-dotenv
```

## Configuration

| Setting | Where | Default |
|---|---|---|
| Groq API key | Entered in the app UI | none |
| `HF_TOKEN` | `.env` file | none |
| LLM model | `model_name` in `app.py` | `Gemma2-9b-It` |
| Chunk size / overlap | `RecursiveCharacterTextSplitter` | 5000 / 500 |

> **Note:** Groq retires models from time to time. If you get a "model not found" error, pick a current model from https://console.groq.com/docs/models and update `model_name` in `app.py`.

## Troubleshooting

- **`HF_TOKEN` error on startup:** make sure `.env` exists with `HF_TOKEN=...`, or remove the `os.environ['HF_TOKEN']` line (the embedding model is public).
- **Model not found:** update `model_name` as described above.
- **Module not found:** confirm the virtual environment is activated and run `pip install -r requirements.txt` again.
- **Slow first run:** the embedding model is downloaded the first time and cached afterwards.

## Security

- Never commit your `.env` file or API keys. Add this to `.gitignore`:

  ```
  venv/
  .env
  __pycache__/
  temp.pdf
  ```

## License

This project is for learning purposes. Add a license of your choice (e.g. MIT) if you plan to share it.
