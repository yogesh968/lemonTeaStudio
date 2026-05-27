# lemonTeaStudio
# Software Development Intern – Full Stack & Gen-AI Assignment

## Candidate Details

**Name:** Yogesh Kumar  
**Role Applied For:** Software Development Intern – Full Stack & Gen-AI

---

# Section 1 – MCQ Answers

### Q1. Which of the following is the primary purpose of embeddings in a Retrieval-Augmented Generation (RAG) pipeline?

**Answer:**  
Embeddings are used to convert text into numerical vector representations so that semantically similar information can be retrieved even if exact keywords are different.

---

### Q2. Which HTTP method is most appropriate for creating a new resource through a REST API?

**Answer:**  
POST

---

### Q3. In React, which concept is primarily used to manage component-level dynamic data?

**Answer:**  
State (commonly managed using `useState`).

---

### Q4. What is one major advantage of using FastAPI or Express.js for backend services?

**Answer:**  
They help developers build APIs quickly and provide efficient request handling with good scalability and integration support.

---

### Q5. In a Gen-AI application, hallucination refers to:

**Answer:**  
Hallucination occurs when an AI model generates information that sounds correct but is actually incorrect or unsupported.

---

# Section 2 – Subjective Questions

## Q1. Explain the difference between a traditional keyword-based search system and a Retrieval-Augmented Generation (RAG) system. Where would you prefer using RAG over a normal search pipeline?

Traditional keyword-based search works by matching user queries with exact words or indexed terms stored in the system. Technologies like TF-IDF and BM25 are commonly used for ranking results. This approach works well for exact searches but struggles when users phrase questions differently.

Retrieval-Augmented Generation (RAG) combines information retrieval with Large Language Models. Instead of searching only for matching keywords, RAG converts documents into embeddings and retrieves contextually relevant information before generating a response.

For example, if a document contains the phrase “component state handling” and the user asks “how React stores changing data,” a RAG system can still retrieve relevant content even without exact keyword matches.

I would prefer RAG in situations such as:
- Document question-answering systems
- Internal company knowledge assistants
- Customer support systems
- Educational platforms
- Enterprise search applications

Traditional search is more suitable for exact filtering and simpler search requirements.

---

## Q2. Suppose you are integrating an LLM into an existing workflow automation system. What factors would you consider before deploying it into production?

Before deploying an LLM into production, I would consider several factors.

First is **accuracy and reliability** because generated responses must be useful and relevant.

Second is **hallucination control**. Since LLMs may generate incorrect information, techniques such as Retrieval-Augmented Generation (RAG), prompt engineering, and validation layers should be added.

Third is **performance and latency** because slow responses reduce user experience.

I would also evaluate:
- API and infrastructure cost
- Security and authentication
- Data privacy and compliance
- Monitoring and logging
- Scalability under increasing load
- Failure handling and fallback responses

Proper testing and monitoring are necessary before production deployment.

---

## Q3. Describe a technical project where you built or contributed to a software application. What challenges did you face and how did you solve them?

One project I worked on was **Lumina Tutor**, an AI-powered intelligent tutoring platform built using a Retrieval-Augmented Generation architecture.

The frontend was developed using React and the backend was built using Node.js and Express. The system allowed users to interact with educational content and receive AI-generated responses.

Some challenges I faced were:

### 1. Retrieving relevant information
Initially, responses lacked contextual accuracy. I solved this by implementing document chunking and embedding-based retrieval.

### 2. Response latency
Generating responses sometimes took longer than expected. I improved performance through optimization of request flow and reducing unnecessary processing.

### 3. Maintaining answer quality
I reduced hallucination issues by grounding responses using retrieved document context.

This project helped me understand full-stack development, API integration, and practical implementation of AI workflows.

---

# Section 3 – Coding Assignment

## Selected Problem

**Q1 – Build a Simple RAG-Based Document Assistant**

---

## Project Overview

This project is an AI-powered document assistant that allows users to upload PDF or text documents and ask questions based on the uploaded content.

The system extracts document content, generates embeddings, retrieves relevant context, and uses an LLM to produce contextual answers.

---

## Features

- Upload PDF or text documents
- Document parsing and processing
- Text chunking
- Embedding generation
- Context retrieval
- AI-generated responses
- Frontend + backend integration

---

## Tech Stack

### Frontend
- React (Vite)
- Tailwind CSS

### Backend
- Node.js
- Express.js

### AI Components
- LangChain
- OpenAI API

### Storage
- Vector Database (Chroma / Pinecone)

---

# Architecture Overview

User Upload  
↓  
Document Parsing  
↓  
Chunking  
↓  
Embeddings  
↓  
Vector Database  
↓  
Retriever  
↓  
LLM  
↓  
Generated Response

---

# Setup Instructions

## Clone Repository

```bash
git clone <repository-url>
```

## Install Dependencies

```bash
npm install
```

## Start Backend

```bash
npm run server
```

## Start Frontend

```bash
npm run dev
```

---

# API Documentation

## Upload Document

```http
POST /upload
```

Uploads and indexes documents.

---

## Ask Question

```http
POST /ask
```

Returns AI-generated answers.

---

# Design Decisions

- Used vector embeddings for semantic retrieval
- Selected modular backend architecture
- Used chunking for improved context quality

---

# Assumptions

- Uploaded files are under size limits
- English language documents
- Stable internet connection for API calls

---

# Screenshots

(Add screenshots here)

---

# Demo Video

(Add demo link here)

---

# GitHub Repository

(Add repository link here)
