# Workflow Documentation

## Project Name
Conventional AI Agent

## Overview
A RAG-based AI Agent developed using n8n.

## Technologies Used
- n8n
- Google Gemini
- Google Gemini Embeddings
- Pinecone Vector Store
- Google Drive

## Workflow Process

### Document Processing
1. Retrieve documents from Google Drive.
2. Download and process documents.
3. Split documents into smaller chunks.
4. Generate embeddings using Google Gemini.
5. Store embeddings in Pinecone Vector Store.

### Question Answering
1. Receive user queries through a webhook.
2. Process queries using the AI Agent.
3. Retrieve relevant information from Pinecone.
4. Generate answers using Google Gemini.
5. Return responses through the webhook.

## Author
Samia Chaity
