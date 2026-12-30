# 🤖 AI Agent with Tool Integration

A chat-based AI agent built in **n8n**. It uses an OpenAI model with conversation memory, and can use Google Sheets and Gmail as tools.
https://prarthanakumar.app.n8n.cloud/webhook/33cde835-6f76-4cb7-88ac-5c6463f96d4a/chat

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71) ![OpenAI](https://img.shields.io/badge/OpenAI-chat%20model-412991) ![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853) ![Gmail](https://img.shields.io/badge/Google-Gmail-EA4335)

## ✨ Features

- 💬 Natural-language chat interface
- 🧠 Remembers context within a conversation
- 📊 Retrieves rows from Google Sheets
- 📧 Sends emails through Gmail

## 🔄 Workflow

```mermaid
flowchart LR
    A[💬 Chat message] --> B[🤖 AI Agent]
    B --> C[Reply]
    M[OpenAI Chat Model] -.-> B
    S[Simple Memory] -.-> B
    T[📊 Google Sheets] -.-> B
    G[📧 Gmail] -.-> B
```

| Component | Role |
|---|---|
| Chat Trigger | Receives the user's message |
| AI Agent | Decides how to answer and which tool to use |
| OpenAI Chat Model | Understands requests and writes replies |
| Simple Memory | Keeps recent conversation history |
| Google Sheets | Reads rows from a sheet |
| Gmail | Sends emails |

## 🚀 Setup

1. Clone or download this repository.
2. In n8n, import `workflow.json`.
3. Add your OpenAI, Google Sheets and Gmail credentials.
4. Select your own sheet in the Google Sheets node.
5. Open the chat and start asking.

## 💡 Example prompts

- "What data is in my sheet?"
- "Email me a summary of the sheet."

## 🔒 Security

No API keys or credentials belong in this repository. Keep the chat endpoint private or protected with authentication.

## 🛣️ Future improvements

- Add and update sheet rows
- Retrieval over PDF documents (RAG)
- Approval step before sending emails
- Evaluation with test questions

## 👩‍💻 Author

**Prarthana Kumar**, CSE, Sikkim Manipal Institute of Technology
