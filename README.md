# 🤖 StudyBuddy AI

**Ask questions about your study material — and get answers grounded in your own document.**

StudyBuddy AI is a document question-answering web app built with **retrieval-augmented generation (RAG)**. Upload lecture notes, a textbook chapter or any study document, then chat with it: the app retrieves the most relevant passages and uses an LLM to answer from that content, instead of guessing.

▶️ **Live demo:** [devojeet12422.github.io/studybuddy.html](https://devojeet12422.github.io/studybuddy.html) — paste notes, ask questions, see source passages. (Browser demo uses extractive retrieval; the full app below adds PDF/DOCX upload and Groq LLM answers.)

Built by [Devojeet Dey](https://github.com/devojeet12422) · [Portfolio](https://devojeet12422.github.io/)

---

## ✨ Features

- 📄 **Upload PDF, DOCX or TXT** study material
- 🔍 **RAG pipeline** — documents are split into overlapping chunks (1,200 characters, 200 overlap), indexed with **TF-IDF**, and the top 5 most relevant passages are retrieved with **cosine similarity**
- 💬 **Chat interface** with conversation history, powered by Streamlit
- 🧠 **LLM answers via the Groq API** (OpenAI-compatible client), grounded in the retrieved passages
- 📑 **Page-aware chunks** — retrieved passages keep track of which page they came from
- 🎨 Animated welcome screen with a daily motivational quote

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| UI | Streamlit |
| Document parsing | pypdf, python-docx |
| Retrieval | scikit-learn (TF-IDF + cosine similarity) |
| LLM | Groq API (`openai/gpt-oss-20b`) via the OpenAI Python client |
| Config | python-dotenv / Streamlit Secrets |

## 🏗️ How It Works

```
Upload document (PDF / DOCX / TXT)
        │
        ▼
Extract text page by page  ──►  Split into overlapping chunks
        │
        ▼
Build TF-IDF index over chunks
        │
        ▼
User asks a question ──► Retrieve top-5 relevant passages
        │
        ▼
Groq LLM answers using the retrieved context
```

## 🚀 Run It Locally

```bash
git clone https://github.com/devojeet12422/StudyBuddy-AI.git
cd StudyBuddy-AI/StudyBuddy
pip install -r requirements.txt
```

Add your Groq API key — either in a `.env` file in the `StudyBuddy/` folder:

```env
GROQ_API_KEY=your_groq_api_key_here
```

…or, when deploying on Streamlit Community Cloud, in **App settings → Secrets** as `GROQ_API_KEY`.

Then start the app:

```bash
streamlit run app.py
```

> 🔑 Get a free Groq API key at [console.groq.com](https://console.groq.com/). Never commit your real key to GitHub — `.env` is already in `.gitignore`.

## 📂 Project Structure

```
StudyBuddy-AI/
├── README.md
└── StudyBuddy/
    ├── app.py            # Streamlit UI, file upload, chat flow
    ├── rag_engine.py     # Chunking, TF-IDF index, passage retrieval
    ├── groq_client.py    # Groq LLM client (key from env / Streamlit Secrets)
    └── requirements.txt
```

## 🔭 Roadmap

- [ ] Show source passages and page numbers alongside each answer
- [ ] Support multiple documents in one session
- [ ] Swap TF-IDF for embedding-based retrieval and compare answer quality
- [ ] Add flashcards / quiz generation from the uploaded material
- [x] Deploy a public live demo

## 📄 Licence

MIT — see [LICENSE](LICENSE).
