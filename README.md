# YouTube Transcript Chatbot

This project builds a chatbot that answers questions from YouTube videos by using their transcripts.

## Features
• Fetches video transcripts through Rapid API for English language videos  
• Uses a RAG pipeline with chunking and OpenAI embeddings  
• Stores vector embeddings in FAISS for fast retrieval  
• Applies a contextual retriever with maximal marginal relevance to improve relevance  
• Generates responses grounded in the video content  

## Tech Stack
• Python  
• Rapid API  
• OpenAI Embeddings  
• FAISS  
• LangChain  

## How It Works
1. Fetch transcript of a YouTube video.  
2. Split the transcript into chunks.  
3. Create embeddings and store them in a FAISS index.  
4. Retrieve the most relevant chunks using a contextual MMR retriever.  
5. Generate an answer based on retrieved content.  

## Use Cases
• Video summaries  
• Content Q and A  
• Study notes  
• Knowledge extraction from long videos  

