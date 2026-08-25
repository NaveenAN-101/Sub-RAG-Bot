# Sub-RAG-Bot

A Retrieval-Augmented Generation (RAG) based knowledge assistant that lets you upload your own documents (PDFs, web pages) and ask questions in natural language. The system retrieves the most relevant content from your uploaded material and generates concise, citation-backed answers — grounded strictly in your documents, not the model's general knowledge.

Built to run entirely in Google Colab with a public URL via ngrok, so no local setup or hosting is required.

## Features

- **Document Upload** — Upload one or more PDFs (including scanned PDFs via OCR) to build a searchable knowledge base
- **URL Indexing** — Paste any URL in chat to index a webpage on the fly
- **Natural Language Q&A** — Ask questions in plain English; the system retrieves relevant chunks and generates an answer
- **Strict Grounding** — Every factual claim is cited with a source and page number; the model refuses to answer if the topic isn't covered in your documents
- **Calculations & Derivations** — Applies formulas, theorems, and methods found in your documents to solve new numerical problems, not just retrieve text
- **Question Generation** — Generate quiz questions, practice problems, or exam-style questions based on your uploaded material
- **Abbreviation Handling** — Understands common abbreviations (AP, GP, LCM, HCF, etc.) and expands them for better retrieval
- **LaTeX Rendering** — Math and formulas render properly using MathJax
- **Persistent Storage** — Indexed documents are saved to Google Drive and reload automatically across sessions
- **Reranking** — Uses a cross-encoder reranker on top of MMR retrieval for more accurate context selection

## Tech Stack

| Component | Technology |
|---|---|
| Backend | Flask |
| LLM | Groq (Llama 3.3 / Llama 4 Scout) |
| Embeddings | BAAI/bge-large-en-v1.5 |
| Reranker | BAAI/bge-reranker-base |
| Vector Store | FAISS |
| Document Loading | PyMuPDF (fitz) + Tesseract OCR |
| Text Splitting | LangChain RecursiveCharacterTextSplitter |
| Frontend | Vanilla HTML/CSS/JS + MathJax |
| Hosting | Google Colab + ngrok |

## How It Works

1. **Upload** — PDFs are parsed page by page; scanned pages are automatically OCR'd
2. **Chunk & Embed** — Documents are split into overlapping chunks and embedded into a FAISS vector store
3. **Retrieve** — On each query, Maximal Marginal Relevance (MMR) search fetches candidate chunks, which are then reranked by a cross-encoder for relevance
4. **Generate** — The reranked context is passed to the LLM with a strict system prompt requiring citations for every claim
5. **Verify** — If the model can't cite a source for a claim, it's instructed to say the topic isn't covered rather than guess

## Setup (Google Colab)

1. Open the notebook in Google Colab
2. Add the following to Colab Secrets (🔑 icon in sidebar):
   - `GROQ_API_KEY` — your Groq API key
   - `NGROK_TOKEN` — your ngrok auth token
3. Run all cells in order:
   - Install dependencies
   - Set environment variables
   - Mount Google Drive (for persistent storage)
   - Write `app.py` and `index.html`
   - Launch Flask + ngrok tunnel
4. Open the printed ngrok public URL in your browser

## Usage

- **Upload documents** using the sidebar drop zone (PDF only)
- **Ask questions** directly in the chat — e.g. *"Explain arithmetic progressions"*
- **Request calculations** — e.g. *"Find the 15th term of an AP with a=3, d=5"*
- **Generate questions** — e.g. *"Generate 10 practice questions on Sequences and Series"*
- **Compare concepts** — e.g. *"Compare AP and GP"*
- **Index a webpage** — paste any URL directly into the chat box

## Project Motivation

This project started from a practical need — while preparing for university exams, searching through multiple textbooks and scattered notes for specific concepts took far longer than it should have. Sub-RAG-Bot automates that search, cutting retrieval time from several minutes to a few seconds while keeping every answer traceable back to the source material.

## Limitations

- Runs on Colab's free tier — sessions are temporary and ngrok tunnels expire when the runtime disconnects
- Free ngrok accounts are limited to 5 concurrent tunnels
- Large PDFs with heavy OCR requirements may take longer to index

## Author

**Naveen Anandha Narayanan**

## License

This project is open source and available under the MIT License.
