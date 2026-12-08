# Multi-Document RAG Chatbot using Flowise

An AI-powered Retrieval-Augmented Generation (RAG) chatbot built in **Flowise** that lets users query information across multiple document formats—including **PDF**, **Word**, and **PowerPoint**—from a single conversational interface. It combines chunking, Hugging Face embeddings, an in-memory vector store, and Groq's **Llama 3.1 8B Instant** model with a Conversational Retrieval QA Chain to deliver grounded, context-aware answers while reducing hallucinations.

## Key Features

* **Multi-Document Ingestion:** Supports querying across PDF, Word, and PowerPoint files within one unified chatbot interface.
* **Semantic Document Search:** Converts document chunks into vector embeddings using `all-MiniLM-L6-v2` and stores them in an In-Memory Vector Store for semantic retrieval.
* **Conversational Q&A:** Uses a Conversational Retrieval QA Chain that rephrases follow-up questions into standalone queries to maintain conversation context.
* **Reduced Hallucinations via RAG:** Grounds generated responses in retrieved document chunks rather than relying solely on parametric model memory.

## Technologies Used

| Component | Technology / Model | Role in System |
| :--- | :--- | :--- |
| **Workflow Builder** | Flowise | Orchestrates document ingestion, retrieval, memory, and LLM execution |
| **Text Splitting** | Recursive Character Text Splitter | Breaks extracted document text into manageable chunks |
| **Embeddings** | Hugging Face (`all-MiniLM-L6-v2`) | Generates vector representations of text chunks and user queries |
| **Vector Store** | In-Memory Vector Store | Stores embeddings and performs similarity search for relevant chunks |
| **LLM & Chain** | Groq (`Llama 3.1 8B Instant`) + Conversational Retrieval QA Chain | Rephrases follow-up questions and generates answers from retrieved context |

## System Architecture & Workflow

The chatbot processes documents and user queries through a six-step pipeline:

1. **Upload Documents:** Ingest source files in PDF, Word, or PowerPoint formats into the workflow.
2. **Split Documents into Chunks:** Pass extracted content through a **Recursive Character Text Splitter** to create manageable chunks.
3. **Generate Embeddings:** Compute dense vector embeddings for each chunk using the Hugging Face **`all-MiniLM-L6-v2`** model.
4. **Store Embeddings:** Save the generated embeddings in an **In-Memory Vector Store** for fast semantic lookup.
5. **Retrieve Relevant Chunks:** When a user asks a question (and after rephrasing follow-ups into standalone queries via the Conversational Retrieval QA Chain), retrieve the most relevant document chunks from the vector store.
6. **Generate Answers:** Pass the retrieved context and query to Groq's **`Llama 3.1 8B Instant`** model to produce grounded, context-aware responses.

## Example Use Cases & Sample Queries

Based on the project's documented test scenarios across different file types:

* **Word Document (e.g., Lean Methodology):** Ask questions such as *"Can you tell me core principles of Lean?"* to retrieve concepts like *Identify Value*, *Map the Value Stream*, *Create Flow*, *Establish a Pull System*, and *Continuously Improve (Kaizen)* along with waste/flow concepts.
* **PDF Document (e.g., Security Considerations):** Query security themes, data-handling practices, prompt safety/governance, and workflow controls covered in PDFs.
* **PowerPoint Presentation (e.g., Natural Language Processing):** Ask questions such as *"What is NLP?"* to retrieve definitions, benefits, and core NLP techniques from slide decks.

## Setup & Configuration Guide (Flowise)

1. **Install & Run Flowise:** Set up Flowise in your local or hosted environment and open the canvas to build or import your chatflow.
2. **Configure Document Loaders & Text Splitter:** Connect document loaders for PDF, Word, and PowerPoint files to a **Recursive Character Text Splitter**.
3. **Configure Embeddings & Vector Store:** Connect Hugging Face Embeddings (`all-MiniLM-L6-v2`) to an **In-Memory Vector Store**.
4. **Configure Groq LLM & Chain:** Add a Groq chat model node configured with **`Llama 3.1 8B Instant`** and your Groq API key, and wire it into a **Conversational Retrieval QA Chain** connected to the vector store.
5. **Test & Chat:** Upload your target PDF, Word, and PowerPoint files, run the ingestion flow, and test multi-turn questions in the Flowise chat interface.

## Limitations & Notes

* **Ephemeral Vector Storage:** Because embeddings are stored in an **In-Memory Vector Store**, indexed vectors reside in memory during runtime rather than persisting across restarts unless re-ingested or swapped for a persistent vector database.
* **Context Grounding:** Answers are intended to rely on retrieved document chunks to minimize hallucinations, so response completeness depends on the quality of source documents, chunking configuration, and retrieval matches.
