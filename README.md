# Automated Low-Stock & SLA Breach Alert System
**Author:** Akhilesh Kushwah | B.Tech Industrial & Production Engineering, SGSITS Indore

## 📌 Overview
An automated **Operations & Supply Chain Alert Engine** that monitors warehouse SKU stock levels against Reorder Points (ROP) and tracks order fulfillment against SLA targets—triggering structured **JSON Webhook payloads** (compatible with **n8n**, Slack, and Zendesk) whenever a breach occurs.

## 🚀 Features
* **Live SLA & Stock Monitor:** Tracks active orders and warehouse SKUs in real time.
* **Automated Rule Engine:** Flags `LOW_STOCK_ROP` (Stock <= Reorder Point) and `SLA_BREACH` (Elapsed Hours > SLA Limit).
* **Webhook Payload Inspector:** Displays the exact JSON payload dispatched to n8n/Slack/Email on every alert.
* **Importable n8n Workflow:** Includes `n8n_workflow.json` ready to import directly into any n8n instance.
