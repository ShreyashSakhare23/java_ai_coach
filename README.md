# JavaAI Coach

**An AI-powered Java learning assistant and final-year project.**

JavaAI Coach is an educational web application that helps learners explore Java concepts through interactive conversations, clear explanations, and code examples. It combines a React frontend with a FastAPI backend and can use uploaded PDF documents as additional knowledge for chat responses.

## Features

- Interactive Java-focused AI conversations with streamed responses.
- Voice input and spoken responses using browser speech APIs.
- Create and manage chatbots and their conversations.
- Upload and manage PDF documents for document-grounded question answering.
- User registration and login.
- Export chat conversations as PDF.

## Technology

- **Frontend:** React, Vite, Bootstrap
- **Backend:** Python, FastAPI, Uvicorn
- **Language model:** Mistral AI
- **Vector search:** Pinecone
- **Database:** MongoDB

## Requirements

- Python 3.11
- Node.js and npm
- MongoDB (local or Atlas)
- Mistral AI API key
- Pinecone API key and index

## Setup

### 1. Configure the backend

From the repository root, create and activate a virtual environment, then install the Python dependencies:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `.env` and provide your own values for:

- `MONGODB_URL` and `DB`
- `MISTRAL_API_KEY`
- `PINECONE_API_KEY`, `PINECONE_ENV`, and `PINECONE_INDEX`
- `JWT_SECRET` (use a strong, private value)

Do not commit `.env` or share API keys and database credentials.

Start the API from the repository root:

```powershell
python -m uvicorn app:app --reload --port 9000
```

The interactive API documentation is available at [http://127.0.0.1:9000/docs](http://127.0.0.1:9000/docs).

### 2. Start the frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

The frontend is configured to call the backend at `http://127.0.0.1:9000/`. Update `src/constants/constant.js` if your backend uses a different address.

Allow microphone access in your browser to use voice input. Speech recognition availability depends on the browser.

## Project purpose

This application was developed as my final-year project to explore how large language models, retrieval-augmented generation, and voice interaction can support learning Java.
