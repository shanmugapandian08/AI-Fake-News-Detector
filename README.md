# AI Fake News Detection System using RAG

## Project Overview

The AI Fake News Detection System is an intelligent application built using Retrieval-Augmented Generation (RAG) architecture to identify whether a given news article is Fake or Real.

The system uses Natural Language Processing (NLP), Transformer-based embeddings, FAISS vector database, and Large Language Models (LLMs) to retrieve relevant information from trusted sources and analyze the authenticity of news.

It provides a classification result along with an explanation and confidence score.

## Key Features

- News text input and preprocessing
- Text chunking and embedding generation
- Semantic search using FAISS
- Retrieval of relevant trusted information
- AI-powered Fake/Real classification
- Explanation for the prediction
- Confidence score generation
- Interactive interface using Streamlit

## Project Workflow

1. User enters a news article or news content.
2. NLP preprocessing cleans and prepares the text.
3. Text is divided into smaller chunks.
4. Transformer models convert text chunks into embeddings.
5. Embeddings are stored in the FAISS vector database.
6. Retriever fetches relevant information based on the input news.
7. Retrieved context is passed to the LLM.
8. LLM analyzes the news and generates:
   - Fake or Real classification
   - Explanation
   - Confidence score

## Technologies Used

- Python
- Natural Language Processing (NLP)
- Streamlit
- LangChain
- Sentence Transformers
- FAISS
- Large Language Models (LLM)
- Ollama
- PyPDF2

## Installation

Install the required dependencies:

```bash
pip install streamlit langchain faiss-cpu sentence-transformers PyPDF2 ollama
pip install langchain-community langchain-text-splitters
```

## How to Run

1. Clone this repository.
2. Install the required dependencies.
3. Ensure Ollama is installed and the required LLM model is available.
4. Run the application:

```bash
streamlit run app.py
```

## Output

The application generates:

- **Prediction:** Fake / Real
- **Explanation:** Reason behind the classification
- **Confidence Score:** Model-generated confidence estimate

## Project Objective

To develop an AI-powered system that helps users analyze news authenticity by combining semantic retrieval and LLM-based reasoning through RAG architecture.

## Future Enhancements

- Integration with real-time trusted news sources.
- Improved fact-checking accuracy.
- Support for multiple languages.
- URL-based news verification.