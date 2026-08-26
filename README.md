# AI News Agent with n8n and Ollama

An n8n workflow that accepts a POST webhook request, reads recent AI-news items from an RSS feed, limits and aggregates the results, asks a local Ollama model to format the news, and returns the response to the caller.

## Workflow

`POST Webhook → RSS Read → Limit → Aggregate → Ollama LLM Chain → Webhook Response`

## Requirements

- n8n running locally
- Ollama running locally
- Ollama model `llama3.2:3b`

## Import and configure

1. Open n8n at `http://localhost:5678`.
2. Import `workflow.json`.
3. Open **Ollama Chat Model** and select your local Ollama credential.
4. Confirm that `llama3.2:3b` is installed.
5. Open the Webhook node and copy its test URL.
6. Click **Listen for test event** and send a POST request to the test URL.
7. Verify the response before activating the production webhook.

## Run Ollama

```powershell
ollama serve
ollama pull llama3.2:3b
```

## Security

This public workflow contains no API keys, credential IDs, personal email address or original webhook identifier. Add credentials only through n8n's credential interface.
