# System Design Notes

Interview-oriented system design diagrams for backend and AI systems.

Author: [Egor Gavrilov](https://github.com/GavrilovEgorOf)

---

## 1. LLM Gateway

```mermaid
flowchart LR
    Client --> Gateway[API Gateway]
    Gateway --> Auth[API Key Auth]
    Auth --> RL[Rate Limiter Redis]
    RL --> Cache[Prompt Cache]
    Cache --> Router[Provider Router]
    Router --> P1[Primary Provider]
    Router --> P2[Fallback Provider]
    P1 --> Usage[(Usage Logs)]
    P2 --> Usage
```

**Reference implementation:** [llm-gateway](https://github.com/GavrilovEgorOf/llm-gateway)

---

## 2. RAG Knowledge Base

```mermaid
flowchart TB
    Upload[Document Upload] --> Queue[Processing Queue]
    Queue --> Extract[Text Extraction]
    Extract --> Chunk[Chunking]
    Chunk --> Embed[Embeddings]
    Embed --> VDB[(Vector DB)]
    Query[User Question] --> QEmbed[Query Embedding]
    QEmbed --> Retrieve[Top-K Retrieval]
    VDB --> Retrieve
    Retrieve --> Rerank[Reranker]
    Rerank --> LLM[LLM with Citations]
```

**Reference:** [enterprise-rag-assistant](https://github.com/GavrilovEgorOf/enterprise-rag-assistant)

---

## 3. AI Support Triage Workflow

```mermaid
stateDiagram-v2
    [*] --> TicketReceived
    TicketReceived --> Classify
    Classify --> HighConfidence: confidence >= threshold
    Classify --> HumanQueue: confidence low
    HighConfidence --> ToolCalls
    ToolCalls --> DraftResponse
    DraftResponse --> Validate
    Validate --> Send
    HumanQueue --> HumanApproval
    HumanApproval --> Send
    Send --> AuditLog
    AuditLog --> [*]
```

---

## 4. Rate Limiter

```mermaid
flowchart LR
    Request --> Key[Build Key api_key_id]
    Key --> Redis[Redis ZSET sliding window]
    Redis --> Count{count > limit?}
    Count -->|yes| Reject429[HTTP 429]
    Count -->|no| Allow[Proceed]
```

---

## 5. File Upload and Processing

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API
    participant S3 as Object Storage
    participant Q as Queue
    participant W as Worker

    C->>API: Request presigned URL
    API->>C: Upload URL
    C->>S3: PUT file
    S3->>Q: Event object_created
    Q->>W: Process job
    W->>W: Extract chunk embed
    W->>API: Update status complete
```

---

## 6. Notification Service

```mermaid
flowchart TB
    API[POST /notifications] --> Router[Channel Router]
    Router --> Email[Email Adapter]
    Router --> Push[Push Adapter]
    Router --> Slack[Slack Adapter]
    Email --> DLQ[Dead Letter Queue]
    Push --> DLQ
    Slack --> DLQ
```

---

## 7. Background Job Queue

```mermaid
flowchart LR
    Producer --> Stream[Redis Stream / Queue]
    Stream --> Worker1[Worker]
    Stream --> Worker2[Worker]
    Worker1 --> Status[(Job Status DB)]
    Worker2 --> Status
    Worker1 --> Retry[Retry with backoff]
```

---

## 8. SaaS with Usage Limits

```mermaid
flowchart TB
    Request --> MW[Usage Middleware]
    MW --> Redis[(Redis counter)]
    MW --> Tier{Within tier limit?}
    Tier -->|yes| Handler[Business Logic]
    Tier -->|no| Limit402[402 / upgrade prompt]
    Redis --> Sync[Daily sync to Postgres]
```

---

## Study Tips

For each diagram, practice explaining: requirements, components, trade-offs, failure modes, and scaling path.
