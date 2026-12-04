🌿 Gharelu Nuske – Intelligent Home Remedy & Disease Prediction Chatbot
A Hybrid AI-Powered Health Assistance System

A smart health assistance platform combining traditional home-remedy knowledge, Machine Learning, semantic search, Retrieval-Augmented Generation (RAG), and Google Gemini to provide contextual home-care information and symptom-based possible-condition predictions.

The system integrates Random Forest, FAISS, Sentence Transformers, RAG, and Gemini into a unified conversational health assistance architecture.

⚠️ Educational and research prototype only. It does not provide medical diagnoses or replace professional healthcare advice.
📌 Project Overview

Gharelu Nuske is a hybrid AI-powered health assistance chatbot designed to make home-remedy information more accessible while providing experimental symptom-based disease predictions.

The system combines traditional home-remedy knowledge with modern AI and Machine Learning technologies.

It provides two primary capabilities:

Gharelu Nuske Recommendation: Retrieves relevant home-remedy information using semantic search and generates contextual explanations using Gemini.
Disease Prediction: Uses a Random Forest classifier to estimate possible health conditions based on user-provided symptoms.
Core Technologies
Python
Machine Learning
Random Forest Classifier
FAISS Vector Search
Sentence Transformers
Retrieval-Augmented Generation (RAG)
Google Gemini API
Conversational Memory
Confidence & Safety Layer
✨ Key Features
🌿 1. Gharelu Nuske Recommendation
Retrieves relevant home remedies from the project knowledge base.
Uses FAISS for semantic similarity search.
Generates text embeddings using Sentence Transformers.
Uses RAG to provide relevant information to Gemini.
Produces understandable home-care explanations.
🧠 2. Intelligent Query Routing

The chatbot classifies incoming queries into three processing routes:

Route	Purpose
REMEDY	Home-remedy information retrieval
FOLLOW_UP	Additional symptom collection
DISEASE	Possible-condition prediction
🩺 3. Symptom-Based Disease Prediction

Uses a Random Forest Classifier to estimate possible conditions.

Currently supported conditions:

Malaria
Pneumonia
Typhoid

Reported experimental model accuracy: 86.7%

🔎 4. Semantic Search with FAISS

Uses the all-MiniLM-L6-v2 Sentence Transformer model to convert text into embeddings and retrieve sem
