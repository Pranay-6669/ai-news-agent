# Webhook API Guide

## Introduction

The AI News Agent with n8n and Ollama is a public workflow that accepts a POST webhook request, reads recent AI-news items from an RSS feed, limits and aggregates the results, asks a local Ollama model to format the news, and returns the response to the caller.

## Workflow Overview

The workflow consists of the following nodes:

1. `RSS Read`: Reads recent AI-news items from an RSS feed.
2. `Limit`: Limits the number of items retrieved from the RSS feed.
3. `Aggregate`: Aggregates the limited items into a single response.
4. `Basic LLM Chain`: Uses a local Ollama model to format the aggregated items into a response.
5. `Ollama Chat Model`: Selects the Ollama model to use for formatting.
6. `Webhook`: Sends the formatted response back to the caller.

## Webhook API Endpoints

The following endpoints are supported by the workflow:

### 1. POST /AI-News

*   **Method:** `POST`
*   **Path:** `/AI-News`
*   **Response Mode:** `responseNode`
*   **Content-Type:** `application/json`

This endpoint is used to send a POST request to the workflow, which will then process the request and return a response.

## Request Body

The request body should be in JSON format and contain the following properties:

*   `url`: The URL of the RSS feed to read from.
*   `options`: Optional parameters for the RSS feed read node.

Example request body:
```json
{
    "url": "https://news.google.com/rss/search?q=Artificial+Intelligence",
    "options": {}
}
```

## Response

The response will be in JSON format and contain the following properties:

*   `text`: The formatted response from the Ollama model.

Example response:
```json
{
    "text": "<h1>Today's Top 5 AI News</h1><div style=\"padding:15px; border:1px solid #ddd; border-radius:8px; margin-bottom:15px;\">\n<h2>News Title</h2>\n<p><strong>Summary:</strong><br>\nTwo line summary here.</p>\n<p><strong>Why it matters:</strong><br>\nExplain why this news is important.</p>\n<p><a href=\"NEWS_LINK\">Read Full Article →</a></p>\n</div>\n<hr>\n<h2>Today's Biggest AI Trend</h2>\n<p>Trend explanation here.</p>\nNews:\t\n{{ JSON.stringify($json.data) }}\n"
}
```

## Security

This public workflow contains no API keys, credential IDs, personal email address, or original webhook identifier. Add credentials only through n8n's credential interface.

## Running the Workflow

To run the workflow, follow these steps:

1.  Open n8n at `http://localhost:5678`.
2.  Import `workflow.json`.
3.  Open **Ollama Chat Model** and select your local Ollama credential.
4.  Confirm that `llama3.2:3b` is installed.
5.  Open the Webhook node and copy its test URL.
6.  Click **Listen for test event** and send a POST request to the test URL.
7.  Verify the response before activating the production webhook.

## Running Ollama

To run Ollama, use the following command:
```powershell
ollama serve
ollama pull llama3.2:3b
```
This will start the Ollama server and pull the specified model.
