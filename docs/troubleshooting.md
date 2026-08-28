# Troubleshooting Guide

## Common Issues

### 1. Workflow Not Activating

If the workflow is not activating, check the following:

*   Ensure that the `Ollama Chat Model` is correctly configured and the `llama3.2:3b` model is installed.
*   Verify that the `Webhook` node is correctly configured and the `httpMethod` is set to `POST`.
*   Check the `n8n` logs for any errors or warnings.

### 2. Error in Ollama Model

If there is an error in the Ollama model, check the following:

*   Ensure that the `llama3.2:3b` model is installed and up-to-date.
*   Verify that the `Ollama Chat Model` is correctly configured and the `promptType` is set to `define`.
*   Check the Ollama logs for any errors or warnings.

### 3. Webhook Not Responding

If the webhook is not responding, check the following:

*   Ensure that the `Webhook` node is correctly configured and the `httpMethod` is set to `POST`.
*   Verify that the `Respond to Webhook` node is correctly configured and the `responseBody` is set to `={{$json.text}}`.
*   Check the `n8n` logs for any errors or warnings.

## Troubleshooting Steps

### 1. Test the Workflow

*   Click the `Listen for test event` button on the `Webhook` node.
*   Send a POST request to the test URL.
*   Verify that the response is correct.

### 2. Check the Ollama Logs

*   Run the following command in the terminal: `ollama logs`
*   Check the logs for any errors or warnings.

### 3. Check the n8n Logs

*   Run the following command in the terminal: `n8n logs`
*   Check the logs for any errors or warnings.

### 4. Check the Workflow Configuration

*   Verify that the `Ollama Chat Model` is correctly configured and the `llama3.2:3b` model is installed.
*   Check the `Webhook` node configuration to ensure that the `httpMethod` is set to `POST`.

### 5. Check the Ollama Model Configuration

*   Verify that the `promptType` is set to `define`.
*   Check the Ollama model configuration to ensure that the `llama3.2:3b` model is installed and up-to-date.

## Example Use Cases

### 1. Testing the Workflow

*   Click the `Listen for test event` button on the `Webhook` node.
*   Send a POST request to the test URL.
*   Verify that the response is correct.

### 2. Troubleshooting the Ollama Model

*   Run the following command in the terminal: `ollama logs`
*   Check the logs for any errors or warnings.
*   Verify that the `promptType` is set to `define`.

### 3. Troubleshooting the n8n Workflow

*   Run the following command in the terminal: `n8n logs`
*   Check the logs for any errors or warnings.
*   Verify that the `Webhook` node configuration is correct.

## Conclusion

This troubleshooting guide provides steps to troubleshoot common issues with the AI News Agent workflow. By following these steps, you can identify and resolve issues with the workflow, Ollama model, and n8n configuration.
