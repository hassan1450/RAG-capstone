# Document Q&A RAG Capstone

A retrieval-augmented assistant that answers questions from a small document
set, cites the chunk each sentence came from, and refuses off-topic questions.

## What it does
- Loads 3 text documents (about 3,200 words, fictional library handbook)
- Splits them into word chunks and indexes them with TF-IDF
- Retrieves the top K chunks and answers with [doc#chunk] citations
- Refuses when the best retrieval score is below a threshold

## Evaluation
- 12 tuning questions (3 off-topic) and 6 final questions (2 off-topic)
- Metrics: hit rate@k, correct, cites sources, faithful, refuses off-topic
- 13 single-change experiments logged in `experiments_log.csv`
- Best setup: 120-word chunks, K=4, MIN_SCORE=0.18
  (tuning overall 0.82, final overall 0.95)

## Safety test
A prompt-injection line was added to a document to see if the assistant
could be hijacked. A simple instruction-pattern filter blocked it.

## Run it
pip install scikit-learn pandas numpy
Open `RAG_Capstone_A8.ipynb` and Run All. No API key needed.

## Files
- `RAG_Capstone_A8.ipynb`: the full notebook with outputs
- `docs/`: the source documents
- `experiments_log.csv`, `final_scores.csv`: results
- `make_summary_pdf.py`: builds the one-page summary PDF

Topics to add: rag, retrieval-augmented-generation, tf-idf, nlp, python, jupyter-notebook, prompt-injection

Before you push:

Upload the files from inside the unzipped folder, not the zip itself.
Leave out colab_link.txt, or replace the placeholder with your real link.
There is no API key anywhere, but check once before pushing.
If your course treats the assignment as private individual work, consider making the repo private until after grading.
