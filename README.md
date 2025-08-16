# RAG Video Explainer 🎥🤖

A Retrieval-Augmented Generation (RAG) system that enables conversational querying of YouTube video content using LangChain and OpenAI.

## 🚀 Features

- **YouTube Transcript Processing**: Automatically extracts and processes video transcripts
- **Semantic Search**: FAISS vector store with OpenAI embeddings for intelligent content retrieval
- **Conversational QA**: Ask questions about video content in natural language
- **Context-Aware Responses**: Grounded answers with hallucination prevention
- **Modular Architecture**: Production-ready LangChain pipeline

## 🛠️ Tech Stack

- **LangChain**: RAG pipeline orchestration
- **OpenAI GPT-4o-mini**: Language model for response generation
- **OpenAI Embeddings**: text-embedding-3-small for semantic search
- **FAISS**: Vector database for similarity search
- **YouTube Transcript API**: Video content extraction

## 📦 Installation

```bash
pip install youtube-transcript-api langchain-community langchain-openai faiss-cpu tiktoken python-dotenv
```

## ⚙️ Configuration

Set your OpenAI API key:
```python
import os
os.environ["OPENAI_API_KEY"] = "your-api-key-here"
```

## 🎯 Usage

### Basic Setup
```python
from youtube_transcript_api import YouTubeTranscriptApi
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.vectorstores import FAISS

# Extract transcript
video_id = "Gfr50f6ZBvo"
transcript_list = YouTubeTranscriptApi.get_transcript(video_id, languages=["en"])
transcript = " ".join(chunk["text"] for chunk in transcript_list)

# Process and index
splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
chunks = splitter.create_documents([transcript])
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vector_store = FAISS.from_documents(chunks, embeddings)
```

### Query the Video
```python
# Create RAG chain
retriever = vector_store.as_retriever(search_kwargs={"k": 4})
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.2)

# Ask questions
question = "What is discussed about nuclear fusion?"
answer = main_chain.invoke(question)
print(answer)
```

## 🏗️ Architecture

```
Video URL → Transcript Extraction → Text Chunking → Embeddings → Vector Store
                                                                        ↓
User Query → Retrieval → Context + Query → LLM → Generated Answer
```

## 📊 Performance

- **Chunks Indexed**: 168 documents per video
- **Chunk Size**: 1000 characters with 200 overlap
- **Retrieval**: Top-4 similarity search
- **Response Time**: Near-instantaneous query processing


---

*Transform any YouTube video into an interactive knowledge base!*