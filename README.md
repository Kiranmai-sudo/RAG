# Retrieval-Augmented Generation (RAG) Project

This repository contains hands-on implementations and experiments with Retrieval-Augmented Generation (RAG), document processing, vector search, and LLM-based question answering.

The main implementation explores how documents can be loaded, split into smaller chunks, converted into embeddings, stored in a vector database, and retrieved to provide context for an LLM-generated answer.

## Project Contents

### 1. Document Loading and Preprocessing

The notebooks explore loading and preparing documents for a RAG pipeline.

Topics include:
- Working with LangChain `Document` objects and metadata.
- Loading text files using `TextLoader` and `DirectoryLoader`.
- Loading PDF files using `PyMuPDFLoader`.
- Preparing documents for later embedding and retrieval.

Notebook: `notebook/document.ipynb`

### 2. Embeddings and Vector Storage

The implementation in the document notebook explores:
- Generating text embeddings with Sentence Transformers.
- Using the `all-MiniLM-L6-v2` embedding model.
- Storing document chunks and their embeddings in ChromaDB.
- Retrieving relevant document chunks for a user query using similarity search.

### 3. RAG Question Answering

The notebook develops a retrieval-and-generation flow:
1. Accept a user's question.
2. Retrieve relevant document chunks from the vector store.
3. Combine the retrieved text into context.
4. Send the question and context to a Groq-hosted language model.
5. Return an answer grounded in the retrieved context.

The notebook also explores additional output information, including source details, similarity-based confidence values, optional context, and query history.

### 4. Typesense Search Experiments

The `typesense.ipynb` notebook explores Typesense as a search engine and retrieval option.

Topics include:
- Creating a Typesense collection with a schema.
- Importing book records.
- Searching and sorting documents.
- Filtering and faceting search results.
- Exploring Typesense integration with LangChain and embeddings.

Notebook: `typesense.ipynb`

## Project Structure

```text
RAG/
├── notebook/
│   ├── document.ipynb
│   └── pdf_loader.ipynb
├── typesense.ipynb
├── test.txt
├── requirements.txt
├── pyproject.toml
├── uv.lock
├── .gitignore
└── README.md
```

## Technologies Used

- Python
- LangChain
- Sentence Transformers
- ChromaDB
- Groq
- PyMuPDF
- PyPDF
- Typesense
- Jupyter Notebook
- python-dotenv

## Setup

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd RAG
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API credentials

Some notebook examples use external services and require API credentials.

Create a local `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
TYPESENSE_API_KEY=your_typesense_api_key
TYPESENSE_HOST=your_typesense_host
```

Load the values in Python with `python-dotenv`:

```python
import os
from dotenv import load_dotenv

load_dotenv()

groq_api_key = os.getenv("GROQ_API_KEY")
typesense_api_key = os.getenv("TYPESENSE_API_KEY")
typesense_host = os.getenv("TYPESENSE_HOST")
```

Do not commit `.env` files or API keys to GitHub. Before publishing, ensure that notebooks do not contain real credentials and rotate any credentials that have already been exposed.

## Running the Notebooks

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebooks in the `notebook/` directory and run their cells in order. The Typesense experiments are in the root-level `typesense.ipynb` notebook.

Some notebook cells use example files and folders such as `sample.pdf`, `data/text_files/`, `data/pdf/`, and `books.jsonl`. Make sure the required input files are available at the paths used by the notebook before running those cells.

## Notes

- This repository is a learning and experimentation project; the notebooks contain step-by-step explorations and examples.
- External API access and model availability depend on the credentials and services configured in your environment.
