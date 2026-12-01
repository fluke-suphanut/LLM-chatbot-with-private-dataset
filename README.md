# LLM Chatbot with Private Dataset

> A Streamlit chatbot for Thai-speaking users that answers health questions with retrieval-augmented generation (RAG) over Agnos Health forum posts, using Llama 3 through Ollama.

## Overview

LLM Chatbot with Private Dataset is a Streamlit chatbot that answers health questions with retrieval-augmented generation (RAG) over posts from the Agnos Health forum, using Llama 3 through Ollama.

## Objectives

The project builds an LLM chatbot on top of its own dataset of Agnos Health forum posts. RAG lets the chatbot find related posts and answer from them, and show where each answer came from.

## Key Features

- **Scraper.** `Collection&Preprocessing.py` reads the Agnos Health forum index page (https://www.agnoshealth.com/forums), collects the links that start with `/forums/`, and downloads each page. For each page it saves the URL, the first `<h1>` as the title, and the text of all `<div>` elements as the content. It writes the result to `agnos_forum_posts.json`. You run it by hand.
- **Indexing.** `Embedding&lndexing.py` creates one embedding per post (title plus content) with the `all-MiniLM-L6-v2` model. It stores the vectors in a FAISS flat L2 index (`vector_index/faiss_index.idx`) and copies the posts to `vector_index/metadata.json`.
- **Chat app.** `Search_QA.py` is a Streamlit chat interface:
  - **Question rewrite.** The LLM rewrites your latest question into one complete search question, based on the recent chat history. If this step fails, the app uses your original question.
  - **Retrieval.** The app embeds the question and gets the closest posts from FAISS.
  - **Answer.** The LLM answers from the retrieved posts and the last 6 chat messages.
  - **References.** Under the new answer, an expander shows the title and link of each retrieved post.
  - **Multi-turn chat.** The app keeps the chat history for the session.
- **Answer rules.** The system prompt tells the model to:
  - answer in Thai only, short and clear
  - use only the retrieved context
  - say so when the context is not enough, and suggest a doctor visit when needed
  - avoid specific diagnoses, and name a drug only if the context names it
  - warn the user to see a doctor for dangerous symptoms
- **Startup checks.** The app stops with an error if the index files are missing or if it cannot reach Ollama.

## Architecture

The project has three scripts. They share data through files, not imports.

```text
Collection&Preprocessing.py  forum pages -> agnos_forum_posts.json
Embedding&lndexing.py        agnos_forum_posts.json -> vector_index/faiss_index.idx
                                                     + vector_index/metadata.json
Search_QA.py                 vector_index/ + Ollama HTTP API -> Streamlit chat
```

`Search_QA.py` calls the Ollama HTTP API directly with `requests` (`/api/tags` for the startup check, `/api/generate` for the rewrite and the answer).

## System Workflow

1. **User input.** You type a question in the chat box `พิมพ์คำถาม` ("Type a question").
2. **Retriever.** The app finds related posts in the vector database.
3. **LLM generation.** Llama 3 writes the answer.
4. **Response and references.** The app shows the answer and the source posts under `แหล่งอ้างอิง` ("References").

## Tech Stack

- Python
- Streamlit (chat UI)
- Ollama with Llama 3 8B (`llama3:8b`)
- `sentence-transformers` with `all-MiniLM-L6-v2` (embeddings)
- FAISS (`faiss-cpu`) (vector search)
- Requests and Beautiful Soup (scraper)
- NumPy

## Quick Start

Run all commands from the repository root. The scripts use relative paths.

1. Clone the repository:

   ```bash
   git clone https://github.com/fluke-suphanut/LLM-chatbot-with-private-dataset.git
   cd LLM-chatbot-with-private-dataset
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate      # macOS or Linux
   venv\Scripts\activate         # Windows
   ```

3. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Install Ollama from https://ollama.com/download, start it, and download Llama 3 8B:

   ```bash
   ollama pull llama3:8b
   ```

5. Optional: collect the forum posts again and rebuild the index. The repository already includes `agnos_forum_posts.json` and `vector_index/`. The scraper overwrites `agnos_forum_posts.json`. Quote the file names, because they contain `&`:

   ```bash
   python "Collection&Preprocessing.py"
   python "Embedding&lndexing.py"
   ```

6. Start the chatbot:

   ```bash
   streamlit run Search_QA.py
   ```

## Configuration

### Environment variables

| Name | Default | Use |
| --- | --- | --- |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama server address |
| `OLLAMA_MODEL` | `llama3:8b` | Default model name in the sidebar |

### Sidebar settings

| Setting | Label in the app | Range | Default |
| --- | --- | --- | --- |
| Number of retrieved posts | `จำนวนเอกสารอ้างอิง` ("Number of reference documents") | 1 to 5 | 2 |
| Characters kept per post | `ตัดความยาวต่อเอกสาร` ("Cut length per document") | 300 to 2000 | 700 |
| Ollama model | `Ollama model` | any model name | `llama3:8b` |
| Clear chat history | `ล้างประวัติการคุย` ("Clear chat history") | button | |

## Usage

This example is made up. The app shows Thai text; the English meaning is shown here.

**You type:** "I have had a sore throat and a mild fever for two days. What should I do?"

**The chatbot answers (in Thai):** "A sore throat with a mild fever is often caused by a common cold. Rest, drink enough water, and watch your temperature. If the fever gets higher, you have trouble breathing, or the symptoms last more than a few days, see a doctor."

**References (expander):**

1. A forum post title, linked to its page on agnoshealth.com
2. A second forum post title, linked to its page

## Project Structure

```text
Collection&Preprocessing.py  Scrapes forum pages into agnos_forum_posts.json
Embedding&lndexing.py        Builds the FAISS index and metadata.json
Search_QA.py                 Streamlit chat app
agnos_forum_posts.json       Scraped forum pages (dataset)
vector_index/                faiss_index.idx and metadata.json
requirements.txt             Python packages
docs/banner.png              Banner image (not shown in this README)
```

The indexing script name has a lowercase `l` in place of the `I` in "Indexing": `Embedding&lndexing.py`.

## Testing & Evaluation

This repo has no automated tests, no evaluation script, and no CI configuration.

## Deployment

There is no deployment setup. The app runs locally with `streamlit run Search_QA.py`.

## Monitoring & Observability

The app has no logging setup. It shows its startup errors in the Streamlit page. The scraper and the indexing script print their progress to the console in Thai.

## Security

- The app has no login and stores no secrets. It reads only `OLLAMA_URL` and `OLLAMA_MODEL` from the environment.
- Chat history stays in the Streamlit session. The app does not write it to disk.
- The answers are not medical advice. They come from forum posts and an LLM.

## Troubleshooting

| Message or symptom | Fix |
| --- | --- |
| `ไม่พบไฟล์` ("File not found") at startup | `vector_index/faiss_index.idx` or `vector_index/metadata.json` is missing. Run `python "Embedding&lndexing.py"` from the repository root. |
| `ต่อ Ollama ไม่ได้ที่ ...` ("Cannot connect to Ollama at ...") at startup | Start Ollama, or set `OLLAMA_URL` to the address where it runs. |
| A raw error appears instead of an answer | The answer request to Ollama failed. Check that the model in the sidebar is pulled (`ollama pull llama3:8b`). |
| A script fails with `can't open file` or `command not found` | The file names contain `&`. Quote them, as in [Quick Start](#quick-start), and run from the repository root. |

## Known Limitations

- The dataset is small: 25 pages. 12 titles are search-result headings and 10 are "No Title", because the scraper takes the first `<h1>` on each page.
- The scraper keeps all `<div>` text, so each post starts with the site menu text. The app sends only the first 700 characters per post by default, so much of that text can be menu text.
- Each post is one vector. Long posts are not split into chunks.
- `all-MiniLM-L6-v2` was trained mainly on English text. Search on Thai text can return weak matches.
- The scraper reads only the links on the forum index page. It has no request timeout and no delay between requests.
- The indexing script skips posts without content, but `metadata.json` keeps all posts. If a post has no content, the index positions and the metadata no longer match.
- The prompt tells the model to answer only in Thai.
- If the answer request to Ollama fails, the app shows the raw error.
- The answers are not medical advice. They come from forum posts and an LLM.
- `requirements.txt` has no version pins. It lists `ollama` and `tqdm`, which the code does not import.

## Contributing

This is a personal project. Open an issue to report a bug or suggest a change.

## Documentation

- Portfolio: https://suphanut.pages.dev
- Data source: the Agnos Health forum (https://www.agnoshealth.com/forums).

## License & Ownership

This repository has no licence file, so default copyright applies.

Maintained by fluke-suphanut.

`agnos_forum_posts.json` and `vector_index/metadata.json` contain text scraped from the Agnos Health forum (https://www.agnoshealth.com/forums). That content belongs to Agnos Health and to the forum users who wrote it. This repository's copyright does not cover it. Check the Agnos Health terms before you reuse it.
