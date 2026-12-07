# Challenge 01: Connect to Cosmos DB and Foundry

**[Home](../Readme.md)** - [Next Challenge](challenge-02.md)

## Goal

Set up VS Code with GitHub Copilot, agree on the guardrails in the constitution and verify that you can reach your own Cosmos DB account and Foundry model endpoint with your Entra identity. Full code can also be found in https://github.com/rebremer/agentic-ai-bootcamp-cosmosdb.

We recommend running this hackathon in a GitHub Codespace (Visual Studio Code in your browser): on the repository page, select **Code** > **Codespaces** > **Create codespace on main**. The steps below prepare your Visual Studio Code.

## Prepare Visual Studio Code

### 1. Install Live Server

The chat app runs in your browser and needs a local web server. In a Codespace, Live Server is preinstalled, so you can skip the command below. Otherwise, install the Live Server extension (`ritwickdey.LiveServer`) from the terminal:

```text
code --install-extension ritwickdey.LiveServer
```

Check that it works: open the folder `bootcamp_chatapp`, right-click `helloworld.html` and choose **Open with Live Server**. Installing the extension does not start the server.

### 2. Fill in the connection settings

In `bootcamp_chatapp\connection.txt`, replace `<<hash during bootcamp>>` and `<<your number>>` with the values from your lab dashboard.

## Prompts

### Agree and sign in (prompts 01-02)

```text
01. Read the constitution in folder .github. Discuss its main choices and trade-offs with me. Don't deploy anything yet.
```

```text
02. Prompt me to sign in to Azure with the hackathon account and the TAP key. For the rest of the hackathon, use only this account to authenticate to Azure and to the Foundry and Cosmos DB endpoints. Don't output other users in the chat. Never save the TAP key.
```

### Check connectivity (prompts 03-04)

```text
03. Check for connectivity to the Cosmos DB endpoint and database name (COSMOS_ENDPOINT and COSMOS_DATABASE) in connection.txt. Use the Entra token with audience https://cosmos.azure.com. List all containers in the database.
```

```text
04. Check for connectivity to the Foundry endpoint (FOUNDRY_ENDPOINT) in connection.txt by asking what is the capital of France using the model deployment CHAT_DEPLOYMENT from connection.txt. Use the Entra token with audience https://cognitiveservices.azure.com
```

On 401/403, retry at most once, then stop and ask. Do not switch identities.

In a Codespace, if `az login` doesn't complete, run `az login --use-device-code` instead.

## Success criteria

* The constitution is present in `.github` and discussed, and Live Server is installed.
* Copilot lists the containers `chats`, `products` and `test` in your database.
* Copilot gets the answer Paris from your chat model (`CHAT_DEPLOYMENT`) through your Foundry endpoint.
* Only the hackathon identity was used; no credentials were exposed or committed.

## Learning resources

* [Azure Cosmos DB role-based access control](https://learn.microsoft.com/en-us/azure/cosmos-db/role-based-access-control)
* [Azure OpenAI in Foundry Models with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/managed-identity)
