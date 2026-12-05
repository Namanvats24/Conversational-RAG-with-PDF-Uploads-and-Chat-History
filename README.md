<div align="center">

# 💬 Conversational RAG with PDF Uploads and Chat History

**A Streamlit app where you upload one or more PDFs and chat with them. It uses Retrieval-Augmented Generation with LangChain, remembers the conversation per session, and answers with an LLM served by Groq.**

<br>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq" />
<img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="HuggingFace" />
<img src="https://img.shields.io/badge/ChromaDB-ffb86c?style=flat-square" alt="ChromaDB" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />

</div>

---

## ✨ Features

- Upload **multiple PDF files** at once
- Ask questions about the PDF content in natural language
- **Chat history is kept per session**, so follow-up questions work
- A **history-aware retriever** rewrites follow-up questions into standalone queries
- Local embeddings with Hugging Face (`all-MiniLM-L6-v2`)
- Vector search with **ChromaDB**
- Fast LLM responses through the **Groq API**

## ⚙️ How It Works

```
PDFs -> split into chunks -> HuggingFace embeddings -> Chroma
                                                          |
Question + chat history -> standalone question -> retriever -> top chunks
                                                          |
                              chunks + question -> Groq LLM -> answer -> saved to session history
```

1. You enter your Groq API key and upload PDFs
2. The PDFs are read and split into chunks (5000 characters, 500 overlap)
3. Each chunk is converted to an embedding and stored in Chroma
4. When you ask a question, the app:
   - rewrites it into a standalone question using the chat history
   - retrieves the most relevant chunks
   - sends the chunks and the question to the LLM
   - returns a concise answer and saves it to the session history

## 🛠️ Tech Stack

| Component | Tool |
|:--|:--|
| UI | Streamlit |
| Framework | LangChain |
| LLM | Groq (`ChatGroq`) |
| Embeddings | Hugging Face `all-MiniLM-L6-v2` |
| Vector store | ChromaDB |
| PDF loading | PyPDF |

## 📁 Project Structure

```
.
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── .env                # Environment variables (not committed)
└── README.md
```

## 💻 Run Locally

Requires **Python 3.10 or newer**, a [Groq API key](https://console.groq.com/keys), and optionally a [Hugging Face token](https://huggingface.co/settings/tokens).

```bash
git clone https://github.com/Namanvats24/Conversational-RAG-PDF-Chat.git
cd Conversational-RAG-PDF-Chat

python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

Create a `.env` file:

```
HF_TOKEN=your_huggingface_token_here
```

Start the app:

```bash
streamlit run app.py
```

Then in the browser:

1. Paste your **Groq API key** into the input box
2. Optionally change the **Session ID** (each ID has its own chat history)
3. Upload one or more **PDF files**
4. Type your question and read the answer

## 🔧 Configuration

| Setting | Where | Default |
|:--|:--|:--|
| Groq API key | Entered in the app UI | none |
| `HF_TOKEN` | `.env` file | none |
| LLM model | `model_name` in `app.py` | `Gemma2-9b-It` |
| Chunk size / overlap | `RecursiveCharacterTextSplitter` | 5000 / 500 |

> Groq retires models from time to time. If you get a "model not found" error, pick a current model from https://console.groq.com/docs/models and update `model_name` in `app.py`.

## 🩺 Troubleshooting

- **`HF_TOKEN` error on startup:** make sure `.env` exists with `HF_TOKEN=...`, or remove the `os.environ['HF_TOKEN']` line (the embedding model is public)
- **Model not found:** update `model_name` as described above
- **Module not found:** confirm the virtual environment is activated, then run `pip install -r requirements.txt` again
- **Slow first run:** the embedding model is downloaded the first time and cached afterwards

## 🔒 Security

- Never commit your `.env` file or API keys. Your `.gitignore` should contain:
  ```
  venv/
  .env
  __pycache__/
  temp.pdf
  ```
- The Groq key is entered in the app and is not stored in the repo

## ⚠️ Limitations

- Chat history lives in memory for the session and is lost when the app restarts
- Answers are limited to what is in the uploaded PDFs
- Scanned (image-only) PDFs are not supported, because the text must be selectable

## 👤 Author

**Naman Vats**

[![GitHub](https://img.shields.io/badge/GitHub-Namanvats24-bd93f9?style=flat-square&logo=github&logoColor=white&labelColor=282a36)](https://github.com/Namanvats24)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Naman_Vats-ff79c6?style=flat-square&logo=linkedin&logoColor=white&labelColor=282a36)](https://www.linkedin.com/in/naman-vats-191954340)

---

<p align="center">⭐ If you like this project, give it a star! ⭐</p>
