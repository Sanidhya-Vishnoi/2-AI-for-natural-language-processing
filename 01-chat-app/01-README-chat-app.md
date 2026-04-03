# Azure AI Chat App

A Python script that uses **Azure AI Projects** and **OpenAI** to create an interactive, multi-turn command-line chatbot that remembers the context of your conversation.

---

## What It Does

This script launches a simple but powerful terminal chatbot. Unlike a single-question tool, it maintains the **full conversation history** with every request — meaning the AI remembers what was said earlier in the same session, allowing for natural back-and-forth dialogue.

| Feature | Description |
|---|---|
| **Multi-turn Conversation** | Remembers the full chat history within a session |
| **Azure AI Projects** | Connects to a deployed OpenAI model via Azure AI Foundry |
| **System Prompt** | Primes the assistant with a helpful, general-purpose persona |
| **Interactive Loop** | Continuously accepts input until you type `quit` |

---

## Prerequisites

- Python 3.7+
- An [Azure AI Foundry](https://ai.azure.com/) project with an **OpenAI model** deployed (e.g. `gpt-4o`)
- Your project endpoint and deployment name

---

## Installation

1. **Clone the repository** and navigate to the project folder.

2. **Install dependencies:**
   ```bash
   pip install python-dotenv azure-identity azure-ai-projects openai
   ```

3. **Set up your environment variables** by creating a `.env` file in the project root:
   ```env
   PROJECT_ENDPOINT=https://<your-project>.services.ai.azure.com/api/projects/<your-project-name>
   MODEL_DEPLOYMENT=your_model_deployment_name
   ```
   #Note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.


---

## Usage

```bash
python 02-chat-app.py
```

### Example Session

```
Enter the prompt (or type 'quit' to exit): What is the capital of France?
The capital of France is Paris.

Enter the prompt (or type 'quit' to exit): What is it famous for?
Paris is famous for the Eiffel Tower, the Louvre museum, its cuisine, and fashion.

Enter the prompt (or type 'quit' to exit): quit
```

> Notice the second question *"What is it famous for?"* works because the AI remembers the previous answer — that's multi-turn conversation in action.

---

## How Conversation History Works

Each message is stored in a `prompt` list and sent with every new request:

```
Session start:
  [system] "You are a helpful AI assistant..."

After first message:
  [system] "You are a helpful AI assistant..."
  [user]   "What is the capital of France?"
  [assistant] "The capital of France is Paris."

After second message:
  [system] "You are a helpful AI assistant..."
  [user]   "What is the capital of France?"
  [assistant] "The capital of France is Paris."
  [user]   "What is it famous for?"
  [assistant] "Paris is famous for..."
```

This gives the model full context on every call, enabling coherent multi-turn dialogue.

---

## How It Differs from Other Scripts

| Feature | Audio Chat (05) | Chat App (02) |
|---|---|---|
| Input type | Text + Audio | Text only |
| Memory | Single turn | Full conversation history |
| Use case | Audio Q&A | General-purpose assistant |
| System persona | Produce supplier | General helpful assistant |

---

## Project Structure

```
.
├── 02-chat-app.py   # Main script
└── .env             # Your Azure credentials (do not commit!)
```

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- Conversation history is stored **in memory only** — it resets every time you restart the script.
- As the conversation grows longer, each API call includes more tokens, which may increase cost and approach model context limits in very long sessions.
- Authentication uses `DefaultAzureCredential` — you may need to be logged in via the **Azure CLI** (`az login`) for this to work locally.
