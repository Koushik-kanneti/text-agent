# 🍕 Text Agent — Restaurant Review QA System

This project is a **local AI-powered question-answering system** that lets you chat with restaurant review data.  
It uses **LangChain**, **Ollama**, and **ChromaDB** to build a private, offline chatbot that can summarize insights and answer questions about restaurant reviews.

---

## 🧠 How It Works

1. **Data Loading**
   - Reads a CSV file (`realistic_restaurant_reviews.csv`) containing restaurant reviews.
   - Each review has columns: `Title`, `Date`, `Rating`, and `Review`.

2. **Vectorization (vector.py)**
   - Uses **Ollama embeddings** (`mxbai-embed-large`) to convert reviews into vector representations.
   - Stores these embeddings in a **ChromaDB** vector store for efficient semantic search.

3. **Question Answering (main.py)**
   - Loads a **local Llama 3.2 model** through Ollama.
   - When you ask a question (like “Which pizza place is best?”), the app:
     - Retrieves the top 5 most relevant reviews from ChromaDB.
     - Sends them to Llama 3.2 using a structured prompt.
     - Returns a natural, conversational summary as the answer.

4. **Offline and Local**
   - Everything runs **locally** on your machine — no external APIs or cloud connections.

---

## 📁 Project Structure

text agent

│

├── main.py # Main script to run the chatbot

├── vector.py # Script for vectorizing and storing restaurant reviews

├── realistic_restaurant_reviews.csv # Dataset with review data

├── requirements.txt # Python dependencies

└── venv/ # Virtual environment (optional)
