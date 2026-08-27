# Local Setup Guide

## Prerequisites

- Install n8n locally by following the official installation guide: <https://n8n.io/docs/latest/getting-started/installation/>
- Install Ollama locally by following the official installation guide: <https://ollama.ai/docs/getting-started/installation/>
- Make sure the Ollama model `llama3.2:3b` is installed.

## Import and Configure n8n

1. Open n8n at `http://localhost:5678`.
2. Import `workflow.json` from the repository into n8n.
3. Open **Ollama Chat Model** and select your local Ollama credential.
4. Confirm that `llama3.2:3b` is installed.

## Run Ollama

```powershell
ollama serve
ollama pull llama3.2:3b
```

## Test the Webhook

1. Open the Webhook node and copy its test URL.
2. Click **Listen for test event** and send a POST request to the test URL.
3. Verify the response before activating the production webhook.

## Security

This public workflow contains no API keys, credential IDs, personal email address or original webhook identifier. Add credentials only through n8n's credential interface.

## Troubleshooting

- If you encounter any issues, check the n8n logs for errors.
- If you are still having trouble, refer to the official n8n and Ollama documentation for troubleshooting guides.

## Conclusion

By following this local setup guide, you should now have the AI News Agent up and running locally. Make sure to test the webhook thoroughly before deploying it to a production environment.
