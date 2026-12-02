1 - Authentication
Option 1 - OIDC run with a tool (KeyCloak)
Option 2 - A managed service like Auth0 supports OAuth from google, microsoft
Option 3 - Single SignOn (Sign in any one accounnt the services are linked to many accounts)

API Gateway can be built to rate limit the number of tokens (Blocks suspucious API calls)
Cloudflare, NGIX - provides web app firewall, rate limiting, load balancing.

GuardRails - Input and Output GuardRails
It should not leak any PII or sensitive information.

Semantic cache - 
Knowledge based questions can be cached.

If some questions require tool maybe u can not use semantic cache for them.

Knowledge Ingestion is happening so how fast cache should be updated and how?
You have to re-index that particular part in vector database 
It can be handled due to Change Data Capture.


Bring Human in the loop for high alert case.


1- Greetings, thanks, track an order, check order status - Deterministic business rules
2- Classify a ticket into an established category - Traditional ML classifier if suitable training data exists or use JEV.
3- Explain the standard return and refund policy - RAG with a smaller model, if it meets quality target
Models like gpt-oss(ChatGPT), Qwen(Chinise), Mistral(E.U)
4- Explain a partial refund on a split shipment. - Verified order and payment data with a more capable model.
5- Resolve a disputed refund or chargeback. - Human esclation when policy requires judgement

If-Else -> ML algorithms (regression, trees, XGBoost, SVM) -> Deep Learning (vison, speech, embeddings) -> AI Agents (planning, tool, use, memory, reasoning)

Main question to ask:
Which queries deserve the expensive models?
What threshold for cost?

For example:
Image -> Regex -> OCR -> Vision Models -> Output


Fallback Provider(Claude if OpenAPI fails)


What peak we must survive?
Which requests must answer instantly, and which can wait in queue?

We need observaliblity platform
Key Metrics
Latency, Token Consumption, Cost

We need to ensure that functional evaluations are happpening or not.

Mooreover alert can be triggered
