# Challenge 03: Build the product store with RAG

**[Home](../Readme.md)** - [Previous Challenge](challenge-02.md) - [Next Challenge](challenge-04.md)

## Goal

Vectorize the product catalog into Cosmos DB and use it to answer questions with retrieval-augmented generation (RAG).

## Prompts

```text
07. Vectorize the product file bootcamp_chatapp/products.sample.json and add the products to the products container in Cosmos DB (COSMOS_ENDPOINT and COSMOS_DATABASE in connection.txt). Use the embeddings model EMBEDDING_DEPLOYMENT ("text-embedding-3-small") at FOUNDRY_ENDPOINT in connection.txt.
```

```text
08. Connect the chat GUI in bootcamp_chatapp/index.html to the vectorized products container in Cosmos DB, such that I can ask questions about the products and keep chat history working.
```

## Success criteria

* Each imported product has a 1536-dimensional `embedding` in `products`.
* Catalog answers use retrieved products; follow-ups and chat history still work.
* Browser checks pass, queries are bounded, errors are visible, and text and credentials remain safe.

## Learning resources

* [Vector search in Azure Cosmos DB for NoSQL](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/vector-search)
* [Embeddings with Azure OpenAI](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/embeddings)
