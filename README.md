# WhatsApp AI Chatbot with Google Gemini, Supabase & Postgres Memory

This project implements an end-to-end **AI-powered WhatsApp chatbot** integrated with **Google Gemini**, **Supabase Vector Store**, and **Postgres Chat Memory** for intelligent, context-aware conversations.

#### Features

*   **WhatsApp Trigger**: Initiates chat through WhatsApp messages.
*   **AI Agent (Google Gemini)**: Processes user messages using Gemini’s chat model for intelligent responses.
*   **Contextual Memory (Postgres)**: Retains chat history for personalized and continuous conversation.
*   **Vector Search (Supabase)**: Stores and retrieves semantic embeddings for accurate and fast knowledge retrieval.
*   **Embeddings Workflow**: Downloads documents, generates embeddings via Gemini, and stores them in Supabase.
*   **Automated Responses**: Replies back to WhatsApp users in real time.
    

#### Workflow Overview

1.  **Trigger:** WhatsApp message activates the AI agent.
2.  **AI Processing:** Google Gemini processes the input.
3.  **Memory Handling:** Chat history is stored/retrieved from Postgres.
4.  **Knowledge Retrieval:** Supabase vector store is queried for relevant data.
5.  **Response Delivery:** AI reply is sent back to the user via WhatsApp.
6.  **Data Loading Module:** Additional documents are embedded and indexed into Supabase using Gemini.
    

#### Tech Stack

*   Google Gemini Chat Model
*   Postgres Database (Chat Memory)
*   Supabase Vector Store
*   WhatsApp API
*   Workflow Automation

#### Use Cases

*   Customer support automation
*   AI knowledge assistants
*   Contextual document Q&A bots
*   WhatsApp-based personal or business AI chat systems
