# HadoopOps MCP Gateway

AI-native Enterprise Hadoop MCP Server built using FastAPI.

HadoopOps MCP Gateway provides unified APIs for interacting with Hadoop ecosystem components including:

- HDFS
- YARN
- Hive
- Spark
- Livy
- Kerberos-secured clusters

This project is designed for:
- AI Agents
- MCP integrations
- DevOps automation
- SRE observability
- Enterprise DataOps platforms

---

# Features

## Hadoop APIs

### HDFS
- List files/directories
- Read files
- Upload files
- Delete files
- File metadata
- Disk usage

### YARN
- Cluster health
- Running applications
- Failed jobs
- Node status
- Resource usage

### Hive
- Execute Hive SQL queries
- List databases
- Table metadata
- Query diagnostics

### Spark/Livy
- Submit Spark jobs
- Monitor jobs
- Fetch Spark logs

---

# AI-Native Capabilities

- AI troubleshooting
- Root cause analysis
- Cluster diagnostics
- Natural language query integration
- MCP-compatible APIs

---

# Architecture

```text
                AI Agents / MCP Clients
                           ↓
               HadoopOps MCP Gateway
                           ↓
    ┌────────────┬────────────┬────────────┐
    ↓            ↓            ↓            ↓
   HDFS         Hive         YARN        Spark
```

---

# Tech Stack

| Component | Technology |
|---|---|
| API Framework | FastAPI |
| Storage | HDFS |
| Resource Manager | YARN |
| SQL Engine | Hive |
| Processing | Spark |
| Authentication | JWT / Kerberos |
| Gateway | Apache Knox |
| Observability | Prometheus + OpenSearch |
| Deployment | Docker / Kubernetes |

---

# Repository Structure

```text
hadoopops-mcp/
│
├── app/
│   ├── main.py
│   ├── routers/
│   ├── services/
│   ├── auth/
│   ├── ai/
│   └── observability/
│
├── docker/
├── kubernetes/
├── terraform/
├── tests/
├── docs/
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/naveeneee48/hadoopops-mcp.git

cd hadoopops-mcp
```

---

# Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Run Server

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

---

# Swagger UI

FastAPI automatically provides Swagger documentation.

Open:

```text
http://localhost:8000/docs
```

---

# Authentication

## Generate Token

```bash
curl http://localhost:8000/generate-token
```

---

# Example Usage

## List HDFS Files

```bash
curl \
-H "Authorization: Bearer <TOKEN>" \
"http://localhost:8000/tools/hdfs/list?path=/"
```

---

# Example APIs

## HDFS

| Endpoint | Description |
|---|---|
| `/tools/hdfs/list` | List directories |
| `/tools/hdfs/read` | Read file |
| `/tools/hdfs/write` | Upload/write |
| `/tools/hdfs/delete` | Delete file |
| `/tools/hdfs/status` | File metadata |

---

## YARN

| Endpoint | Description |
|---|---|
| `/tools/yarn/apps` | Running apps |
| `/tools/yarn/cluster` | Cluster info |
| `/tools/yarn/nodes` | Node details |

---

## Hive

| Endpoint | Description |
|---|---|
| `/tools/hive/query` | Execute SQL |
| `/tools/hive/databases` | List databases |

---

## Spark

| Endpoint | Description |
|---|---|
| `/tools/spark/submit` | Submit Spark job |
| `/tools/spark/batches` | List Spark jobs |

---

# Docker Deployment

## Build Docker Image

```bash
docker build -t hadoopops-mcp .
```

---

## Run Container

```bash
docker run -p 8000:8000 hadoopops-mcp
```

---

# Kubernetes Deployment

Example Kubernetes manifests are available under:

```text
kubernetes/
```

Deploy:

```bash
kubectl apply -f kubernetes/
```

---

# Security

Enterprise security recommendations:

- Kerberos authentication
- Apache Knox gateway
- Apache Ranger authorization
- JWT authentication
- RBAC
- Audit logging

---

# Observability

Supported integrations:

- Prometheus
- Grafana
- OpenSearch
- Loki
- OpenTelemetry

---

# MCP Integration

This server is designed for:
- OpenAI Agents
- Claude MCP
- Cursor AI
- LangChain
- Internal AI platforms

---

# Future Roadmap

- Natural language Hive queries
- AI-driven diagnostics
- Auto-remediation
- Kafka integrations
- Multi-cluster support
- AI query optimization
- OpenTelemetry tracing

---

# Use Cases

- AI DataOps
- Hadoop observability
- Enterprise AI analytics
- SRE automation
- Big data troubleshooting
- AI incident response

---

# License

MIT License

---

# Contributing

Contributions are welcome.

Please create issues and pull requests for:
- new APIs
- security improvements
- AI integrations
- observability features

---

# Maintainer

Naveenkumar

DevOps | SRE | AI Infrastructure

---

# Project Vision

```text
Build an AI-native control plane for Hadoop ecosystems.
```
