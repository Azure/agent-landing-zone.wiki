In the following link will find the Pricing Model that include all the components of the solution

https://azure.com/e/29531a390e37445eab2aad306e079a9c

We should update the Parameters of the following components: 

- Number of Private Links
- Azure Functions (Instances to escalate, default 1)
- Storage Account (Currently 1TB by default)
- Azure OpenAI (Prompt): Calculated for (2.000 tokens for Prompt) for 1M of Messages Monthly
- Azure OpenAI (Completion) Calculated for (400 Characters = 136 Tokens) of response size.
- Cognitive Search (1 Replica + 1 Partition) 
- Semantic Search (Based on 1M of Queries)
- Cosmos DB (10 GB)

This is a reference model on pricing of the solution. 

The following information is required to improve the accuracy of the calculation:
  Numbers based on the example above: 
- Number of Messages (1 Millon)
- Prompt Size (2000 tokens)
- Maximum numbers of characters in Response (400 characters)
- Storage Required for all documents (1TB).