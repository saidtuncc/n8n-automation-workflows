# 🤖 n8n Automation Workflows Collection

> **2,000+ n8n workflow templates** covering AI agents, web scraping, chatbots, CRM integrations, email automation, social media, HR tools, and much more.

[![n8n](https://img.shields.io/badge/n8n-Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Workflows](https://img.shields.io/badge/Workflows-2000+-4CAF50?style=for-the-badge)](.)
[![AI](https://img.shields.io/badge/AI%20Powered-✓-blueviolet?style=for-the-badge)](.)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

---

## 📖 About

This repository is a curated, comprehensive collection of **n8n automation workflow templates** designed to accelerate development and provide ready-to-use solutions across a wide range of use cases. Whether you need an AI-powered chatbot, a web scraping pipeline, or a complex CRM integration, there's likely a workflow here for you.

Each workflow is provided as an **importable JSON file** that can be directly loaded into any n8n instance.

---

## 🗂️ Categories & Highlights

### 🧠 AI Agents & LLM Integrations
- **AI Agent Chatbots** — Telegram, WhatsApp, Slack, Discord bots powered by OpenAI, Gemini, DeepSeek, Ollama
- **RAG (Retrieval Augmented Generation)** — Chat with PDFs, databases, Google Drive, Notion, Confluence
- **Vision-Based Scraping** — Extract structured data from screenshots using Gemini + ScrapingBee
- **AI-Powered Email** — Auto-respond, classify, summarize, and route emails with AI
- **Deep Research Agents** — Autonomous research workflows using OpenAI o3 + Apify

### 🌐 Web Scraping & Data Extraction
- **AI-Powered Scrapers** — Jina AI, ScrapingBee, Apify integrations
- **PDF & Document Parsing** — LlamaParse, Vertex AI, Claude, Gemini extractors
- **Invoice & CV Extraction** — Structured data extraction from resumes, invoices, bank statements

### 📊 CRM & Business Automation
- **HubSpot, Pipedrive, Salesforce** — Lead management, enrichment, qualification
- **Monday.com, ClickUp, Asana** — Project management automation
- **ERPNext, WooCommerce, Shopify** — E-commerce and ERP integrations

### 📧 Email & Communication
- **Gmail, Outlook, IMAP** — Email processing, auto-labeling, summarization
- **WhatsApp & Telegram** — Full chatbot implementations with memory
- **Slack & Discord** — AI-powered bots and notification systems

### 📱 Social Media & Content
- **LinkedIn, Twitter/X, Instagram** — Content creation, scheduling, analytics
- **YouTube** — Video summarization, trend analysis, auto-posting
- **WordPress & Ghost** — AI-powered blog creation and SEO optimization

### 🔒 Security & DevOps
- **SIEM Alert Enrichment** — MITRE ATT&CK + Qdrant integration
- **GitHub/GitLab CI/CD** — Automated code reviews, deployment notifications
- **Suspicious Email Analysis** — ChatGPT-powered threat detection

### 📈 Analytics & Reporting
- **Google Analytics** — AI-powered data analysis and reporting
- **Stock & Financial Analysis** — Earnings report analysis with RAG
- **Spotify & Social Analytics** — Playlist classification, engagement tracking

---

## 🚀 Getting Started

### Prerequisites
- [n8n](https://n8n.io) instance (self-hosted or cloud)
- API keys for the services used in each workflow (OpenAI, Google, etc.)

### Import a Workflow

1. **Copy** the desired workflow JSON file
2. Open your **n8n Editor**
3. Go to **Settings → Import from File** (or paste JSON)
4. **Configure credentials** — replace placeholder API keys with your own
5. **Activate** and run!

### Repository Structure

```
├── workflows/              # 2,000+ raw workflow JSON files
├── Dosyalar/               # Shopify prototype workflows
├── Otomasyon - Project/    # Curated project workflows
├── *.txt                   # 200+ detailed workflow descriptions (JSON + documentation)
└── README.md
```

---

## 📋 Featured Workflows

| Workflow | Description | Integrations |
|----------|-------------|--------------|
| 🔍 Vision-Based AI Scraper | Extract product data from screenshots | Gemini, ScrapingBee, Google Sheets |
| 🤖 AI Deep Research Agent | Autonomous multi-step research | OpenAI o3, Apify, n8n |
| 💬 WhatsApp RAG Chatbot | Customer support with knowledge base | OpenAI, WhatsApp Business |
| 📧 AI Email Auto-Responder | Draft AI replies to incoming emails | Gmail, OpenAI |
| 📊 Stock Analysis with RAG | Analyze earnings reports with AI | Qdrant, OpenAI |
| 🎨 FLUX Image Generator | AI image generation pipeline | FLUX, Google Drive |
| 🔐 SIEM Alert Enrichment | Security alert processing | MITRE ATT&CK, Qdrant, Zendesk |
| 📱 Telegram AI Bot | Multi-modal chatbot with memory | Telegram, OpenAI, Supabase |

---

## 🛠️ Tech Stack & Integrations

<table>
<tr>
<td><strong>AI / LLM</strong></td>
<td>OpenAI (GPT-4, DALL-E, Whisper), Google Gemini, DeepSeek, Ollama, Claude, Mistral</td>
</tr>
<tr>
<td><strong>Vector DBs</strong></td>
<td>Qdrant, Pinecone, Supabase Vector, Elasticsearch</td>
</tr>
<tr>
<td><strong>Messaging</strong></td>
<td>Telegram, WhatsApp, Slack, Discord, Mattermost, LINE</td>
</tr>
<tr>
<td><strong>CRM</strong></td>
<td>HubSpot, Pipedrive, Salesforce, Zoho CRM, Monday.com</td>
</tr>
<tr>
<td><strong>Cloud</strong></td>
<td>Google Drive, AWS S3, Supabase, Firebase, Dropbox</td>
</tr>
<tr>
<td><strong>Dev Tools</strong></td>
<td>GitHub, GitLab, Jira, Linear, ClickUp, Notion</td>
</tr>
<tr>
<td><strong>E-Commerce</strong></td>
<td>Shopify, WooCommerce, Stripe, PayPal</td>
</tr>
<tr>
<td><strong>Data</strong></td>
<td>PostgreSQL, MySQL, MongoDB, Redis, Snowflake, BigQuery</td>
</tr>
</table>

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your branch (`git checkout -b feature/new-workflow`)
3. Commit your changes (`git commit -m 'Add new workflow'`)
4. Push to the branch (`git push origin feature/new-workflow`)
5. Open a Pull Request

---

## ⭐ Show Your Support

If you find this collection useful, please give it a ⭐ on GitHub!

---

<p align="center">
  <i>Built with ❤️ for the n8n automation community</i>
</p>
