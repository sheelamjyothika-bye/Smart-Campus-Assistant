# 🎓 CampusInfo AI Chatbot

## 📌 Problem Statement
Students waste valuable time searching for campus information (class schedules, dining hours, library services, administrative procedures).  
Right now, information is scattered across notice boards, websites, and offices — which makes it difficult to access quickly.

## 💡 Solution
We built **CampusInfo**, an **AI-powered chatbot** that provides instant answers about:
- Class schedules
- Dining menus
- Library services
- Campus facilities
- Administrative procedures

It combines **AI + campus database** so students get accurate and conversational answers anytime.

## 🚀 Features
- Simple chatbot interface (web app)
- AI-powered responses
- Supports queries like *“What time does the library close?”*, *“Today’s cafeteria menu?”*, *“How do I apply for transcripts?”*
- Easily extendable to any university

## 🧠 AI Tools Used
- **ChatGPT / GPT-4o-mini** → Conversational AI  
- **RAG (Retrieval-Augmented Generation)** → Retrieves data from a campus database  
- **Prompt Engineering** → Custom prompts for accurate, concise responses  
- *(Optional)* Embeddings for smarter search

## 🤖 Core Prompt
```text
You are CampusInfo assistant. Use the campus facts provided to answer user queries precisely. 
If you don't know, say so and suggest contacting the campus office. 
Keep answers short and helpful.
