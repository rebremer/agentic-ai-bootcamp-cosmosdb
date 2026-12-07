# Challenge 02: Build the chat app

**[Home](../Readme.md)** - [Previous Challenge](challenge-01.md) - [Next Challenge](challenge-03.md)

## Goal

Build a simple chat GUI, first with a mock bot and then connected to the real LLM, with the conversation history stored in Cosmos DB.

## Prompts

```text
05. Create a simple chat GUI with a mock bot in folder bootcamp_chatapp. Tell me which file to open with Live Server and what the URL is.
```

```text
06. Connect the chat to the real LLM (FOUNDRY_ENDPOINT and CHAT_DEPLOYMENT in connection.txt) and keep the conversation history in the chats container in Cosmos DB (COSMOS_ENDPOINT and COSMOS_DATABASE in connection.txt). Keep it simple according to copilot-instructions.md.
```

## Success criteria

The constitution drives most of these checks even though the prompts do not repeat them.

* Mock and live chat work in the browser, with clear mode and error messages.
* Real answers and follow-ups work, and history is stored in `chats`.
* Keyboard access and a 400 px-wide screen work; stopping keeps partial answers without empty assistant messages.
* Text is rendered safely, credentials stay git-ignored, and Copilot summarizes changes and checks.

## Learning resources

* [Azure Cosmos DB for NoSQL REST API](https://learn.microsoft.com/en-us/rest/api/cosmos-db/)
* [Azure OpenAI chat completions](https://learn.microsoft.com/en-us/azure/ai-services/openai/reference)
