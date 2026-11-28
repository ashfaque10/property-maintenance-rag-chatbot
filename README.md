
# Property Maintenance Assistant Chatbot

An AI-powered property maintenance support chatbot built using Python, semantic search, BM25 keyword retrieval, and hybrid search.

## Project Overview

This project helps residents identify property maintenance issues and find the correct reporting procedures using company maintenance policy information.

## Features

- Semantic search using Sentence Transformers
- Keyword retrieval using BM25
- Hybrid search using Reciprocal Rank Fusion (RRF)
- Relevance checking for unrelated questions
- Multiple maintenance issue detection
- Follow-up question handling
- Complaint reference and tracking guidance
- Interactive Gradio chatbot interface

## Supported Maintenance Categories

- AC Maintenance
- Water Leakage
- Plumbing Maintenance
- Electrical Maintenance
- Lift Breakdown
- Pest Control
- Complaint Tracking
- Maintenance Appointment Scheduling

## Technologies Used

- Python
- Google Colab
- Sentence Transformers
- Scikit-learn
- BM25
- Gradio

## How It Works

1. Maintenance policy information is divided into smaller chunks.
2. Sentence Transformers generates embeddings.
3. BM25 performs keyword-based retrieval.
4. Semantic search identifies relevant policy information.
5. Reciprocal Rank Fusion combines the search rankings.
6. A relevance threshold helps reject unrelated questions.
7. The chatbot provides policy-based responses through Gradio.

## Evaluation

The chatbot was tested using manually prepared maintenance-related and out-of-scope questions.

Evaluation metrics include:
- Accuracy
- Precision
- Recall
- F1 Score
- Retrieval Accuracy

## Future Improvements

- Expand the evaluation dataset.
- Improve retrieval threshold calibration.
- Integrate an LLM for grounded responses.
- Deploy the chatbot as a hosted application.

## Author

Ashfaque K
