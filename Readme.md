# Agentic AI bootcamp: build a bike store website with GitHub Copilot

Build **Summit & Spoke**, an outdoor and bike store website with an AI gear expert, in Visual Studio Code with GitHub Copilot. You don't write the code yourself: you steer Copilot with two things, the **constitution** and the **prompts** in the challenges.

![Example bike store website with winter vibe](images/bikeshop_website_example_winter.png)

| Item | Purpose |
|---|---|
| [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | The **constitution**: guardrails Copilot follows in every chat (plain HTML/CSS/JS, no backend, protect credentials, one step at a time). |
| [`challenges/`](challenges/challenge-01.md) | The **prompts**: numbered steps you paste into Copilot chat one at a time. |
| [`bootcamp_chatapp/`](bootcamp_chatapp) | Your working folder: it starts with `connection.txt`, `helloworld.html` and `products.sample.json`, and Copilot builds the app in it. |

## What you build

1. **Connect:** sign in with your hackathon account and reach your Cosmos DB account and Foundry model endpoint.
2. **Chat:** a mock chat, then a live chat with history stored in Cosmos DB.
3. **Product store:** vectorize `products.sample.json` into Cosmos DB and ask catalog questions with RAG.
4. **Polish:** make it look like a real outdoor and bike store, with a winter vibe.

## Prerequisites

- Visual Studio Code with GitHub Copilot (agent mode) and the Live Server extension (`ritwickdey.LiveServer`), or a GitHub Codespace of this repository (VS Code in the browser) with the same extension.
- The hackathon account and Temporary Access Pass from the organizers.
- The values from your lab dashboard (none are secrets), which you fill in `bootcamp_chatapp/connection.txt`:

| Dashboard value | Used for |
|---|---|
| `CosmosEndpoint`, `CosmosDatabase` | `COSMOS_ENDPOINT` and `COSMOS_DATABASE`: chat history and products (containers `chats`, `products`, `test`) |
| `FoundryEndpoint` | `FOUNDRY_ENDPOINT`: model base URL, without a trailing slash or `/openai` suffix |

Models are `gpt-4.1-mini` (`CHAT_DEPLOYMENT`) and `text-embedding-3-small` (`EMBEDDING_DEPLOYMENT`, 1536 dimensions). Access is Entra only, with no keys; RBAC can take a few minutes to propagate. See [`labautomation/`](labautomation/README.md) for how the environment is deployed.

## Challenges

| Challenge |
|---|
| [1 - Connect to Cosmos DB and Foundry](challenges/challenge-01.md) **<- Start here** |
| [2 - Build the chat app](challenges/challenge-02.md) |
| [3 - Build the product store with RAG](challenges/challenge-03.md) |
| [4 - Make it look like a real store](challenges/challenge-04.md) |

## How to run

1. Open the `bootcamp_chatapp` folder in VS Code and open Copilot chat.
2. Paste the prompts one by one and check each result before the next.
3. Open `bootcamp_chatapp/index.html` with Live Server (right-click, **Open with Live Server**). Live Server is not started by installing it, and the app should run through it rather than `file://`, because browsers block calls from `file://` pages to the Azure endpoints (CORS).

## Good to know

- Everything runs in the browser, locally or in a GitHub Codespace; nothing is deployed to Azure.
- In a Codespace, Live Server runs in the container and VS Code forwards port 5500. Open the forwarded URL (`https://<codespace>-5500.app.github.dev`) from the **Ports** tab, and sign in with `az login --use-device-code`, because the browser sign-in cannot redirect back to a Codespace.
- Access tokens are short-lived and kept in a git-ignored file (`bootcamp_chatapp/config.local.js`). Never commit credentials.
- Direct browser access to Azure services is fine for this bootcamp, but it is not a production architecture.
