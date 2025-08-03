# MIMIC-III Clinical Chatbot using MiniLM and FAISS

This Jupyter Notebook demonstrates a clinical information retrieval chatbot built on the MIMIC-III discharge summaries using `sentence-transformers/all-MiniLM-L6-v2` for sentence embeddings and FAISS for efficient similarity search.

## Key Features
- Cleans and preprocesses MIMIC-III `NOTEEVENTS` data
- Embeds clinical notes using MiniLM sentence transformer
- Uses FAISS for fast nearest-neighbour search
- Responds to user queries with the most relevant patient notes

## Dependencies
- Python
- pandas
- transformers
- torch
- faiss-cpu
- numpy

## Dataset
MIMIC-III `NOTEEVENTS` table (restricted access, must be obtained via PhysioNet).

---

**Note:** This is a demo/research project and not intended for clinical use.
