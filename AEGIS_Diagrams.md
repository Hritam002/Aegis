# AEGIS - System Design Diagrams

This document contains the visual models for the AEGIS (AI Enhanced Geopolitical Intelligence System) architecture, database, and process flows, generated using Mermaid.js syntax. Provide these to any markdown parser that supports Mermaid to render them.

---

## 1. System Architecture Diagram

This diagram outlines the high-level decoupled architecture of the web client, backend APIs, the AI processing microservice, and the database persistence layer.

```mermaid
graph TD
    %% Client Tier
    subgraph Client Application
        UI[Next.js Web Interface]
        Map[Leaflet Map Component]
        Vault[Research Vault UI]
        ArgUI[Argument Builder UI]
    end

    %% API Gateway Layer
    subgraph API Gateway
        Nginx[Nginx / Load Balancer]
        Auth[Authentication & Rate Limiting]
    end

    %% Services Tier
    subgraph Backend Services Node.js
        ConflictAPI[Conflict Tracking API]
        DocAPI[Document Vault API]
        ArgAPI[Argument Generation API]
    end

    %% AI Microservice Tier
    subgraph AI Engine Python/FastAPI
        NLP[NLP Summarizer / NER]
        RAG[RAG Retrieval Core]
        ML[Risk Prediction Model]
        LLM[LLM Interface / OpenAI/Local]
    end

    %% Data Tier
    subgraph Persistence Layer
        DB[(PostgreSQL\nRelational Data)]
        VectorDB[(Pinecone\nVector Embeddings)]
        Cache[(Redis\nSession/Cache)]
        S3[AWS S3\nRaw Document Files]
    end

    %% Connections
    UI --> Nginx
    Map --> Nginx
    Vault --> Nginx
    ArgUI --> Nginx

    Nginx --> Auth
    Auth --> ConflictAPI
    Auth --> DocAPI
    Auth --> ArgAPI

    ConflictAPI --> DB
    ConflictAPI --> Cache

    DocAPI --> S3
    DocAPI --> DB
    DocAPI --> NLP

    ArgAPI --> RAG
    RAG --> VectorDB
    RAG --> LLM
    NLP --> VectorDB

    ML --> DB
```

---

## 2. Use Case Diagram

This diagram shows the interactions between different roles (Guest, Registered User, Analyst, Admin) and the system's core capabilities.

```mermaid
usecase
    actor Guest
    actor "Registered User" as RCP
    actor "Research Analyst" as RA
    actor Administrator as Admin

    package AEGIS_System {
        usecase "View Public Conflict Map" as UC1
        usecase "Register / Login" as UC2
        usecase "Upload Research Documents" as UC3
        usecase "Generate Debate Arguments" as UC4
        usecase "View Risk Predictions" as UC5
        usecase "Train Custom AI Models" as UC6
        usecase "Manage System & Rate Limits" as UC7
    }

    Guest --> UC1
    Guest --> UC2

    RCP --> UC1
    RCP --> UC2
    RCP --> UC3
    RCP --> UC4
    RCP --> UC5

    RA --> UC3
    RA --> UC4
    RA --> UC5
    RA --> UC6

    Admin --> UC7
```
*(Note: Use case diagrams in mermaid can also be represented as a direction graph if the environment does not support usecase natively. Here is the fallback flow representation.)*

```mermaid
graph LR
    Guest([Guest])
    User([Registered User])
    Analyst([Research Analyst])
    Admin([Administrator])

    UC1(View Public Conflict Map)
    UC2(Register / Login)
    UC3(Upload Research Documents)
    UC4(Generate Debate Arguments)
    UC5(View Risk Predictions)
    UC6(Train Custom AI Models)
    UC7(Manage System & Infrastructure)

    Guest --> UC1
    Guest --> UC2

    User --> UC1
    User --> UC3
    User --> UC4
    User --> UC5

    Analyst --> UC3
    Analyst --> UC4
    Analyst --> UC5
    Analyst --> UC6

    Admin --> UC7
```

---

## 3. Entity Relationship (ER) Diagram

This visualizes the database schema and foreign key relationships between the relational data models.

```mermaid
erDiagram
    USERS {
        uuid id PK
        string email
        string password_hash
        string role
        timestamp created_at
    }

    CONFLICTS {
        uuid id PK
        string region_name
        json geo_polygon
        string current_risk_level
        boolean active_status
    }

    VAULT_DOCUMENTS {
        uuid id PK
        uuid user_id FK
        uuid conflict_id FK
        string title
        string raw_text_s3_url
        timestamp created_at
    }

    EXTRACTED_ENTITIES {
        uuid id PK
        uuid document_id FK
        string entity_name
        string entity_type
    }

    VECTOR_EMBEDDINGS {
        uuid id PK
        uuid document_id FK
        string text_chunk
        vector embedding_vector "size 1536"
    }

    ARGUMENTS_HISTORY {
        uuid id PK
        uuid user_id FK
        string topic
        text generated_text
        json cited_document_ids
    }

    %% Relationships
    USERS ||--o{ VAULT_DOCUMENTS : "uploads"
    USERS ||--o{ ARGUMENTS_HISTORY : "generates"
    CONFLICTS ||--o{ VAULT_DOCUMENTS : "categorizes"
    VAULT_DOCUMENTS ||--|{ VECTOR_EMBEDDINGS : "chunked_into"
    VAULT_DOCUMENTS ||--o{ EXTRACTED_ENTITIES : "contains"
```

---

## 4. Class Diagram

This diagram displays the object-oriented structure of the backend processing logic, mainly focusing on the AI generation pipeline.

```mermaid
classDiagram
    class User {
        +UUID id
        +String email
        +String role
        +login()
        +uploadDocument()
        +generateArgument()
    }

    class DocumentProcessor {
        -String s3Bucket
        +parsePDF(file: File) String
        +chunkText(text: String) List~String~
    }

    class NLP_Engine {
        +summarize(text: String) String
        +extractEntities(text: String) List~Entity~
    }

    class VectorDatabase {
        -String pineconeIndex
        +storeEmbeddings(chunks: List~Vector~)
        +querySimilar(vector: Vector, topK: Int) List~DocumentChunk~
    }

    class RAG_Core {
        +retrieveContext(query: String) String
        +constructPrompt(topic: String, context: String) String
    }

    class LLM_Interface {
        -String apiKey
        +generateResponse(prompt: String) String
    }

    class ConflictPredictor {
        -Model xgboostModel
        +calculateRisk(indicators: List~Float~) RiskLevel
    }

    User --> DocumentProcessor : uses
    DocumentProcessor --> NLP_Engine : calls
    NLP_Engine --> VectorDatabase : stores into
    User --> RAG_Core : requests argument
    RAG_Core --> VectorDatabase : queries
    RAG_Core --> LLM_Interface : sends prompt
```

---

## 5. Sequence Diagram: Argument Generation (RAG) Flow

This diagram traces the exact sequence of technical steps when a user requests a debate argument, showing how the UI, Node API, Python AI Engine, Vector DB, and LLM interact over time.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Frontend (Next.js)
    participant Backend API (Node.js)
    participant AI Engine (FastAPI)
    participant VectorDB (Pinecone)
    participant LLM (OpenAI)

    User->>Frontend (Next.js): Selects Country & Topic (e.g., "Nuclear Disarmament")
    Frontend (Next.js)->>Backend API (Node.js): POST /api/v1/ai/generate-argument
    Backend API (Node.js)->>AI Engine (FastAPI): Forward Request (Extract Topic Keywords)
    AI Engine (FastAPI)->>VectorDB (Pinecone): Query Similarity (Embedding Vector of Topic)
    VectorDB (Pinecone)-->>AI Engine (FastAPI): Return Top 5 Relevant Chunks (Context)
    AI Engine (FastAPI)->>AI Engine (FastAPI): Construct RAG Prompt (Topic + Context)
    AI Engine (FastAPI)->>LLM (OpenAI): Generate Argument passing Prompt
    LLM (OpenAI)-->>AI Engine (FastAPI): Generated Debate Argument & Counter-arguments
    AI Engine (FastAPI)-->>Backend API (Node.js): JSON Response (Argument + Citations)
    Backend API (Node.js)-->>Frontend (Next.js): HTTP 200 OK (Data payload)
    Frontend (Next.js)-->>User: Renders Argument and Source Links in UI
```

---

## 6. Activity Diagram: Document Upload & AI Processing

This activity diagram outlines the conditional flow of what happens when a user uploads a new research document to the vault.

```mermaid
stateDiagram-v2
    [*] --> UploadFile
    UploadFile --> ValidateFormat
    
    state check_format <<choice>>
    ValidateFormat --> check_format
    
    check_format --> RejectFile : Invalid (e.g. .exe)
    RejectFile --> [*]
    
    check_format --> StoreInS3 : Valid (PDF/DOCX/TXT)
    StoreInS3 --> ExtractText
    
    ExtractText --> ChunkData
    
    state parallel_processing {
        ChunkData --> VectorizeText
        ChunkData --> NER_Extraction
        ChunkData --> Summarization
    }
    
    VectorizeText --> StoreInVectorDB
    NER_Extraction --> StoreInPostgreSQL
    Summarization --> StoreInPostgreSQL
    
    StoreInVectorDB --> UpdateUI
    StoreInPostgreSQL --> UpdateUI
    
    UpdateUI --> [*]
```
