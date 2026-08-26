# Architecture Overview

The AI News Agent is a workflow that accepts a POST webhook request, reads recent AI-news items from an RSS feed, limits and aggregates the results, asks a local Ollama model to format the news, and returns the response to the caller.

## Workflow Overview

The workflow consists of the following nodes:

1. `RSS Read`: reads recent AI-news items from an RSS feed.
2. `Limit`: limits the number of items returned from the RSS feed.
3. `Aggregate`: aggregates the limited items into a single response.
4. `Basic LLM Chain`: uses a local Ollama model to format the aggregated items into a response.
5. `Respond to Webhook`: returns the formatted response to the caller.

## Node Connections

The nodes are connected in the following order:

1. `RSS Read` → `Limit`
2. `Limit` → `Aggregate`
3. `Aggregate` → `Basic LLM Chain`
4. `Basic LLM Chain` → `Respond to Webhook`
5. `Respond to Webhook` → `Webhook`

## Node Parameters

Each node has the following parameters:

* `RSS Read`:
	+ `url`: the URL of the RSS feed to read from.
	+ `options`: additional options for the RSS feed reader.
* `Limit`:
	+ `maxItems`: the maximum number of items to return from the RSS feed.
* `Aggregate`:
	+ `aggregate`: the name of the aggregation function to use.
	+ `options`: additional options for the aggregation function.
* `Basic LLM Chain`:
	+ `model`: the name of the Ollama model to use.
	+ `options`: additional options for the Ollama model.
* `Respond to Webhook`:
	+ `respondWith`: the type of response to return to the caller.
	+ `responseBody`: the body of the response to return to the caller.

## Running the Workflow

To run the workflow, follow these steps:

1. Open n8n at `http://localhost:5678`.
2. Import `workflow.json`.
3. Open **Ollama Chat Model** and select your local Ollama credential.
4. Confirm that `llama3.2:3b` is installed.
5. Open the Webhook node and copy its test URL.
6. Click **Listen for test event** and send a POST request to the test URL.
7. Verify the response before activating the production webhook.

## Security

This public workflow contains no API keys, credential IDs, personal email address or original webhook identifier. Add credentials only through n8n's credential interface.

## Example Use Case

The AI News Agent can be used to fetch and format news articles from an RSS feed, and return the formatted articles to a caller. For example, a news website could use the AI News Agent to fetch and format news articles from an RSS feed, and then return the formatted articles to its users.

## Troubleshooting

If you encounter any issues with the workflow, you can try the following:

* Check the logs for any error messages.
* Verify that the Ollama model is installed and configured correctly.
* Check that the RSS feed URL is correct and the feed is being read correctly.
* Verify that the aggregation function is working correctly.
* Check that the response is being returned correctly to the caller.
