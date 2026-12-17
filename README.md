<img src="assets/banner.jpg" alt="M. Sadegh Salami: Full-Stack AI Developer" width="100%">

**Full-Stack AI Developer.** I build:
- web platforms, backend and frontend
- AI agents and bots
- question answering over documents (RAG)
- LLM integrations with CRMs and messengers, through APIs, webhooks and n8n

I work remotely, project by project, with a fixed timeline and price, delivered in stages.

## Featured projects

Both projects have a live demo that runs in the browser, with nothing to install. Both also come with automated tests, Docker images and CI.

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/M-SadeghSalami/ai-sales-agent"><img src="https://raw.githubusercontent.com/M-SadeghSalami/ai-sales-agent/main/docs/screenshots/playground.png" alt="AI sales agent: a conversation and the tools the agent called"></a>

### [AI sales & support agent with a CRM dashboard](https://github.com/M-SadeghSalami/ai-sales-agent)

An agent that answers an online shop's customers on the website, Telegram and Bale, and uses tools to:
- search the product catalog
- track an order after verifying the customer's phone number
- capture sales leads
- hand the conversation to a human teammate when needed

It also includes:
- a React dashboard: conversations with every tool call, teammate replies, and a leads kanban
- a choice of model: Claude, any OpenAI-compatible model such as Ollama, or no model at all
- HMAC-signed events for n8n, plus a ready-made workflow that CI tests inside a real n8n instance

**[Live demo](https://m-sadeghsalami.github.io/ai-sales-agent/)** · [Code](https://github.com/M-SadeghSalami/ai-sales-agent)

`TypeScript` `React` `Fastify` `SQLite` `Claude API` `n8n` `Docker`

</td>
<td width="50%" valign="top">

<a href="https://github.com/M-SadeghSalami/persian-rag-assistant"><img src="https://raw.githubusercontent.com/M-SadeghSalami/persian-rag-assistant/main/docs/screenshot.png" alt="Document assistant showing the passages that match a question, with their sources"></a>

### [Document Q&A assistant (RAG) with Persian support](https://github.com/M-SadeghSalami/persian-rag-assistant)

Upload an organization's documents, then ask questions: every answer is built from those documents and cites its sources. It works on the web, on Telegram and Bale, and through an API.

- Persian-aware text normalization and BM25 search with SQLite FTS5, plus optional hybrid search
- Retrieval quality measured on two labelled sets of 27 questions: English hit@3 1.00, MRR 0.93; Persian hit@3 0.91, MRR 0.86
- Docker image published on GHCR; CodeQL and Dependabot enabled

**[Live demo](https://m-sadeghsalami.github.io/persian-rag-assistant/)** · [Code](https://github.com/M-SadeghSalami/persian-rag-assistant)

`Python` `FastAPI` `SQLite FTS5` `Claude API` `Ollama` `Docker`

</td>
</tr>
</table>

## What I do, and where to see it

| Service | Example on this page |
|---|---|
| **Web platforms:** backend and frontend | **[Sales agent](https://github.com/M-SadeghSalami/ai-sales-agent):** a Fastify API and a React CRM dashboard |
| **AI agents and bots** | **[Sales agent](https://github.com/M-SadeghSalami/ai-sales-agent):** an agent with tools, handoff to a human, Telegram and Bale bots |
| **Question answering over documents (RAG)** | **[Document assistant](https://github.com/M-SadeghSalami/persian-rag-assistant):** answers that cite their sources, and retrieval quality measured with numbers |
| **CRM and messenger integrations, n8n automation** | **Both projects:** APIs and webhooks, plus ready-made n8n workflows that run and are tested in CI |
| **Deployment with Git, Docker and Linux** | **Both projects:** Docker and Compose, containers that run without root, CI on GitHub Actions, and images published on GHCR |

## Tools

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?logo=react&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI--compatible_APIs-412991?logo=openai&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?logo=telegram&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

## How I work

- **Tools and testing:** I write code with AI tools and test every part before delivery.
- **Delivery:** in stages, with a fixed time and cost for each stage.
- **Every project ships with:**
  - automated tests
  - a Docker setup
  - documentation
  - an honest list of what is not done yet or has limits
