# Margie's Travel RAG Chat App

A Python script that uses **Azure OpenAI** and **Azure AI Search** to power a travel assistant chatbot grounded in real company data — using the **RAG (Retrieval-Augmented Generation)** pattern.

---

## What It Does

This script creates an interactive travel assistant for *Margie's Travel*. Rather than relying solely on the AI's general knowledge, it searches a **company-specific Azure AI Search index** to find relevant information before generating a response — ensuring answers are accurate, grounded, and specific to the business.

| Feature | Description |
|---|---|
| **RAG Pattern** | Retrieves relevant documents from a search index before generating a response |
| **Vector Search** | Uses an embedding model to find semantically similar content, not just keyword matches |
| **Multi-turn Conversation** | Maintains full chat history for contextual follow-up questions |
| **Grounded Responses** | Answers are based on indexed company data, not just general AI knowledge |

---

## What is RAG?

**Retrieval-Augmented Generation (RAG)** is a technique that enhances AI responses by first searching a knowledge base for relevant content, then using that content to inform the answer.

```
User question
      ↓
Query is vectorized (converted to numbers) using the embedding model
      ↓
Azure AI Search finds the most semantically similar documents in the index
      ↓
Retrieved documents + question are sent to the chat model together
      ↓
AI generates a response grounded in the retrieved content
```

This prevents the AI from "hallucinating" answers and keeps responses relevant to your specific data.

---

## Prerequisites

- Python 3.7+
- An **Azure OpenAI** resource with:
  - A **chat model** deployed (e.g. `gpt-4o`)
  - An **embedding model** deployed (e.g. `text-embedding-ada-002`)
- An **Azure AI Search** resource with a populated index of travel documents

---

## Installation

1. **Clone the repository** and navigate to the project folder.

2. **Install dependencies:**
   ```bash
   pip install python-dotenv openai
   ```

3. **Set up your environment variables** by creating a `.env` file in the project root:
   ```env
   OPEN_AI_ENDPOINT=https://<your-resource>.openai.azure.com/
   OPEN_AI_KEY=your_openai_api_key
   CHAT_MODEL=your_chat_deployment_name
   EMBEDDING_MODEL=your_embedding_deployment_name
   SEARCH_ENDPOINT=https://<your-search-resource>.search.windows.net
   SEARCH_KEY=your_search_api_key
   INDEX_NAME=your_index_name
   ```
   #Note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.

---

## Usage

```bash
python 03-rag-app.py
```

### Example Session

```
Enter the prompt (or type 'quit' to exit): What hotels do you offer in New York?
Margie's Travel offers several hotels in New York, including...

Enter the prompt (or type 'quit' to exit): Are any of them pet friendly?
Based on our listings, the following New York hotels allow pets...

Enter the prompt (or type 'quit' to exit): quit
```

---

## How It Differs from Other Chat Scripts

| Feature | Chat App (02) | RAG App (03) |
|---|---|---|
| Knowledge source | General AI training data | Your own indexed documents |
| Search | None | Azure AI Search (vector) |
| Accuracy | General purpose | Grounded in company data |
| Extra config | Endpoint + model | + Search endpoint, key, index, embedding model |
| Use case | Open Q&A | Business-specific assistant |

---

## Project Structure

```
.
├── 03-rag-app.py   # Main script
└── .env            # Your Azure credentials (do not commit!)
```

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- The search index must be **created and populated** in Azure before running this script. You can set one up in the [Azure Portal](https://portal.azure.com/) or [Azure AI Foundry](https://ai.azure.com/).
- The **embedding model** must match the one used when the search index was originally created, otherwise vector similarity scores will be unreliable.
- Like the chat app, conversation history grows with each turn and will consume more tokens over a long session.
