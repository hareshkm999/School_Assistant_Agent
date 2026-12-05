# Brigade School Intelligent Agent (local RAG)

A simple private assistant for school policies, circulars, schedules, curriculum documents, and spreadsheets. It runs on your computer with open-source tools:

- **Streamlit** for the web interface
- **sentence-transformers** (`all-MiniLM-L6-v2`) for local semantic search
- **ChromaDB** for a local vector database
- **Puter AI** for answer generation in the browser (sign-in may be required)

## Setup

1. Install [Python 3.10+](https://www.python.org/downloads/).
2. In this folder, create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. Start the app:

   ```powershell
   streamlit run app.py
   ```

## Use

Upload PDF, DOCX, TXT, Markdown, CSV, XLSX, PNG, or JPG files from the sidebar, select **Index uploaded documents**, then ask a question. Every response exposes the source passages used so staff can check it.

Sia can OCR text in images, scanned PDFs, and images embedded in DOCX files. Install the open-source [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) application on the machine or deployment environment first; then run `pip install -r requirements.txt` again. Digital PDFs that already contain selectable text do not need OCR.

For Streamlit Community Cloud, `packages.txt` installs Tesseract during deployment. On Windows, install Tesseract separately and ensure the `tesseract` command is available on your system PATH.

The local vector library is stored in `school_rag_db/`. Use **Clear document library** to remove it. Scanned PDFs need OCR before they can be searched; this app indexes embedded PDF text.

## Privacy notes

The document library and search embeddings remain local. To generate each response, the selected source passages and your question are sent from the browser to Puter AI. During a conversation, the last two completed question-and-answer exchanges are kept in browser session storage and included as context in subsequent regular-answer requests. **Start new conversation** begins a fresh context. Attached-file summaries and marks analysis are not added to this conversation context. Apply your school’s access-control and data-retention policies, obtain appropriate authorization, and do not upload documents from people who have not authorized their use.

## Streamlit Community Cloud

Community Cloud can restart an app and reset its local disk. This app reconnects to its ChromaDB collection after such a restart, but its uploaded-document library is not durable there. For a production school deployment, use authenticated durable storage and a managed vector database.
