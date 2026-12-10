# SQUID AI — DETAILED ARCHITECTURE DOCUMENT — V4.3

**Squid AI — Intelligent Search Platform for IGE Auditors**  
**Crédit Agricole Corporate & Investment Bank (CA-CIB)**  
**Classification affichée : Usage Interne**

> **Transcription des captures d'écran fournies (15 images, dont une vue en double).**
> Texte conservé dans sa langue d'origine (anglais). Les pages ont été remises dans un ordre logique.
> Certains passages et schémas sont partiellement visibles, et plusieurs pages du document original ne figurent pas dans les captures. Les passages non récupérables sont signalés par `[illisible]` ou `[tronqué]`. Cette transcription ne constitue pas la reproduction intégrale du document original.

## Document control

| Version | Description | Author | Creation Date | Diffusion Date | Status |
|---|---|---|---|---|---|
| V1 | Initial Architecture Document | AI Team | 2025-07-31 | 2025-07-31 | Draft |

| Version | Validator Name | Validation Date |
|---|---|---|
| V1 | | |

> **NB:** the comments in th… [texte masqué par l'image sur la capture]

## Table of contents (visible extract)

- 4.1.3 Framework
- 4.1.4 Major principles
- 4.1.5 Organization
- 4.1.6 Front-end optimization & frugality
- 4.1.7 Detailed description
- 4.2 Service Layer
  - 4.2.1 General description
  - 4.2.2 Layer function
  - 4.2.3 Framework
  - 4.2.4 Major principles
  - 4.2.5 Organization
  - 4.2.6 Service optimization & frugality
  - 4.2.7 Detailed description
- 4.3 Data Access Layer
  - 4.3.1 General description
  - 4.3.2 Layer function
  - 4.3.3 Framework
  - 4.3.4 Major principles
  - 4.3.5 Organization
  - 4.3.6 Data Minimization processes
  - 4.3.7 Physical model of data
    - 4.3.7.1 Physical data model schema
    - 4.3.7.2 Tables list
- 4.4 Transversal layer
  - 4.4.1 Transaction
  - 4.4.2 Error management
  - 4.4.3 Logging
  - 4.4.4 Internationalization
  - 4.4.5 Security
  - 4.4.6 Monitoring
  - 4.4.7 Exception handling
  - 4.4.8 Others
- 4.5 Batch treatment
  - 4.5.1 `<Treatment name>`
    - 4.5.1.1 Objective
    - 4.5.1.2 Sequencing
    - 4.5.1.3 Specifications

---

# 1. Application Card

## 1.1 General Information

| Field | Value |
|---|---|
| Application code | MAIS |
| Application name | My Audit Intelligent Search |
| Business Line | IGE |
| IT Line | AIF |
| Application Manager | TBD |
| Business Sponsor | IGE Audit Team |

## 1.2 Functional Description

Squid AI is an intelligent search platform designed specifically for IGE (Internal General Evaluation) auditors. The platform leverages advanced AI technologies including Retrieval-Augmented Generation (RAG) and Graph RAG to provide sophisticated search capabilities across audit documents, recommendations and follow ups.

| Functions | Description |
|---|---|
| Intelligent Document Search | AI-powered search across audit documents with semantic understanding |
| RAG-based Query Processing | Context-aware responses using retrieval-augmented generation |
| Graph RAG Implementation | Relationship-based search using knowledge graphs |
| Document Analysis & Insights | Automated analysis of audit documents with key insights extraction |
| Audit Trail Generation | Comprehensive audit trails for all search activities and findings |

## 1.3 Check List on Securing Payment

NA

## 1.4 Reference Documents

| Reference | Title | Provider |
|---|---|---|
| GAD-001 | Global Architecture Document | Enterprise Architecture |
| REQ-001 | Business Requirements Document | IGE Audit Team |

---

# 2. Non-Functional Constraints

## 2.1 End-users Typology and location

| Environment | Organizational Entity | Profile Name | Geographical Localization | Number of users | Estimated Simultaneous users | Usage Frequency | Timeframe of usage | Specific Needs Software requirements |
|---|---|---|---|---:|---:|---|---|---|
| Production | CACIB | | Paris | 50 | 6 | Daily | Working Hours | Standard Browser |
| Pre-PROD | CACIB | | Paris | 50 | 6 | Daily | Working Hours | Standard Browser |
| Dev | GIT | | Paris | 5 | 2 | Daily | Working Hours | Standard Browser |

## 2.2 Deployment Constraints

- We make sure that CI/CD credentials are securely configured as Variables on Gitlab.
- All the infrastructure is on-premise.
  - For Applications, we use Gitlab and Argocd to deploy applications.
  - For Models, we use RunAI CI to deploy the models.

## 2.3 Usage and Performance Requirements

| Functions | Time Frames | Response Time | User Role | Frequency |
|---|---|---|---|---|
| Document Search | Business Hours | < 6 seconds | Auditor | High |
| RAG Query Processing | Business Hours | < 8 seconds | Senior Auditor | Medium |
| Graph RAG Analysis | Business Hours | < 10 seconds | Senior Auditor | Medium |
| Document Upload/Indexing | 24/7 | < 5 minutes | System | Low |

---

# 3. Overall Application Architecture

## 3.1 Applicative Design Overview

### 3.1.1 General Description

Squid AI follows a modern microservices architecture designed for AI-powered search capabilities. The system is built around several key architectural patterns:

- Event-driven architecture for real-time document processing
- Microservices pattern for scalable and maintainable components
- CQRS (Command Query Responsibility Segregation) for optimized read/write operations
- API Gateway pattern for centralized access management
- Repository pattern for data access abstraction

The architecture is designed to handle large volumes of audit documents while providing fast, intelligent search capabilities through advanced AI technologies.

## 3.2 General Technical Architecture

### 3.2.1 Architecture Scheme Analysis

Based on the provided architecture diagram, the Squid AI system consists of several interconnected layers and components:

**Architecture diagrams:** Two diagrams are displayed in the source screenshot, but their small labels are not reliably readable. The following pages describe their components in text.

For more detailed view, can you please follow the easymap diagram.

`https://ca-cib.leanix.net/cacib/diagrams/freedraw/d6146a44-971d-40fa-bf5e-9649c39748fc?returnUrl=%2Fdiagrams%2Foverview%2Fall-diagrams`

### 1. Overall Architecture Pattern

The diagram shows a **layered microservices architecture** with clear separation of concerns:

- **External Interface Layer** (top)
- **Presentation/Gateway Layer**
- **Service/Processing Layer** (middle — the pink/red section)
- **Data Storage Layer** (bottom)
- **Infrastructure/Cross-cutting Layer** (green section)

### 2. External Interface Layer

- **Web Clients:** Multiple user interfaces for different user types
- **API Consumers:** External systems that consume the platform's APIs

### 3. API Gateway & Load Balancing

- **API Gateway:** Central entry point for all requests, handling:
  - Authentication and authorization
  - Rate limiting and throttling
  - Request routing and transformation
- **Load Balancer:** Distributes incoming traffic across multiple service instances

### 4. Core Service Layer (Pink/Red Section)

This is the heart of the Squid AI platform with multiple specialized services:

**Search & Query Services:**

- **Search Service:** Handles traditional keyword-based searches
- **Intelligent Query Processor:** Advanced query understanding and processing
- **Query Optimizer:** Optimizes search queries for better performance

**AI/ML Services:**

- **RAG Engine:** Retrieval-Augmented Generation for intelligent responses
- **Graph RAG:** Enhanced RAG with knowledge graph capabilities
- **LLM Service:** Large Language Model integration
- **Embedding Service:** Vector embeddings for semantic search
- **Data processor:** Data processing capabilities

**Document Processing:**

- **Document Ingestion:** Handles document upload and initial processing
- **Content Extraction:** Extracts text and metadata from various document formats
- **Document Analyzer:** Analyzes document structure and content

**Knowledge Management:**

- **Knowledge Graph Builder:** Constructs and maintains knowledge graphs
- **Relationship Extractor:** Identifies relationships between entities
- **Entity Recognition:** Named Entity Recognition (NER) capabilities

### 5. Data Storage Layer (Bottom)

Multiple specialized data stores for different use cases:

**Primary Databases:**

- **Vector Database:** Stores document embeddings for semantic search
- **Graph Database:** Stores entity relationships and knowledge graphs
- **Document Store:** Raw document storage (likely object storage)
- **Relational Database:** Structured data, user management, metadata

**Caching & Indexing:**

- **Redis Cache:** In-memory caching for frequently accessed data
- **Search Index:** Elasticsearch or similar for full-text search
- **Query Cache:** Caches frequently executed queries

### 6. Infrastructure Layer (Green Section)

Cross-cutting concerns and infrastructure services:

**Container Orchestration:**

- **Kubernetes:** Container orchestration platform
- **Container Registry:** Docker image storage and management
- **Service Mesh:** Inter-service communication management

**Message Queue & Streaming:**

- **Message Queue:** Asynchronous communication between services
- **Event Streaming:** Real-time data processing pipeline
- **Workflow Engine:** Orchestrates complex data processing workflows

**Monitoring & Observability:**

- **Ingestion Monitoring:**
  - Assignment ingestions and Recommendation report ingestions are monitored on CAGIP absana dashboard
  - Datasource is from PostgresSQL (Sanitized data is pushed to cocoon monitoring db)
  - Redis messages are also monitored using plugin of Grafana.
- **Retrieval Monitoring:**
  - Using MongoDB statistics: **For future release.**
- **Monitoring Service:** System health and performance monitoring
- **Logging Service:** Centralized log aggregation and analysis
- **Metrics Collection:** Performance metrics and analytics

**Security & Compliance:**

- **Authentication Service:** User authentication and token management
- **Authorization Service:** Role-based access control
- **Audit Service:** Compliance and audit trail management

### 7. Data Flow Architecture

**Document Processing Pipeline:**

1. Ingestion → Content Extraction → Document Processing → Embedding Generation → Storage
2. **Knowledge Graph Construction:** Entities and relationships are extracted and stored in the graph database

**Query Processing Pipeline:**

1. User Query → Query Processor → RAG Engine → Vector Search + Graph Search → Response Generation
2. **Intelligent Routing:** Queries are routed to appropriate services based on intent

**Search Enhancement:**

- **Semantic Search:** Using vector embeddings for meaning-based search
- **Graph-Enhanced Search:** Leveraging knowledge graphs for contextual results
- **Hybrid Approach:** Combining traditional search with AI-powered capabilities

### 8. Key Architectural Patterns

**Microservices Architecture:**

- Each service has a single responsibility
- Services communicate via APIs and message queues
- Independent deployment and scaling

**Event-Driven Architecture:**

- Asynchronous processing using message queues
- Event sourcing for audit trails
- Real-time data processing capabilities

**CQRS (Command Query Responsibility Segregation):**

- Separate read and write operations
- Optimized data models for different use cases
- Better performance and scalability

### 9. Scalability & Performance Considerations

**Horizontal Scaling:**

- Stateless services that can be scaled independently
- Load balancing across multiple instances
- Auto-scaling based on demand

**Caching Strategy:**

- Multi-level caching (application, database)
- Cache invalidation strategies
- Performance optimization

**Data Partitioning:**

- Shared databases for large datasets
- Distributed vector storage
- Optimized indexing strategies

### 10. Integration Points

**External Systems:**

- **Data Sources:** Integration with various document repositories
- **Identity Providers:** SSO and authentication systems
- **Audit Systems:** Compliance and regulatory reporting

**API Design:**

- RESTful APIs for standard operations
- GraphQL for flexible data querying
- WebSocket for real-time updates

This architecture represents a sophisticated, enterprise-grade intelligent search platform designed for IGE auditors, providing advanced AI capabilities including RAG and Graph RAG for intelligent document analysis and search.

### Component view by layer (additional text accompanying diagrams)

**EXTERNAL LAYER (Yellow):**

- **Web Client:** Browser-based interface for auditors to interact with the system
- **External APIs:** Integration points for third-party audit tools and systems

**PRESENTATION LAYER (Blue):**

- **API Gateway:** Central entry point managing authentication, rate limiting, and request routing
- **Load Balancer:** Distributes incoming requests across multiple service instances
- **Web Application:** React-based frontend providing the user interface

**SERVICE LAYER (Red/Pink):**

- **Search Service:** Core search functionality with semantic search capabilities
- **RAG Service:** Retrieval-Augmented Generation service for context-aware responses
- **Graph RAG Service:** Advanced relationship-based search using knowledge graphs
- **Document Processing Service:** Handles document ingestion, parsing, and indexing
- **Analytics Service:** Provides search analytics and usage insights
- **User Management Service:** Handles authentication, authorization, and user preferences

**DATA LAYER (Green):**

- **Vector Database:** Stores document embeddings for semantic search
- **Graph Database:** Manages relationships and entities for Graph RAG
- **Document Store:** Primary storage for audit documents and metadata
- **Cache Layer:** Redis-based caching for improved performance
- **Search Index:** Elasticsearch for fast text-based search capabilities

**AI/ML LAYER (Light Blue):**

- **LLM Engine:** Large Language Model for natural language processing
- **Embedding Service:** Converts documents and queries into vector representations
- **Knowledge Graph Builder:** Constructs and maintains knowledge graphs from documents
- **Model Registry:** Manages AI model versions and deployments

**INFRASTRUCTURE LAYER (Gray):**

- **Container Orchestration:** Kubernetes for container management
- **Message Queue:** Apache Kafka for asynchronous processing
- **Monitoring & Logging:** Comprehensive observability stack
- **Storage Services:** Distributed file storage and backup systems

### 3.2.2 Frameworks & Development Tools

| Software | Version | License Purchase Required (Y/N) | Software Factory Standard (Y/N) |
|---|---|---|---|
| Python | 3.11+ | N | Y |
| FastAPI | 0.100+ | N | Y |
| React.js | 18.x | N | Y |
| TypeScript | 5.x | N | Y |
| Elasticsearch | 8.x | N | Y |
| Neo4j | 5.x | N | Y |
| Redis | 7.x | N | Y |
| Docker | 24.x | N | Y |
| RunAI | 2.4 | Y (mutual) | Y |
| Cocoon-database-manager | 4.0.8 | N | Y |
| Cocoon-shared-components | 3.0.3 | N | Y |
| pydantic | 2.11.5 | N | Y |
| Pymongo[encryption] | 4.5 | N | Y |
| uvicorn | 0.24 | N | Y |
| boto3 | 1.35.81 | N | Y |
| pypdf2 | 3.0.1 | N | Y |
| Agno | 1.8.1 | N | Y |
| jarvis-adk[runai] | 0.1.0.a1 | N | Y |

**Infrastructure** (table continues across two screenshots):

| Infrastructure | Version | Localization | Mutualized or Dedicated |
|---|---|---|---|
| Postgres-SQL (Pgvector) | 15.12 | Diderot D'alembert | Cocoon Mutualized |
| MongoDB | 7.0.28 | Diderot D'alembert | Cocoon Mutualized |
| Neo4j (Community) | 5.27.0 | Diderot D'alembert | Dedicated |
| S3 (ECS) | CAGIP | Diderot D'alembert | Dedicated |
| RunAI | 2.18 | Marcoussis | Cocoon Mutualized |
| Redis | 7.4.3 | Diderot D'alembert | Dedicated |
| Kubernetes (MAIS) | CAGIP | Diderot D'alembert | Dedicated |
| Grafana (Community) | 12.2.0 | Kubernetes (MAIS) | Dedicated |
| MLFlow | 3.5.1 | Diderot D'alembert | Cocoon Mutualized |

**LLM models:**

| LLM model | Version | Purpose |
|---|---|---|
| GPT-OSS – 120b | N/A | Retrieval |
| Qwen – 30b | N/A | Visual Chunk Summarization |
| Bge-3 | N/A | Embedding |

---

# 4. RAG and Graph RAG Implementation

## 4.1 RAG (Retrieval-Augmented Generation) Architecture

The RAG implementation in Squid AI provides context-aware responses by combining information retrieval with language generation:

### DOCUMENT INGESTION PIPELINE

1. **Document Upload:** Auditors upload documents through the web interface
2. **Text Extraction:** Extract text from various formats (PDF, Word, Excel, etc.)
3. **Chunking:** Split documents into semantic chunks for better retrieval
4. **Embedding Generation:** Convert text chunks into vector embeddings using specialized models
5. **Vector Storage:** Store embeddings in a vector database (Pinecone/Weaviate)
6. **Metadata Indexing:** Index document metadata for filtering and faceted search

### QUERY PROCESSING PIPELINE

1. **Query Analysis:** Parse and understand user intent
2. **Query Embedding:** Convert user query into vector representation
3. **Similarity Search:** Find most relevant document chunks using vector similarity
4. **Context Assembly:** Gather relevant chunks and metadata
5. **Prompt Engineering:** Construct prompts with context and query
6. **LLM Processing:** Generate response using Large Language Model
7. **Response Post-processing:** Format and validate the response
8. **Source Attribution:** Provide references to source documents

### KEY COMPONENTS

- **Embedding Models:** Specialized models for audit domain (fine-tuned BERT/RoBERTa)
- **Vector Database:** High-performance similarity search capabilities
- **Chunk Management:** Intelligent document segmentation with overlap
- **Context Window Optimization:** Efficient use of LLM context limits
- **Relevance Scoring:** Advanced scoring mechanisms for result ranking

## 4.2 Graph RAG Architecture

Graph RAG extends traditional RAG by incorporating relationship information through knowledge graphs:

### KNOWLEDGE GRAPH CONSTRUCTION

1. **Entity Extraction:** Identify entities (people, organizations, regulations, processes)
2. **Relationship Mining:** Extract relationships between entities using NLP
3. **Graph Building:** Construct knowledge graph with nodes and edges
4. **Graph Enrichment:** Add external knowledge sources and ontologies
5. **Graph Validation:** Ensure consistency and accuracy of relationships
6. **Incremental Updates:** Continuously update graph with new documents

### GRAPH-ENHANCED QUERY PROCESSING

1. **Query Entity Recognition:** Identify entities mentioned in user queries
2. **Graph Traversal:** Explore related entities and relationships
3. **Subgraph Extraction:** Extract relevant subgraphs for context
4. **Path Analysis:** Analyze relationship paths for deeper insights
5. **Hybrid Retrieval:** Combine vector similarity with graph relationships
6. **Context Augmentation:** Enrich context with relationship information
7. **Graph-Aware Generation:** Generate responses considering entity relationships

### ADVANCED CAPABILITIES

- **Multi-hop Reasoning:** Answer questions requiring multiple relationship steps
- **Temporal Analysis:** Track changes in relationships over time
- **Compliance Mapping:** Map regulatory requirements to audit evidence
- **Risk Propagation:** Understand how risks propagate through relationships
- **Pattern Detection:** Identify recurring patterns in audit findings

### GRAPH DATABASE FEATURES

- **Neo4j Integration:** High-performance graph database for complex queries
- **Cypher Queries:** Sophisticated graph query language for relationship exploration
- **Graph Algorithms:** Built-in algorithms for centrality, community detection
- **Visualization:** Interactive graph visualization for auditors
- **Schema Management:** Flexible schema evolution for audit domains

---

# 5. AI Components and Services

## LARGE LANGUAGE MODEL (LLM) ENGINE

- **Primary Models:** Qwen or on-premises alternatives
- **Domain Adaptation:** Fine-tuned models for audit terminology
- **Multi-language Support:** Support for multiple languages in audit documents
- **Safety Measures:** Content filtering and bias detection
- **Performance Optimization:** Model quantization and caching strategies

## EMBEDDING SERVICES

- **Text Embeddings:** Specialized embeddings for audit documents
- **Multilingual Models:** Support for documents in multiple languages
- **Domain-Specific Models:** Fine-tuned on audit and compliance data
- **Batch Processing:** Efficient processing of large document collections
- **Real-time Inference:** Fast embedding generation for live queries

## NATURAL LANGUAGE PROCESSING

- **Named Entity Recognition:** Extract audit-relevant entities
- **Relation Extraction:** Identify relationships between entities
- **Sentiment Analysis:** Analyze tone and sentiment in audit findings
- **Classification:** Categorize documents by type, risk level, importance
- **Summarization:** Generate concise summaries of long documents

## KNOWLEDGE GRAPH AI

- **Graph Neural Networks:** Advanced reasoning over graph structures
- **Entity Linking:** Connect entities to external knowledge bases
- **Ontology Management:** Maintain audit domain ontologies
- **Graph Completion:** Predict missing relationships in the graph
- **Anomaly Detection:** Identify unusual patterns in relationships

## SEARCH INTELLIGENCE

- **Query Understanding:** Interpret complex audit queries
- **Intent Classification:** Understand user search intent
- **Query Expansion:** Enhance queries with related terms
- **Result Ranking:** Intelligent ranking of search results
- **Personalization:** Adapt results to user preferences and role

---

# 6. Security and Compliance

## AUTHENTICATION & AUTHORIZATION

- **Multi-Factor Authentication (MFA):** Required for all users
- **Single Sign-On (SSO):** Integration with corporate identity systems
- **Role-Based Access Control (RBAC):** Granular permissions based on audit roles
- **Attribute-Based Access Control (ABAC):** Context-aware access decisions
- **API Security:** OAuth 2.0 and JWT tokens for API access

## DATA PROTECTION

- **Encryption at Rest:** AES-256 encryption for all stored data
- **Encryption in Transit:** TLS 1.3 for all network communications
- **Key Management:** Hardware Security Modules (HSM) for key storage
- **Data Masking:** Sensitive data masking in non-production environments
- **Secure Deletion:** Cryptographic erasure for data removal

## AUDIT & COMPLIANCE

- **Comprehensive Audit Logs:** All user actions and system events logged
- **Immutable Audit Trail:** Tamper-proof logging using blockchain techniques
- **Data Lineage:** Track data flow and transformations
- **Privacy Controls:** GDPR and privacy regulation compliance
- **Retention Policies:** Automated data retention and deletion

## NETWORK SECURITY

- **Zero Trust Architecture:** Never trust, always verify principle
- **Network Segmentation:** Isolated network zones for different functions
- **Intrusion Detection:** Advanced threat detection systems
- **DDoS Protection:** Protection against distributed denial of service attacks
- **Vulnerability Management:** Regular security assessments and patching

## AI SECURITY

- **Model Security:** Protection against adversarial attacks
- **Data Poisoning Prevention:** Safeguards against malicious training data
- **Prompt Injection Protection:** Security measures against prompt attacks
- **Model Interpretability:** Explainable AI for audit trail requirements
- **Bias Detection:** Regular testing for algorithmic bias

---

# 7. Performance and Scalability

## CHATBOT EVALUATION ARCHITECTURE

**Architecture flow (reconstructed from the visible diagram):**

```text
MongoDB
   │
   ▼
Fetch Chat History ───────────────┐
   │                              │
   ▼                              ▼
Amazon Bedrock              DeepEval
(Claude Sonnet 3.5)              ▲
   │                              │
   ▼                              │
Generate Ground Truth ────────────┘
                                  │
                                  ▼
                      Compare Results And
                        Upload to MLFlow
                                  │
                                  ▼
                                MLflow
```

> Diagram note: the source shows chat history fetched from MongoDB, ground truth generation via Amazon Bedrock/Claude Sonnet 3.5, evaluation with DeepEval, then results uploaded to MLflow.

## GROUND TRUTH GENERATION

A full record per question including: question and session identifiers, all three Cypher query variants (generated, refined, executed), and the raw graph results, are fed into Claude Sonnet 3.5, which is regarded as a superior model. The Claude-generated ground truth answer, and the original production answer, will be passed as the primary input to downstream evaluation metrics.

DeepEval Framework compares the production system's answers against the ground truth answers according to the following metrics:

| Metric | Description | Focus Area |
|---|---|---|
| Answer Relevancy | Evaluates how directly the generated answer addresses the user query without unnecessary digressions. | Generation quality |
| Faithfulness | Measures if the generated answer is factually consistent with and grounded in the provided context, detecting hallucinations. | Hallucination check |
| Cypher Similarity (Neo4J Only) | Assesses the deviation between generated cypher query vs refined cypher query. | Cypher similarity |
| Contextual Relevancy (Postgres Only) | Assesses whether the retrieved context chunks are relevant to the user query. | Retrieval relevance |
| Contextual Recall (Postgres Only) | Evaluates if the retrieved context contains all key information needed to answer the query. | Retrieval completeness |
| Contextual Precision (Postgres Only) | Measures if the retrieved context is precise and focused. | Retrieval ranking |
| GEval (G-Eval) Answer Correctness | LLM-as-judge framework for custom criteria like factual correctness vs. expected output, task success, safety, tone. | LLM Judge |

Contextual related metrics are only used in Postgres SQL query due to the embedding store allowing semantic search capabilities.

Experiments are tracked in MLFlow.

## PERFORMANCE TARGETS

- **Search Response Time:** < 3 seconds for 95% of queries
- **RAG Processing:** < 5 seconds for complex contextual queries
- **Graph RAG:** < 10 seconds for multi-hop relationship queries
- **Document Indexing:** < 30 seconds per document
- **Concurrent Users:** Support for 100+ simultaneous users
- **Throughput:** 1000+ queries per minute at peak load

## SCALABILITY ARCHITECTURE

- **Horizontal Scaling:** Auto-scaling microservices based on demand
- **Load Balancing:** Intelligent distribution of requests across instances
- **Caching Strategy:** Multi-level caching for improved performance
- **Database Sharding:** Distributed data storage for large document collections
- **CDN Integration:** Content delivery network for static assets

## OPTIMIZATION STRATEGIES

- **Vector Index Optimization:** Efficient similarity search algorithms
- **Query Optimization:** Smart query planning and execution
- **Batch Processing:** Efficient processing of bulk operations
- **Resource Management:** Dynamic resource allocation based on workload
- **Performance Monitoring:** Real-time performance metrics and alerting

## INFRASTRUCTURE SCALING

- **Kubernetes Auto-scaling:** Dynamic pod scaling based on metrics
- **Database Read Replicas:** Scale read operations across replicas
- **Message Queue Partitioning:** Distributed message processing
- **Storage Scaling:** Elastic storage scaling for document growth
- **Multi-Region Deployment:** Geographic distribution for global access

---

# 8. Conclusion

Squid AI represents a cutting-edge intelligent search platform specifically designed for IGE auditors. The architecture leverages advanced AI technologies including RAG and Graph RAG to provide unprecedented search capabilities across audit documents and regulatory frameworks.

## KEY ARCHITECTURAL BENEFITS

- Scalable microservices architecture for high availability and performance
- Advanced AI capabilities with RAG and Graph RAG for intelligent search
- Comprehensive security framework ensuring data protection and compliance
- Flexible deployment options supporting on-premises and cloud environments
- Extensible design allowing for future AI capability enhancements

The system is designed to transform how auditors discover, analyze, and utilize information, significantly improving audit efficiency and effectiveness while maintaining the highest standards of security and compliance.

This architecture document provides the foundation for implementation, ensuring all stakeholders understand the technical approach, capabilities, and requirements for the Squid AI platform.

---

## Notes sur la transcription

- **Sources :** 15 photographies d'un écran, avec une capture doublée des tableaux techniques. L'ordre des images reçues était inverse de celui du document.
- **Périmètre :** uniquement les pages et fragments visibles. Les parties du document source non photographiées ne sont pas reconstituées.
- **Schémas :** le contenu textuel lisible est retranscrit ; les schémas détaillés en faible résolution ne sont pas reproduits intégralement.
- **Écarts présents dans la source :** certaines technologies et objectifs varient d'une section à l'autre (par exemple bases vectorielles génériques versus PostgreSQL/pgvector, et différents objectifs de temps de réponse). Ces écarts ont été conservés tels quels, sans les corriger ni les fusionner.
