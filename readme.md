 KG-RAG ULTRA — AI Tutor (Offline, GPU Accelerated)

An offline Personal Tutor built with RAG + Knowledge-Graph + Vision + Local LLM.

This project converts your entire syllabus/PDFs into an intelligent tutor that can:

Answer questions from your books

Generate MCQs

Predict exam questions

Summarize notes

Explain images

Retrieve graphs + connections

Run 100% offline on GPU 

🖼️ 📍 HOME PAGE (PLACEHOLDER — Add Screenshot Here)

📌 Add your first page screenshot here

<br><br><br>

💬 📍 ASK TUTOR PAGE (PLACEHOLDER — Add Screenshot)

📌 Add screenshot of chat system where you ask questions

<br><br><br>

🖼️ 📍 PDF IMAGES PAGE (PLACEHOLDER — Add Screenshot)

📌 Add screenshot of extracted images gallery

<br><br><br>

🧠 📍 KNOWLEDGE GRAPH PAGE (PLACEHOLDER — Add Screenshot)

📌 Add screenshot of KG Viewer graph

<br><br><br>

📝 📍 NOTES SUMMARY PAGE (PLACEHOLDER — Add Screenshot)

📌 Add summary/notes screenshot

<br><br><br>

📜 📍 QUESTION GENERATOR PAGE (PLACEHOLDER — Add Screenshot)

📌 Add MCQ generator screenshot

<br><br><br>

🕘 📍 HISTORY PAGE (PLACEHOLDER — Add Screenshot)

📌 Add screenshot of history UI

<br><br><br>

🎯 FEATURES
✅ 1. PDF Ingestion Engine

Extracts:

Full text

Images

Tables

Builds syllabus keywords

Converts content into chunks for embedding

👉 Powered by PyMuPDF + pdfplumber

✅ 2. Hybrid RAG (Vector + KG)

Search pipeline:

Text Embeddings → all-MiniLM-L12-v2

Image Embeddings → SigLIP

Knowledge Graph Traversal

Weighted hybrid scoring

✅ 3. Offline LLM (GGUF)

Local LLM runs on GPU using:

llama-cpp-python

Phi-3-mini-4K-Instruct (Q6_K recommended)

✅ 4. Knowledge Graph Engine

Node extraction from text

Relationship graph

Visual plot

KG-aware retrieval

✅ 5. Question Generator

Generate:

MCQs

Fill-in-the-blank

Short answer questions

✅ 6. Exam Predictor

Creates a full predicted exam paper using RAG + KG context.

✅ 7. Notes Summarizer

Clusters the syllabus via KMeans and generates structured notes.

✅ 8. Memory System

Stores:

Questions

Answers

Timestamps

For "History Page".

❌ Settings Page (Coming Soon)

Currently disabled.

📁 Project Folder Structure
kg_rag_ultra/
│
├── data/
│   ├── raw_pdfs/
│   ├── images/
│   ├── cache/
│   └── lancedb/
│
├── models/
│   ├── llm/                # tutor.gguf here
│   └── embeddings/
│       ├── model/          # all-MiniLM-L12-v2
│       └── siglip/         # google/siglip-base-patch16-384
│
├── src/
│   ├── 01_ingest.py
│   ├── 02_embeddings.py
│   ├── 03_build_index.py
│   ├── 04_retriever.py
│   ├── 05_kg_navigator.py
│   ├── 06_answer_builder.py
│   ├── 07_question_generator.py
│   ├── 08_exam_predictor.py
│   ├── 09_notes_summarizer.py
│   ├── 10_memory.py
│   ├── config.py
│   └── utils.py
│
├── gui/
│   ├── advanced_ui.py
│   ├── pdf_images_page.py
│   ├── kg_viewer_page.py
│   └── theme.qss
│
└── run.py

🚀 Features
✅ 1. PDF → Chunk → Embedding Pipeline

Extracts clean text

Splits intelligently using semantic chunking

Generates:

Text embeddings (all-MiniLM-L12-v2)

Image embeddings (Google SigLIP)

✅ 2. Knowledge-Graph Powered Retrieval

Builds KG relations automatically:

Entities

Semantic relations

Cross-chunk linking

Graph-aware retrieval

✅ 3. LLM-Based Answer Builder

Uses local GGUF model (tutor.gguf) for:

Answer generation

Context understanding

Multi-turn reasoning

✅ 4. Question Generator (Tutor Mode)

Automatically generates:

MCQs

Short/Long Questions

Concept checks

Bloom-taxonomy based questions

✅ 5. Exam Predictor

Predicts:

Important chapters

Likely exam questions

Weak/strong areas

✅ 6. Notes Summarizer

Creates:

Chapter-wise notes

Mindmaps

Key concept sheets

✅ 7. Memory System

Stores user history:

Previous questions

Learning progress

Conversation memory

✅ 8. GUI (PyQt5 Custom UI)

Full GUI with:

PDF + Image viewer

KG explorer

Tutor panel

Chat with LLM


▶️ Running the Application
1. Ingest PDF
python src/01_ingest.py

2. Build Index
python src/03_build_index.py

3. Run Tutor
python run.py ui

🧠 Future Features

Auto diagram generator (SVG)

Maths solver (SymPy)

Equation renderer

Web search plugin

Offline speech-to-text