
# Research Data Architect AI

An AI-powered research assistant built with Python, LangGraph, LangChain, and Google Gemini. It combines intelligent tool calling, PDF-based Retrieval-Augmented Generation (RAG), natural-language-to-SQL, and persistent conversation checkpoints in an interactive Streamlit application.

## Overview

Research Data Architect AI is designed to help users research topics, retrieve information from uploaded PDF documents, query structured databases, and perform calculations through an AI-powered conversational interface.

The application uses LangGraph to orchestrate an LLM-powered agent that can select and execute different tools based on the user's query.

## Key Features

- **AI Research Agent:** Uses Google Gemini and LangGraph to understand user queries and decide which tools to invoke.
- **Web Search:** Retrieves information using DuckDuckGo search.
- **Wikipedia Integration:** Searches Wikipedia for relevant information.
- **Stock Price Lookup:** Retrieves stock market information using the Alpha Vantage API.
- **Calculator:** Performs arithmetic operations including addition, subtraction, multiplication, and division.
- **PDF-Based RAG:** Uploads PDF documents, extracts their content, and retrieves relevant information to answer questions.
- **Vector Search:** Uses FAISS and Google Gemini embeddings for similarity-based document retrieval.
- **Natural Language to SQL:** Converts natural-language questions into SQL queries and executes them against a SQLite database.
- **Conversation Checkpointing:** Uses LangGraph SQLite checkpointing to maintain conversation state across sessions.
- **Interactive Interface:** Provides a Streamlit interface for chatting, uploading documents, and accessing previous conversations.

## System Architecture

The application follows a tool-calling workflow:

1. The user submits a question through the Streamlit interface.
2. The question is passed to the LangGraph chatbot.
3. Google Gemini processes the query and determines whether a tool is required.
4. LangGraph routes the request to the appropriate tool.
5. The selected tool executes the operation and returns its result.
6. The LLM processes the tool output and generates a response.
7. Conversation state is stored using SQLite checkpointing.

## RAG Pipeline

The PDF question-answering workflow follows these steps:

1. **Document Upload:** Users upload a PDF through the Streamlit interface.
2. **Text Extraction:** PyPDFLoader extracts text from the uploaded document.
3. **Text Splitting:** RecursiveCharacterTextSplitter divides the document into chunks of 1,000 characters with 200 characters of overlap.
4. **Embedding Generation:** Google Gemini Embedding 001 generates vector embeddings for document chunks.
5. **Vector Storage:** FAISS stores the embeddings for similarity-based retrieval.
6. **Information Retrieval:** The retriever fetches the top four relevant chunks for a user's question.
7. **Response Generation:** Retrieved context is returned to the Gemini-powered agent to support its answer.

**Note:** The current implementation keeps PDF retrievers in application memory. They are not persisted across application restarts.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| LLM | Google Gemini 2.5 Flash Lite |
| Agent Orchestration | LangGraph, LangChain |
| Embedding Model | Google Gemini Embedding 001 |
| RAG and Vector Search | FAISS, PyPDFLoader |
| Text Processing | RecursiveCharacterTextSplitter |
| Database | SQLite |
| User Interface | Streamlit |
| Web Search | DuckDuckGo |
| Knowledge Search | Wikipedia |
| Stock Market Data | Alpha Vantage API |
| Environment Management | Python dotenv |

## Project Structure

```text
Research-data-architect-ai/
│
├── backend/
│   ├── backend.py
│   └── my_tools/
│       ├── builtintools.py
│       ├── custom_tools.py
│       ├── databasetool.py
│       └── rag.py
│
├── database/
│   ├── create_database.py
│   ├── company.db
│   ├── image.png
│   └── image2.png
│
├── experiment.ipynb
├── streamlit_app.py
├── requirements.txt
├── .env
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.11
- Git
- Google Gemini API key
- Alpha Vantage API key (for stock price functionality)

### 1. Clone the Repository

```bash
git clone https://github.com/mukeshkumr/Research-data-architect-ai.git

cd Research-data-architect-ai
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv

venv\Scripts\activate
```

**macOS / Linux:**

```bash
python -m venv venv

source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

Add your API keys:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
STOCK_KEY=your_alpha_vantage_api_key
```

Keep your API keys private. Never upload your `.env` file or expose API credentials publicly.

### 5. Run the Application

Start the Streamlit application:

```bash
streamlit run streamlit_app.py
```

Open the local URL displayed in your terminal to access the application.

## Future Improvements

- Persistent FAISS vector storage across application restarts.
- Improved document management and retrieval for multiple conversation threads.
- Better error handling and API failure recovery.
- Enhanced SQL query validation and database security.
- Agent evaluation, tracing, and performance monitoring.
- Improved user interface and document management capabilities.

## License

This project is licensed under the MIT License.
