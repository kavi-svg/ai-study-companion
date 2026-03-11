# ai-study-companion
AI-powered PDF question answering system using embeddings, vector search, and Hugging Face models.


Architecture

The system follows this workflow:

PDF Upload
↓
Text Extraction
↓
Text Chunking
↓
Embedding Generation
↓
Vector Database Search
↓
Question Answering Model
↓
Generated Answer

Technologies Used

Python
LangChain
FAISS
Sentence Transformers
Hugging Face models
Google Colab

Features

Upload and process PDF documents
Semantic search using vector embeddings
Question answering based on document content
Efficient document retrieval using FAISS
End-to-end AI document interaction pipeline

Example Use Case

A student uploads lecture notes as a PDF and asks questions like:

What is machine learning?
Explain supervised learning.

The system retrieves relevant content from the document and generates answers.

How to Run

Install dependencies

pip install langchain langchain-community sentence-transformers faiss-cpu pypdf transformers
