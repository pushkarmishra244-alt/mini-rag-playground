# Mini RAG Playground

A hands-on, honest demo of Retrieval-Augmented Generation: add documents, watch them get chunked and indexed, ask a question, and see BM25 retrieval return cited chunks that form an extractive answer — 100% in the browser.

**Live demo:** https://mini-rag-playground.vercel.app

## Features

- Paste your own documents or upload .txt/.md files; 3 sample docs preloaded (nothing leaves your device)
- Chunk size and overlap sliders with live index stats: documents, chunks, vocabulary, average chunk length
- Real BM25 ranking with per-chunk scores, score bars, matched terms and query highlighting
- Extractive answer built from the most relevant sentences, each with a [document, chunk #] citation
- Top-k control and example questions; graceful 'no match' handling that explains why grounding matters
- Honest note: this is a client-side teaching demo, not an LLM

## Tech stack

- Single self-contained `index.html` — vanilla HTML, CSS and JavaScript (no build step, no backend)
- Google Fonts
- `localStorage` for saving state in the browser where applicable

## How to run

Open `index.html` in any modern browser. That's it — no install, no server needed.

## Author

Pushkar Mishra · Ezsites — https://pushkar-portfolio-six.vercel.app
