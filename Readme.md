# Akshay Mundra

**Backend Engineer | Go, Node.js, AWS | Distributed Systems and Applied AI**

I build backend systems where correctness under concurrency, efficient data access, and reliable processing matter. I have 2+ years of experience across Go and Node.js services, event-driven workflows, and production AI integrations.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/akshaymundra)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/akshaymundra)
[![Email](https://img.shields.io/badge/Email-akshay.mundra08@gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:akshay.mundra08@gmail.com)

## Engineering highlights

- **Reliable event processing:** Built an SNS to SQS fan-out pipeline with Go worker pools. Used at-least-once delivery with idempotent, atomic DynamoDB updates so retries do not apply reward changes twice.
- **Measured API performance:** Reduced a production endpoint's p95 latency from 1.5 seconds to 200 ms by replacing a filtered DynamoDB query with a Global Secondary Index. The 86% improvement was measured in Datadog.
- **Efficient background work:** Improved a CSV import pipeline by batching rows, caching shared database lookups, and processing work through BullMQ workers.
- **Concurrency correctness:** Fixed a lost-update race between an API and a validation cron by using a Redis lock to serialize writes to the same record.
- **Production safety:** Moved user data to private S3 buckets with scoped, temporary pre-signed URLs, and fixed multi-tenant data isolation issues in backend services.

## Technical toolkit

| Area | Tools and technologies |
| :--- | :--- |
| Languages | Go, TypeScript, JavaScript, Bash, Python (basics) |
| Backend | Node.js, NestJS, Express.js, REST APIs, gRPC and Protocol Buffers (basics) |
| Data | DynamoDB, PostgreSQL, Redis, pgvector, MongoDB (basics) |
| Cloud and operations | AWS Lambda, S3, SQS, SNS, CloudWatch, EC2, RDS, Docker, Linux, CI/CD |
| System design | Event fan-out, idempotency, conditional writes, distributed locks, data modeling, query optimization, multi-tenant isolation |
| Applied AI | RAG, BM25, vector embeddings, Reciprocal Rank Fusion, streaming APIs, LLM integrations |

## Selected work

### [Online Examination Portal](https://github.com/akshaymundra/online-exam-portal)

A backend-only personal project for managing exams, questions, users, participation, and results. Built with Node.js, Express, PostgreSQL, and Sequelize. Wrote Jest unit tests with 95% code coverage.

### [PageLens](https://github.com/akshaymundra/PageLens)

An in-progress Chrome extension for asking questions about the page you are reading. It combines local semantic retrieval with BM25 search, merges results with Reciprocal Rank Fusion, and streams responses from hosted or local language models. Built with TypeScript, Chrome Extension Manifest V3, service workers, and Shadow DOM.

### Enterprise policy assistant

Built a retrieval pipeline for company policy and HR documentation. It chunks uploaded documents, stores embeddings in PostgreSQL with pgvector, and retrieves relevant context for LLM responses. Also worked on multi-tenant data isolation and production security fixes.

## How I approach backend work

I start from the access pattern and correctness requirements, then choose the data model and processing flow around them. For asynchronous systems, I account for retries, duplicate delivery, and partial failures. For performance work, I look for the source of wasted reads or repeated work and verify improvements with production measurements where available.

## Connect

- Email: [akshay.mundra08@gmail.com](mailto:akshay.mundra08@gmail.com)
- LinkedIn: [linkedin.com/in/akshaymundra](https://linkedin.com/in/akshaymundra)
- GitHub: [github.com/akshaymundra](https://github.com/akshaymundra)
