# AI Lawyer Agent Architecture

This document describes the live lawyer discovery agent implemented by the Node API at `POST /web/api/v1/lawyers/agent`.

## Summary

The agent is an LLM-assisted search and response flow over the application's MongoDB data. It is **not a RAG system** in the usual embedding/vector-retrieval sense: the code does not create embeddings, store vectors, call a vector index, or retrieve document chunks. Instead, an LLM converts the conversation into structured category and keyword intent, then MongoDB performs a structured match and ranking against lawyer profiles. A second LLM call produces the user-facing summary from the selected lawyer records.

The LLM does not directly query the database or choose lawyer records. The API owns the database queries and controls which lawyer fields are passed into the summary prompt.

## System diagram

```mermaid
flowchart TD
    C[Web / iOS / Android client] -->|POST message, history, optional location| R[Express route\nPOST /web/api/v1/lawyers/agent]
    R --> A[agentController.chat]
    A -->|find active categories| CAT[(MongoDB Categories collection)]
    A -->|system prompt + category names + conversation| L1[OpenAI-compatible chat model\nIntent extraction]
    L1 -->|JSON: clarify? category_names, tags| A
    A -->|if unclear| Q[Clarifying question response]
    A -->|resolve category names to ObjectIds| CAT
    A -->|aggregate active lawyers; match and rank| U[(MongoDB Users collection)]
    U -->|case count lookup| CASE[(MongoDB cases collection)]
    U -->|up to 5 projected lawyer records| A
    A -->|formatted lawyer list + conversation| L2[OpenAI-compatible chat model\nSummary generation]
    L2 -->|short Spanish reply| A
    A -->|reply + lawyer cards| C
```

MongoDB is connected once by `src/app.js` using `MONGODB_URI` and Mongoose. The concrete server/database is determined by the deployment environment's URI; this code path alone does not establish which production cluster/database is currently configured. See [`../../LexOneWeb-API/INFRA.md`](../../LexOneWeb-API/INFRA.md) for the documented infrastructure configuration.

## Database access

The agent uses these collections through Mongoose models and one aggregation lookup:

| Collection | Access in the agent | Data used |
|---|---|---|
| `Categories` | `Category.find({ status: 1 })` | `name`, `frenchName`, and `arabicName` are loaded. The primary `name` values are listed in the intent prompt; all three names can resolve the model's category output to category ObjectIds. |
| `Users` | `User.aggregate(...)` | Only active tasker accounts excluding `memberType: "staff"`; category IDs and tags are matched, and profile/ranking fields are used. The returned projection is `userId`, `name`, `about`, `rating`, `location`, `image`, and `plan`. |
| `cases` | `$lookup` inside the Users aggregation | Counts a lawyer's cases where `tasker_id` matches `Users.userId` and status is not `started`. This count is a ranking tie-breaker, not content provided to the LLM. |

Relevant profile fields include `categoryIds` (category references), `tags` (free-form keywords), `location`, `credentialDocuments`, `rating`, and `plan`. The agent computes `experience` as the number of credential documents. The response formatter maps the selected profile fields into client-facing lawyer cards.

The initial category query is limited to `status: 1`. Lawyer eligibility is `role: "tasker"`, `status: 1`, and `memberType != "staff"`. `verified`, `availability`, and `onride` are not eligibility filters in this controller.

## Request and agent flow

1. **Receive request.** The route is registered in `src/routes/WebmainRoutev1.js`. The controller reads `message`, optional `history`, and optional `location`. The route has no auth middleware, and the handler expects a non-empty message.
2. **Load category vocabulary.** The controller reads active category names from MongoDB and includes the primary names in a Spanish system prompt.
3. **Extract intent with the first LLM call.** The prompt asks for JSON containing `needs_clarification`, `clarifying_question`, `category_names`, and `tags`. Prior turns are included as chat messages. If the need is too vague, the API returns the model's question without querying lawyer profiles.
4. **Resolve and retrieve.** Category names are matched against category names in Spanish, French, and Arabic, then converted to `Categories._id` values. The MongoDB lawyer aggregation matches category IDs and/or case-insensitive exact tag array values. If there are no matching lawyers, a fallback aggregation returns active non-staff lawyers overall.
5. **Rank.** Candidate lawyers are sorted by plan (`pro`, then `basic`, then other), location match, credential-document count, rating, and case count. Location is a soft boost, not a filter. The initial result is limited to five. The fallback uses plan, location, and rating and also returns up to five.
6. **Generate the presentation with the second LLM call.** The API supplies the formatted result list in the system prompt and tells the model to mention only lawyers and facts present in that list. If this call fails, the controller uses a fixed fallback sentence.
7. **Return data.** The API returns `type: "results"`, a `reply`, and a `lawyers` array. Conversation history is client-supplied on each request; the server does not persist agent chat state in this flow.

## Retrieval classification

This design is best described as **LLM intent extraction + deterministic MongoDB retrieval/ranking + LLM response wording**.

It has a RAG-like grounding property because the final response is given the retrieved lawyer records and constrained by a prompt. It does not implement document-grounded RAG: there is no corpus ingestion, chunking, embedding model, vector database/index, semantic nearest-neighbor search, or citation/source chunk assembly. Lawyer matching is based on stored category references and `tags`; the query's tags are matched against stored tag values, not semantically embedded text. Although the `about` field is projected and included in the prompt's lawyer objects, it is not part of the database match criteria.

## LLM and configuration

The controller uses the `openai` SDK's chat completions API with `OPENAI_API_BASE`, `OPENAI_API_KEY`, and `OPENAI_MODEL`. The base URL may point to an OpenAI-compatible provider; the controller itself does not identify a specific backend beyond that configuration. Up to two calls are made per successful request (intent extraction and summary); a clarification normally ends after the first call. The intent call failure returns an apology question; summary-call failure preserves the retrieved lawyer cards and uses a canned reply.

## Code references

- Route registration: `node_api/src/routes/WebmainRoutev1.js`
- Main flow, prompts, aggregation, ranking, formatting: `node_api/src/controllers/web/agentController.js`
- MongoDB connection: `node_api/src/app.js`
- Lawyer/category/tag schema: `node_api/src/models/userModel.js`
- Category schema: `node_api/src/models/categoryModel.js`
- Public request/response contract: [`../../LexOneWeb-API/Endpoints.md`](../../LexOneWeb-API/Endpoints.md), “AI Lawyer Agent (chat)”
- Deployment database context: [`../../LexOneWeb-API/INFRA.md`](../../LexOneWeb-API/INFRA.md)
