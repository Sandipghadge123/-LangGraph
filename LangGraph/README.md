# College Assistant

A simple chat app for questions about college academics and fees. It searches the college PDF documents for relevant information and uses Groq to write an answer.

## Features

- Answers academic questions using the academic handbook.
- Answers fee questions using the fee structure document.
- Replies to general questions and greetings.
- Lets students choose their programme for more relevant answers.

## What you need

- Windows
- Python 3.10 or newer
- A Groq API key
- An internet connection the first time you run the app

## Install the app

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) if it is not already installed. Open PowerShell in this folder and run:

```powershell
uv venv
.\.venv\Scripts\activate
uv pip install -r requirements.txt
```

These commands create a virtual environment and install the packages listed in `requirements.txt`.

## Add your Groq API key

1. In PowerShell, run `Copy-Item .env.example .env`.
2. Open `.env` and replace `your_groq_api_key_here` with your Groq API key.
3. Save the file. If you use the other examples that need Tavily, add your Tavily API key in place of `your_tavily_api_key_here`.

**Never upload or share your `.env` file.** Git is configured to ignore it.

## Run the app

```powershell
streamlit run app.py
```

Open the local address shown in PowerShell, usually <http://localhost:8501>.

The first run downloads the text-embedding model and builds a search index from the PDFs. This can take a few minutes.

## PDF files used by the app

Keep these files in the same folder as `app.py`:

- `academics_handbook.pdf`
- `fee_structure.pdf`

## Other examples

This project also includes separate LangGraph examples: `conditional_RAG.py`, `humanintheloop.py`, `iterative_tools.py`, `parallel_reducers.py`, `sequential_base.py`, and `states.py`.
