# Flexible GraphRAG

**Flexible GraphRAG** is an open-source platform designed for advanced document processing, knowledge graph construction, and hybrid search capabilities. It supports multiple LLM providers, graph databases, vector stores, and data sources, providing a highly configurable architecture for RAG (Retrieval-Augmented Generation) and GraphRAG.

## Features

- **Hybrid Search**: Combines vector similarity, full-text search, and graph traversal for superior retrieval.
- **Automated Knowledge Graph**: Extracts entities and relationships from documents to build knowledge graphs automatically.
- **Multi-Source Ingestion**: Supports 13 data sources including S3, Google Drive, Azure Blob, SharePoint, OneDrive, Box, Alfresco, CMIS, Web Pages, Wikipedia, and YouTube.
- **Advanced Document Parsing**: Integration with Docling (local) and LlamaParse (cloud) for high-quality document conversion.
- **Observability**: Built-in OpenTelemetry instrumentation for tracing, metrics, and monitoring.
- **Multi-Framework UI**: Includes frontend implementations in Angular, React, and Vue.
- **MCP Server**: Model Context Protocol server for integration with Claude Desktop and other MCP clients.
- **Docker-First**: Ready-to-use Docker infrastructure for quick deployment of databases and applications.

## Quick Start

### 🐳 Docker Deployment

The fastest way to get started is using Docker Compose.

1. **Configure Environment**:
   ```bash
   cd flexible-graphrag
   copy env-sample.txt .env  # Update with your API keys
   cd ../docker
   copy docker-env-sample.txt docker.env
   ```

2. **Launch Stack**:
   ```bash
   docker-compose -f docker-compose.yaml -p flexible-graphrag up -d
   ```

### 🔧 Standalone Setup

If you prefer running services locally:

#### Backend
```bash
cd flexible-graphrag
uv venv --python 3.12
source .venv/bin/activate
uv pip install -e .
python start.py
```

#### Frontend (React Example)
```bash
cd flexible-graphrag-ui/frontend-react
npm install
npm run dev
```

## Supported Databases

| Type | Supported Options |
| --- | --- |
| **Vector** | Qdrant, Milvus, Weaviate, Pinecone, Chroma, LanceDB, Neo4j, PostgreSQL (pgvector), Elasticsearch, OpenSearch |
| **Graph** | Neo4j, FalkorDB, ArcadeDB, MemGraph, NebulaGraph, Amazon Neptune, Kuzu |
| **Search** | Elasticsearch, OpenSearch, BM25 (local) |

## LLM Providers

- OpenAI (GPT-4o, GPT-4o-mini)
- Ollama (Local models)
- Anthropic Claude
- Google Gemini & Vertex AI
- Amazon Bedrock
- Groq & Fireworks AI

---

---

---

---

## Author & Contact

- **GitHub:** [@rouviour-german](https://github.com/rouviour-german)
- **Email:** [rouviourgermanmeetings@gmail.com](mailto:rouviourgermanmeetings@gmail.com)
- **Profile:** https://github.com/rouviour-german

