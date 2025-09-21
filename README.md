# Automation with n8n

This project showcases ready-to-use workflows built with **n8n** to automate tasks, integrate external services, and enable AI-powered use cases.  
The original work is visible in the [Futurice Automation-with-N8N repository](https://github.com/futurice/Automation-with-N8N).

---

## Key Workflows Included

- **Asana_Automation** → Automates project and task handling in Asana with a chatbot interface.  
- **Slack_AI_Agent_Chatbot** → Slack-based AI chatbot that answers queries from a knowledge base.  
- **RAG_with_Qdrant_VectorStore** → Retrieval-Augmented Generation pipeline using Qdrant for vector storage and AI-assisted document search.

---

## Repository Structure in Brief

- Each workflow folder contains:
  - `workflow.json` → n8n workflow export  
  - Supporting files (e.g. small front-end UIs where relevant)  
  - A dedicated `README.md` with workflow-specific documentation  

- A shared `docker-compose.yml` orchestrates **n8n**, **Postgres**, and **pgvector** to enable vector storage.  

---

## My Role & Contributions

- Designed, implemented, and refined all workflows listed above.  
- Integrated AI-based components (embeddings, knowledge base retrieval) and connected external APIs (Slack, Asana, Qdrant, OpenAI).  
- Set up infrastructure for reproducibility using containerization, workflow exports, and a modular folder structure.  
- Authored documentation for each workflow to ensure clarity and facilitate reuse or adaptation.  
