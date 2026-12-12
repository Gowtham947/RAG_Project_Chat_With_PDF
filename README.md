# Chat with your PDF

Ask questions about a PDF in everyday language. The app finds relevant passages in the document, sends those passages and your question to a language model, and displays the answer alongside the source text it retrieved.

## Features

- Upload a PDF through a simple Streamlit interface
- Extract and split its text into overlapping chunks
- Search for passages related to a question using ChromaDB
- Ask Groq to answer using the retrieved passages
- View the answer’s source passages and retrieval distances
- Start a fresh conversation when you upload a different PDF

## How it works

1. **Read:** Extract text from the uploaded PDF with `pypdf`.
2. **Split:** Divide the text into overlapping chunks.
3. **Store:** Use ChromaDB to store the chunks and their embeddings.
4. **Search:** Retrieve up to three passages related to the question.
5. **Answer:** Send the two closest passages and the question to Groq.

## Requirements

- Python 3.10 or newer
- A Groq API key

Python packages:

```text
streamlit
pypdf
chromadb
groq
```

Save these package names in a file called `requirements.txt`.

## Setup

Install the packages:

```bash
python -m pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` in the project folder and add your Groq API key:

```toml
GROQ_API_KEY = "your-groq-api-key"
```

Keep the real key private. Add the secrets file to `.gitignore` so it is not committed to your repository:

```text
.streamlit/secrets.toml
```

## Run the app

From the project folder, run:

```bash
python -m streamlit run app.py
```

Open the local URL Streamlit prints in the terminal, upload a PDF, and ask a question.

## Limitations

- Scanned PDFs that contain page images rather than selectable text need OCR; this app does not currently perform OCR.
- Answers can still be incomplete or incorrect. Check the retrieved passages shown under **Sources**.
- ChromaDB is configured for in-memory use, so the stored document data is temporary and is not saved as a persistent database.
- The displayed match percentage is a heuristic based on the retrieval distance, not a calibrated confidence score.
