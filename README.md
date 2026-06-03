# RAG with RetrievalAugmentationAdvisor 🤖📄

A Spring Boot application that brings **Retrieval-Augmented Generation (RAG)** to life using Spring AI's `RetrievalAugmentationAdvisor`, Ollama (local LLM), and Qdrant as the vector database. Instead of letting the AI answer from its general training, this app makes it answer *only* from your own documents — pretty useful when you want accurate, grounded responses.

---

## What's This Project About?

Ever asked an AI a question and got a confidently wrong answer? That's the classic "hallucination" problem. RAG solves this by first *retrieving* relevant chunks from your document store, then handing those chunks to the LLM as context before it generates a response.

This project wires all of that together using Spring AI's built-in `RetrievalAugmentationAdvisor` — which honestly does most of the heavy lifting for you.

---

## The Star of the Show — `RetrievalAugmentationAdvisor`

This is the core piece that makes everything work, so let's talk about it properly.

### What is it?

`RetrievalAugmentationAdvisor` is a Spring AI advisor that sits between your user's question and the LLM. Every time a chat request comes in, this advisor intercepts it, fetches relevant documents from the vector store, injects them into the prompt as context, and *then* lets the LLM answer. The LLM never sees just the raw question — it always sees the question *plus* the relevant document chunks.

### How it's built in this project

```java
@Bean
RetrievalAugmentationAdvisor retrievalAugmentationAdvisor(
        DocumentRetriever documentRetriever,
        @Value("classpath:/promptTemplates/systemTemplate.st") Resource promptTemplate
) {
    PromptTemplate promptTemplate1 = new PromptTemplate(promptTemplate);
    return RetrievalAugmentationAdvisor.builder()
            .documentRetriever(documentRetriever)
            .queryAugmenter(ContextualQueryAugmenter.builder()
                    .promptTemplate(promptTemplate1)
                    .allowEmptyContext(false)
                    .build())
            .build();
}
```

Let's break this down piece by piece:

#### `DocumentRetriever`
This tells the advisor *where* to look for documents. In our case, it's the Qdrant vector store:

```java
@Bean
DocumentRetriever documentRetriever(VectorStore vectorStore) {
    return VectorStoreDocumentRetriever.builder()
            .vectorStore(vectorStore)
            .similarityThreshold(0.5)   // only grab docs with 50%+ similarity
            .topK(5)                     // return at most 5 document chunks
            .build();
}
```

- **`similarityThreshold(0.5)`** — filters out documents that aren't relevant enough. If a chunk scores below 0.5 cosine similarity, it's ignored.
- **`topK(5)`** — caps how many chunks get passed to the LLM. More isn't always better — too many chunks can confuse the model or blow the context window.

#### `ContextualQueryAugmenter`
This is what actually *builds* the final prompt. It takes your prompt template file and fills in two placeholders at runtime:

- `{context}` — the retrieved document chunks
- `{query}` — the user's original question

> ⚠️ **Important:** Both `{context}` and `{query}` **must** be present in your `.st` template file. If either is missing, Spring AI throws an `IllegalArgumentException` on startup. No exceptions (pun intended).

#### `allowEmptyContext(false)`
When set to `false`, if no relevant documents are found in the vector store, the advisor returns a fallback message instead of calling the LLM with empty context. This prevents the model from making stuff up when it has nothing to go on.

Set it to `true` if you want the LLM to attempt an answer even when no documents matched.

### The Prompt Template

Located at `src/main/resources/promptTemplates/systemTemplate.st`:

```
You are an AI assistant. Answer the question ONLY using the provided document context.

Instructions:
- Only use information present in the Document_Context section.
- Do not use your own knowledge.
- If the answer is not present in the context, say: "Answer not found in the provided document."
- Keep the answer clear and concise.
- Do not hallucinate or make assumptions.

Document_Context:
{context}

Question:
{query}
```

This template is the contract between your app and the LLM. The advisor fills `{context}` and `{query}` automatically before sending the prompt.

### Where it plugs in

The advisor is registered as a default advisor on the `ChatClient`:

```java
@Bean
public ChatClient chatClient(ChatClient.Builder chatClientBuilder,
                              RetrievalAugmentationAdvisor retrievalAugmentationAdvisor) {
    return chatClientBuilder
            .defaultAdvisors(List.of(
                    new SimpleLoggerAdvisor(),
                    retrievalAugmentationAdvisor
            ))
            .build();
}
```

`SimpleLoggerAdvisor` just logs the requests/responses at debug level — handy for development. The `RetrievalAugmentationAdvisor` does the actual RAG work for every single chat call automatically.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Spring Boot 4.0.6 |
| AI Library | Spring AI 2.0.0-M8 |
| LLM | Ollama (llama3) |
| Embeddings | Ollama (mxbai-embed-large) |
| Vector Store | Qdrant |
| Document Parsing | Apache Tika |
| Container | Docker Compose |

---

## Project Structure

```
src/
├── main/
│   ├── java/com/shubham/RAG_Using_RetrievalAugementationAdvisor/
│   │   ├── config/
│   │   │   └── ChatConfig.java          # All AI beans live here
│   │   ├── controller/
│   │   │   └── RagController.java       # REST endpoints
│   │   └── RAGWithRetrievalAugementationAdvisor.java
│   └── resources/
│       ├── promptTemplates/
│       │   ├── systemTemplate.st        # Main RAG prompt (needs {context} & {query})
│       │   └── ragTemplate.st           # Optional template
│       └── application.properties
└── docker-compose.yml                   # Spins up Qdrant
```

---

## Prerequisites

Before running this, make sure you have:

- **Java 21+**
- **Docker Desktop** running (for Qdrant)
- **Ollama** installed and running locally at `http://localhost:11434`
- The following models pulled in Ollama:
  ```bash
  ollama pull llama3
  ollama pull mxbai-embed-large
  ```

---

## Getting Started

**1. Clone the repo**
```bash
git clone <your-repo-url>
cd RAG-With-RetrievalAugementationAdvisor
```

**2. Make sure Docker is running**

Spring Boot will automatically start Qdrant via Docker Compose on application startup. You don't need to do anything extra.

**3. Run the application**
```bash
./mvnw spring-boot:run
```

The app starts on port `8080`. Qdrant will be available on `localhost:6334`.

---

## API Endpoints

### Chat with your documents
```
GET /api/web-rag/chat?question=your question here
```

### Chat with a PDF
```
GET /api/web-rag/chat/pdf?question=your question here
```

Both endpoints use the `RetrievalAugmentationAdvisor` automatically — no extra wiring needed in the controller since it's a default advisor on the `ChatClient`.

---

## Configuration

```properties
# application.properties

spring.ai.vectorstore.qdrant.host=localhost
spring.ai.vectorstore.qdrant.port=6334
spring.ai.vectorstore.qdrant.collection-name=rag-with-web
spring.ai.vectorstore.qdrant.initialize-schema=true

spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.embedding.model=mxbai-embed-large
spring.ai.ollama.chat.model=llama3

# Enables advisor debug logging
logging.level.org.springframework.ai.chat.client.advisor=debug
```

---

## Common Gotchas

**App fails on startup with `IllegalArgumentException: The following placeholders must be present in the prompt template: query`**

Your `.st` template is missing `{query}` or `{context}` (or both). Both placeholders are mandatory for `ContextualQueryAugmenter`. Double-check your template file.

**Getting empty or irrelevant responses**

Try lowering the `similarityThreshold` from `0.5` to something like `0.3`. Also verify your documents were actually embedded and stored in Qdrant correctly.

**Ollama model not found**

Run `ollama list` to see what's installed. Pull the required models with `ollama pull llama3` and `ollama pull mxbai-embed-large`.

---

## How the RAG Flow Works (Step by Step)

```
User Question
      │
      ▼
RetrievalAugmentationAdvisor intercepts the request
      │
      ▼
DocumentRetriever searches Qdrant for similar chunks
(similarity > 0.5, top 5 results)
      │
      ▼
ContextualQueryAugmenter builds the final prompt
by filling {context} and {query} in the template
      │
      ▼
Ollama (llama3) generates the answer
      │
      ▼
Response returned to user
```

---

## Why Use `RetrievalAugmentationAdvisor` Over Manual RAG?

You could absolutely wire all of this manually — query the vector store yourself, format the context, build the prompt, call the LLM. But `RetrievalAugmentationAdvisor` packages that entire pipeline into a single advisor bean. You register it once, and every chat call automatically goes through the RAG pipeline. It also plays nicely with Spring AI's advisor chain, so you can stack it with other advisors like `SimpleLoggerAdvisor` without any extra plumbing.

---

## License

This project is open source. Feel free to use, modify, and build on it.

---

*Built with Spring AI, Ollama, and Qdrant. Runs entirely locally — no OpenAI API key needed.*
