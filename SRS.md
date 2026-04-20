# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

## Project Name
**AEGIS – AI Enhanced Geopolitical Intelligence System**
Version: 1.1
Date: March 2026

---

# 1. INTRODUCTION

## 1.1 Purpose
This document describes the functional and non-functional requirements of **AEGIS**, an AI-driven geopolitical intelligence platform designed to assist:
* Model United Nations delegates
* Policy researchers
* International relations students
* Geopolitical analysts

The system integrates **conflict monitoring, research organization, and AI-powered argument generation**, leveraging modern web development frameworks and natural language processing.

---

## 1.2 Scope
AEGIS will:
* Track geopolitical conflicts worldwide via interactive mapping.
* Provide research document management with cloud-based vector storage.
* Analyze documents using **NLP (Natural Language Processing)**.
* Generate debate arguments using **Generative AI models (LLMs)**.
* Predict conflict escalation risk using **Machine Learning (Predictive Analytics)**.

The platform will integrate open datasets including:
* UN conflict reports and resolutions
* Global economic indicators (World Bank, IMF)
* Global news feeds (NewsAPI, GDELT)
* Policy documents and treaties

---

## 1.3 Definitions
| Term | Description |
|---|---|
| NLP | Natural Language Processing |
| LLM | Large Language Model (e.g., OpenAI, LLaMA) |
| Conflict Node | A geographic location with ongoing geopolitical tensions |
| Research Vault | Secure storage system for documents and extracted entities |
| Argument Builder | AI-assisted debate argument and counter-argument generator |
| RAG | Retrieval-Augmented Generation (used for argument citing) |

---

# 2. OVERALL DESCRIPTION

## 2.1 Product Perspective
AEGIS is a **modern web-based intelligence system** composed of highly decoupled, scalable components:
* **Frontend Web Application (Client):** Next.js / React application.
* **Backend REST/GraphQL API:** Node.js processing layer.
* **AI Processing Engine:** Python microservice using FastAPI.
* **Database Layer:** PostgreSQL (Relational) + Pinecone/Weaviate (Vector DB for AI).

## 2.2 Usable System Components (For Linking Results)
These core components define the modules that will be built and linked across the platform:

### Frontend (UI/UX Components)
* `<ConflictMapWrapper />`: Interactive Leaflet/Mapbox component displaying live global tension hotspots.
* `<DocumentUploader />`: Drag-and-drop zone indexing files directly into the vector database.
* `<EntityKnowledgeGraph />`: React Flow visualization showing relations between countries, organizations, and treaties.
* `<ArgumentGeneratorPanel />`: Chat-like interface utilizing RAG to generate cited geopolitical arguments.
* `<RiskGauge />`: Visualization component showing the calculated ML risk score of a given region.
* `<TimelineEventStepper />`: Chronological visualization of historical events per conflict.

### Backend (API Routes)
* `GET /api/v1/conflicts`: Retrieves active conflicts (GeoJSON format).
* `POST /api/v1/vault/upload`: Handles document parsing, chunking, and vector embedding.
* `POST /api/v1/ai/generate-argument`: Triggers the LLM with context from the Research Vault.
* `GET /api/v1/news/aggregate`: Fetches and caches contextual news for a specific region.

### AI/ML Modules
* **`NLP_Summarizer`**: Extractive and abstractive summarization of heavy UN PDFs.
* **`NER_Extractor`**: Named Entity Recognition module isolating geopolitical entities.
* **`Escalation_Predictor`**: XGBoost/RandomForest model predicting future tension levels.

---

## 2.3 User Classes
| User Type | Permissions |
|---|---|
| Guest | View public conflicts, read high-level summaries. |
| Registered User | Private Research Vault, generate customized arguments, save maps. |
| Research Analyst | Upload bulk datasets, train custom entity models. |
| Administrator | System monitoring, user management, API rate limiting control. |

---

## 2.4 Operating Environment
* **Frontend:** Next.js (App Router), React, Tailwind CSS, Mapbox/Leaflet
* **Backend:** Node.js, Express/NestJS, Prisma ORM
* **AI Engine:** Python, FastAPI, HuggingFace Transformers, LangChain
* **Database:** PostgreSQL (Core Data), Pinecone (Vector Embeddings), Redis (Caching)
* **Deployment:** Docker, AWS (EC2/ECS) or Vercel + Render

---

# 3. SYSTEM FEATURES

## 3.1 Global Conflict Monitoring
**Description:** Displays geopolitical tensions on an interactive map using `<ConflictMapWrapper />`.
**Functional Requirements:**
* FR-1: Map component must render GeoJSON data for conflict zones.
* FR-2: Clicking a `<ConflictNode />` triggers `GET /api/v1/conflicts/:id` to fetch timeline and actors.

## 3.2 Research Vault (Document Management)
**Description:** Secure document storage linked to the AI engine via `<DocumentUploader />`.
**Functional Requirements:**
* FR-3: Users upload PDF/TXT/DOCX files. System chunks text and creates vector embeddings.
* FR-4: System tags documents automatically using `NER_Extractor`.

## 3.3 Argument Builder
**Description:** `<ArgumentGeneratorPanel />` generates debate arguments using RAG.
**Functional Requirements:**
* FR-5: User inputs a resolution topic and target country.
* FR-6: AI retrieves top-K relevant documents from the Vector DB.
* FR-7: System returns generated arguments, counter-arguments, and exact source citations.

## 3.4 AI Document Processing (Entity Graph)
**Description:** Uses `<EntityKnowledgeGraph />` to visualize parsed NLP data.
**Functional Requirements:**
* FR-8: System identifies relationships (e.g., "Country A" -> sanctions -> "Country B").
* FR-9: Clicking an entity filters the Research Vault.

## 3.5 Conflict Risk Prediction
**Description:** Displays the `Escalation_Predictor` output via `<RiskGauge />`.
**Functional Requirements:**
* FR-10: ML pipeline recalculates risk levels asynchronously daily based on news sentiment.
* FR-11: Classifies risk as Low, Moderate, High, or Critical.

---

# 4. DATA REQUIREMENTS (ENHANCED SCHEMA)

Below is the linking schema bridging the relational and vector databases.

**`Users` Table**
`id (UUID), email, password_hash, role, created_at`

**`Conflicts` Table**
`id (UUID), region_name, geoJSON_polygon, current_risk_level, active_status`

**`Vault_Documents` Table**
`id (UUID), user_id (FK), conflict_id (FK), title, raw_text_s3_url, created_at`

**`Vector_Embeddings` (Pinecone)**
`id (UUID), document_id (FK), text_chunk, embedding_vector[1536]`

**`Extracted_Entities` Table**
`id (UUID), document_id (FK), entity_name (e.g., "NATO"), entity_type (Organization)`

**`Arguments_History` Table**
`id (UUID), user_id (FK), topic, generated_text, cited_document_ids (Array[FK])`

---

# 5. NON-FUNCTIONAL REQUIREMENTS

## 5.1 Performance
* Map rendering (Tile loading) < 1.5 seconds.
* RAG Argument Generation < 8 seconds (streaming response preferred).
* Database queries optimized with appropriate indexing.

## 5.2 Security
* JWT-based authentication (OAuth2 / NextAuth).
* Role-based access control (RBAC) on API routes.
* Data encryption at rest (AES-256) and in transit (TLS 1.3).

---

# 6. FUTURE ENHANCEMENTS
* Real-time WebSocket notifications for breaking news in a tracked conflict zone.
* Voice-to-text integration for processing diplomatic speeches.
* Predictive satellite imagery analysis integration.
