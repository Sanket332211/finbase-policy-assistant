# FinBase Policy Assistant

A Python customer support app that answers questions from the six FinBase PDFs included in the NxtWave assessment. Each answer links to the PDF and page containing its evidence.

## Run locally

Use Python 3.11 or later.

```sh
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS or Linux
# source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000. The six source PDFs are in `data/`. The app builds the index on startup.

For the full model-assisted RAG path, set `GEMINI_API_KEY` in the server environment before running the app. In PowerShell use `$env:GEMINI_API_KEY = '<your key>'`. Optionally set `GEMINI_MODEL` to an available Gemini model ID. It defaults to `gemini-2.5-flash`. Keep the key on the server. Model mode sends the current question, contextual follow-up text when applicable, and retrieved passages to Gemini.

The app also runs offline in extractive mode. The UI identifies which evidence selection path was used.

## Architecture

```text
FinBase PDFs -> pypdf -> cleanup and chunking -> word and character TF-IDF
                         |                              |
                         +-- PDF, page, section         v
Question + follow-up topic -> cosine search over sparse matrices
                            -> relevance checks + deduplication -> top 5
                            -> Gemini evidence selection or local top passage
                            -> validated excerpts + PDF page links
```

- **Ingestion.** Page boundaries stay intact for citation accuracy. The parser drops table-of-contents links, normalizes the currency placeholder, splits at headings and bullets, and separates worked FAQ questions from their answers. FAQ question text is indexed for retrieval. The app displays the answer excerpt.
- **Embedding and vector store.** Scikit-learn fits normalized word unigram/bigram TF-IDF and character 3–5-gram TF-IDF. The vector store is two in-memory CSR sparse matrices aligned to passage metadata. Sparse dot products compute cosine similarity. This is inexpensive and reproducible for six documents. Semantic paraphrases with little vocabulary overlap are a known weakness.
- **Retrieval.** A 65/35 word and character weighted score favors exact terms and still tolerates some variation. Domain aliases cover common terms such as FD and forex. A numeric-intent boost, minimum overlap, relevance threshold and duplicate suppression improve the candidate set. Scores are ranking signals and can exceed the original cosine scale after boosting.
- **LLM grounding.** Gemini selects up to three evidence IDs using a constrained prompt, with an empty list for insufficient context. The server validates all IDs and renders exact excerpts from the selected passages. This design reduces invented figures and citations. It trades away fluent synthesis and cannot guarantee that the model will select the correct excerpt. Provider errors fall back to local evidence retrieval.
- **Follow-ups.** The client sends the last successful standalone question for common follow-up phrasing. Chat history is held in the current tab. The API is stateless.
- **Known gaps.** Sparse matching and local abstention can miss paraphrases or retrieve incidental mentions. PDF tables that flatten across page boundaries may lose row context. Multi-part questions may need to be asked separately. The app documents policy and has no access to individual account activity.

## API

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/` | Chat interface |
| GET | `/health` | Readiness and indexed passage count |
| POST | `/api/ask` | JSON with `question` and optional `previous_question`, each up to 500 characters |
| GET | `/sources/sample_2.pdf` | Source document. Add `#page=2` in the browser to jump to page 2 |

```json
{"question":"What are the video KYC operating hours?"}
```

A successful response includes `answer`, `sources`, and `mode`. Each source includes its numeric ID, file name, title, page, section, excerpt, and ranking score. Modes are `llm`, `extractive`, and `abstained`. Invalid input returns HTTP 400 and an `error` message.

## Evaluation

Run `python evaluate.py`. The manually labeled smoke set contains one answerable question per PDF plus an unrelated question and an unsupported in-domain question. It checks that the expected answer appears, the expected source contains the answer, and displayed claims exactly match the cited excerpt. The check for groundedness is mechanical and does not measure entailment or completeness.

| Local metric | Result |
| --- | --- |
| Passage hit rate at 5 | 6/6 answerable |
| Answer or abstention correctness | 8/8 |
| Exact excerpt and reachable PDF, or clean abstention | 8/8 |
| Expected answer-bearing PDF cited | 6/6 answerable |

This is a development smoke set. For an independent evaluation, label questions across policy pages, held-out paraphrases, follow-ups, ambiguous intents, unavailable information, and multi-document cases. Use `python evaluate.py --llm` with a valid key to log the hosted mode for each case. A fallback is reported as extractive.

## Deployment

The repository includes a Render Blueprint for a Python web service. Push the project files and assessment PDFs to a GitHub repository accessible to the reviewer and your host, then connect that repository as a Render Blueprint. Set `GEMINI_API_KEY` at deployment. The service uses Gunicorn and checks `/health`. Verify the public HTTPS app, one cited answer, one abstention, and that the tested answer reports model-selected sources. Confirm you may share the assessment PDFs through the deployed source links before publishing.

The final submission calls for the GitHub repository link, the public application URL, and the explanation video. See `WALKTHROUGH.md` for a recording script.
