# Conventional AI Agent

An AI-powered RAG (Retrieval-Augmented Generation) agent built using n8n, Google Gemini, and Pinecone Vector Store. This project allows users to ask questions and receive intelligent, context-aware answers based on documents stored in a vector database.

## Project Overview

This project implements a Conventional AI Agent with a RAG-based architecture. It retrieves information from uploaded documents and uses an AI model to generate relevant responses to user queries.

## Workflow Architecture

The workflow consists of two main parts:

### 1. Document Processing & Vector Storage
- Manual Trigger to start the workflow.
- Search files and folders in Google Drive.
- Download files for processing.
- Loop Over Items to process multiple files.
- Default Data Loader to load document content.
- Recursive Character Text Splitter to divide documents into smaller chunks.
- Google Gemini Embeddings to generate vector embeddings.
- Pinecone Vector Store to store document embeddings.

### 2. AI Agent & Question Answering
- Webhook to receive user queries.
- AI Agent to process incoming questions.
- Google Gemini Chat Model to generate responses.
- Answer Questions with a Vector Store tool to retrieve relevant information.
- Pinecone Vector Store to search stored document embeddings.
- Google Gemini Embeddings for query embedding.
- Respond to Webhook to return the generated answer.

## Technologies Used

- n8n – Workflow Automation
- Google Gemini – AI Chat Model
- Google Gemini Embeddings – Text Embeddings
- Pinecone – Vector Database
- Google Drive – Document Storage
- Webhook – User Input and Response Handling

## Key Features

- Automated document retrieval from Google Drive.
- Document processing and text chunking.
- Vector embedding generation.
- Knowledge storage using Pinecone.
- AI-powered question answering.
- Context-aware responses using retrieved documents.
- Webhook-based interaction.

## How It Works

1. The workflow retrieves documents from Google Drive.
2. Documents are downloaded and processed into smaller text chunks.
3. Google Gemini generates embeddings for the document chunks.
4. The embeddings are stored in Pinecone Vector Store.
5. A user submits a question through the webhook.
6. The AI Agent retrieves relevant information from Pinecone.
7. Google Gemini generates an answer based on the retrieved context.
8. The response is returned through the webhook.

## Workflow Preview

![Conventional AI Agent Workflow](screenshots/workflow.png)

## Author

Samia Chaity

AI Automation & Workflow Developer
