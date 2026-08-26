<div align="center">
  <h1>🌟 AuraReview-AI</h1>
  <p><strong>Cloud-Native Autonomous AI Pull Request Reviewer</strong></p>

  [![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](#)
  [![Bun](https://img.shields.io/badge/Bun-000000?style=for-the-badge&logo=bun&logoColor=white)](#)
  [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](#)
  [![Azure](https://img.shields.io/badge/Azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)](#)
</div>

## 📖 Overview
AuraReview-AI is a state-of-the-art GitHub App that reviews pull requests autonomously. Powered by multi-model LLM routing, it acts as a tireless senior engineer that provides structural, security, and architectural feedback in seconds.

Deployed on **Azure Container Apps** and backed by **PostgreSQL/pgvector**, AuraReview-AI leverages a highly sophisticated hybrid retrieval engine to understand the deep semantic context of your entire codebase before commenting on a PR.

## 🏗️ Architecture & Data Flow

```mermaid
graph TD
    A[GitHub Pull Request] -->|Webhook Event| B(Azure API Gateway)
    B --> C{Async Job Queue}
    C --> D[Multi-Model LLM Router]
    D --> E[Vercel AI SDK]
    E --> F[Hybrid Retrieval Engine]
    F -->|BM25 + Vector Search| G[(pgvector + PostgreSQL)]
    F -->|Neural Reranking| H(VoyageAI)
    E -->|Tiered Guardrails| I[Slack Webhooks / GitHub Comments]
```

## ✨ Core Features
- **Hybrid Retrieval Pipeline:** Six-corpus retrieval mechanism fusing **BM25**, raw vector search, and **Reciprocal Rank Fusion (RRF)**, topped off with a neural reranking layer to ensure hyper-relevant context.
- **Semantic Code Graph:** Dynamically computes a blast-radius score for every code change to evaluate structural impact.
- **Tiered AI Guardrails:** Demotes or drops unverifiable LLM claims before they reach the developer, preventing AI hallucinations and ensuring high-signal reviews.
- **Multi-Model Routing:** Uses Vercel AI SDK to dynamically route complex structural queries to heavier models (like GPT-4/Claude 3) while handling linting or basic checks with faster models.

## 🚀 Getting Started

### Prerequisites
- [Bun](https://bun.sh/) installed locally.
- A PostgreSQL instance with the `pgvector` extension installed.
- A GitHub App configured with appropriate webhook secrets.

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/the-forgotten-polymath/AuraReview-AI.git
   ```
2. Install dependencies:
   ```bash
   bun install
   ```
3. Configure environment variables in `.env`:
   ```bash
   DATABASE_URL="postgres://user:pass@localhost/db"
   GITHUB_WEBHOOK_SECRET="your_secret"
   VOYAGE_API_KEY="your_voyage_key"
   ```
4. Run the development server:
   ```bash
   bun run dev
   ```

## 🛠️ Tech Stack
- **Runtime:** Bun, TypeScript
- **Server:** Hono
- **Database:** PostgreSQL, pgvector
- **AI Infrastructure:** Vercel AI SDK, VoyageAI
- **Deployment:** Azure Container Apps

## 📄 License
This project is licensed under the MIT License.
