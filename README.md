# AiWorkflows
Intelligent-Automation-Workflows


# MarketLogic Analytics – AI-Powered Omnichannel Customer Insight & Competitive Intelligence Platform

An end-to-end, multi-agent AI analytics platform built with **n8n** that automates the collection, normalization, analysis, and visualization of omnichannel beauty retail data.


### 🌐 MarketLogic Analytics – Omnichannel Insight Dashboard
* **GitHub Repository:** [DHARANIR1006/marketlogic-stream](https://github.com/DHARANIR1006/marketlogic-stream)
* **Live Interactive Demo:** [MarketLogic Stream App](https://preview--marketlogic-stream.lovable.app/)
* **Tech Stack:** React, Vite, Tailwind CSS, n8n Agentic Workflows
* ![n8n Workflow Architecture](./marketlogicflow%20Jul%2027,%202026,%2001_21_09%20AM.png)
---

## 📌 Project Overview
Modern retail enterprises collect massive volumes of fragmented data across e-commerce platforms, customer feedback channels, advertising tools, and inventory systems. Manual aggregation leads to delayed decision-making and missed pricing opportunities. 

**MarketLogic Analytics** solves this challenge by unifying 6 distinct data sources into automated n8n pipelines, orchestrating specialized LLM agents to extract business insights, and publishing real-time executive summaries to an interactive dashboard.

---

## 🚀 Key Features & Architecture

### 1. Multi-Source Ingestion & Data Normalization
* **Data Sources Integrated:** Competitor Pricing (Nykaa, Purplle), Customer Reviews, Google Analytics 4 (GA4), Instagram Reels Engagement, Meta Ads Performance, and Internal Inventory Datasets.
* **Ingestion Pipelines:** Orchestrated via n8n Schedule Triggers and Webhooks. Custom Javascript Code nodes handle data cleaning and structural normalization into 3 logical merge groups:
  * **Merge 1:** Pricing & Customer Reviews
  * **Merge 2:** Google Analytics 4 & Instagram Reels
  * **Merge 3:** Inventory & Meta Ads Performance

### 2. Multi-Agent AI Orchestration
* **Master AI Coordinator:** Evaluates merged datasets and dynamically assigns analytical workloads to specialized downstream agents.
* **Specialized AI Agents:**
  * **Agent A (Pricing & Sentiment):** Identifies pricing opportunities and summarizes customer reviews.
  * **Agent B (Customer Behavior):** Analyzes GA4 traffic alongside Instagram engagement metrics.
  * **Agent C (Inventory & Ad Strategy):** Correlates inventory stockouts with Meta Ads campaign effectiveness.
* **Evaluation AI:** Consolidates multi-agent outputs into executive-level risk, opportunity, and recommendation summaries.

### 3. Analytics & Dashboard Delivery
* **Database & Webhooks:** Processed findings are stored securely in **Supabase** via REST APIs and Webhooks.
* **Visualizations:** Integrated with **Julius AI** for interactive charts and trend analysis.
* **Executive Interface:** Real-time KPI monitoring, pricing gap alerts, and workflow health metrics displayed on a **Lovable** front-end dashboard.

---

## 🛠️ Tech Stack
* **Workflow Orchestration:** n8n (APIs, Webhooks, Code Nodes)
* **AI & LLMs:** OpenAI (ChatGPT), Anthropic (Claude), Google (Gemini), Groq
* **Database & Backend:** Supabase (PostgreSQL), REST APIs
* **Analytics & Frontend:** Julius AI, Lovable Dashboard
* **Data Ingestion Targets:** GA4, Instagram Graph API, Meta Ads Manager, E-Commerce Scrapers

---

## 📋 Business Value
* **Reduces Manual Effort:** Eliminates hours spent aggregating cross-channel reports.
* **Competitive Benchmarking:** Automated price-gap detection enables dynamic pricing strategies.
* **Stock & Campaign Optimization:** Prevents ad-spend burn on low-stock items through cross-functional data correlation.
