# Challenge 01: Connect to Cosmos DB and Foundry

**[Home](../Readme.md)** - [Next Challenge](challenge-02.md)

## Goal

Set up VS Code with GitHub Copilot, agree on the guardrails in the constitution and verify that you can reach your own Cosmos DB account and Foundry model endpoint with your Entra identity.

## Link

All course content, including the constitution (`.github/copilot-instructions.md`), can be found in https://github.com/rebremer/agentic-ai-bootcamp-cosmosdb

## Prepare VS Code

Optional: if you work in a GitHub Codespace, create it from this repository (**Code** > **Codespaces** > **Create codespace on main**). The `.devcontainer` folder then preinstalls Live Server, the Azure CLI and forwarding of port 5500, so you can skip step 2.

Open the folder `bootcamp_chatapp` in VS Code. It contains `connection.txt`, `helloworld.html` and `products.sample.json`. Copilot builds the app in a `chatapp` subfolder of it.

1. Fill in `connection.txt`: replace `<<hash during bootcamp>>` and `<<your number>>` with the values from your lab dashboard (`CosmosEndpoint`, `FoundryEndpoint`). Use the full endpoint URLs, and keep `FOUNDRY_ENDPOINT` without a trailing slash or `/openai` suffix.
2. Install the extension "Live Server" (Ritwick Dey, `ritwickdey.LiveServer`) via the Extensions view, or run `code --install-extension ritwickdey.LiveServer`. Installing does not start the server.
3. Right-click `helloworld.html` and choose **Open with Live Server** to check that it works. In a GitHub Codespace, the page opens on the forwarded port 5500 (`https://<codespace>-5500.app.github.dev`), which you can also find in the **Ports** tab.


## Prompts

### Agree and sign in (prompts 01-02)

```text
01. Read the constitution in folder .github. Discuss its main choices and trade-offs with me. Don't deploy anything yet.
```

```text
02. Prompt for the user account and the TAP key. In the remaining of the hackathon, these accounts will be used to authenticate to Azure and the Foundry and Cosmos DB endpoints. Don't output other users in the chat. In a GitHub Codespace, sign in with az login --use-device-code.
```

### Check connectivity (prompts 03-04)

```text
03. Check for connectivity to the Cosmos DB endpoint and database name (COSMOS_ENDPOINT and COSMOS_DATABASE) in connection.txt. Use the Entra token with audience https://cosmos.azure.com. List all containers in the database.
```

```text
04. Check for connectivity to the Foundry endpoint (FOUNDRY_ENDPOINT) in connection.txt by asking what is the capital of France using the model deployment CHAT_DEPLOYMENT from connection.txt. Use the Entra token with audience https://cognitiveservices.azure.com
```

On 401/403, retry at most once, then stop and ask. Do not switch identities.

## Success criteria

* The constitution is installed and accepted, and Live Server is installed.
* Copilot lists the containers `chats`, `products` and `test` in your database.
* Copilot gets the answer Paris from your chat model (`CHAT_DEPLOYMENT`) through your Foundry endpoint.
* Only the hackathon identity was used; no credentials were exposed or committed.

## Learning resources

* [Azure Cosmos DB role-based access control](https://learn.microsoft.com/en-us/azure/cosmos-db/role-based-access-control)
* [Azure OpenAI in Foundry Models with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/managed-identity)
