# Knowledge Graph Builder - Instructor Documentation

## Program Overview
This Streamlit application processes both structured and unstructured data to build interactive knowledge graphs using:
- spaCy for NLP processing
- Neo4j for graph visualization
- NLTK for text preprocessing

## Demo Video
[![Knowledge Graph Builder Demo](https://img.youtube.com/vi/D-DnR87eHxs/0.jpg)](https://youtu.be/D-DnR87eHxs?si=NCAJQu8WLtincnHM)

*Click the thumbnail above to watch the demo video*

## Example Knowledge Graph Output
![Knowledge Graph Example](./assets/graph_example.png)

*Example of the generated knowledge graph showing entities and relationships*

## Dataset Descriptions

### 1. Structured Data: `wiski_sentences.zip`
**Location:** `data/structured_data/wiki_sentences.zip`  
**Source:** Kaggle (Wikipedia Sentences Dataset)  
**Format:** ZIP containing EXCEL files  
**Contents:**
- Columns: `[sentence_id, sentence_text]`

### 2. Unstructured Data: Climate Policy Document
**Location:** `data/unstructured_data/International_Climate_Polic.txt`  
**Source:** Academia.edu (article about climate policy deadlocks)  
**Format:** TXT

## Prerequisites

### Neo4j Account
You need to create an account in Neo4j Aura to run the application

### Python Dependencies
```bash
python -m spacy download en_core_web_sm
pip install -r requirements.txt