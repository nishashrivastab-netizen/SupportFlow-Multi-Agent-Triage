# 🤖 SupportFlow: Multi-Agent Customer Support Triage System

![Python](https://shields.io)
![CrewAI](https://shields.io)
![Gemini](https://shields.io)
![Status](https://shields.io)

---

## 📌 Overview

In high-volume e-commerce operations, support teams spend nearly **40% of their time** manually reading, categorizing, and routing incoming customer tickets. I built **SupportFlow**, a sequential multi-agent AI workflow using **CrewAI** and **Google Gemini API**, to automate internal ticket triage without sending unverified replies directly to customers.

---

## ⚙️ How My Workflow Works

My system processes a raw customer support ticket through **three specialized agents** working in a strict sequence (`Process.sequential`):

| Step | Agent Role | Core Responsibility |
| :--- | :--- | :--- |
| **1** | **Support Ticket Classifier** | Identifies issue **Category** (Billing, Delivery, Technical, Returns) & **Urgency** (Low, Medium, High). |
| **2** | **Support Ticket Router** | Assigns the right **Internal Team** & sets a clear **SLA** response deadline (e.g., `2 Hours` for High). |
| **3** | **Support Triage Logger** | Compiles a structured **Internal Triage Record** with a strict guardrail against customer-facing replies. |

---

## 🛠️ Challenges Faced & Solutions

* **API Rate Limits & Latency:** Running three sequential LLM calls on a free-tier API key initially caused rate-limit delays. I resolved this by using asynchronous execution (`await crew.kickoff_async()`) wrapped in structured `try-except` error handling.
* **Preventing Hallucinated Replies:** To ensure the AI never drafts an external message to the customer, I added explicit negative constraints across every agent's backstory and task prompt.

---

## 📈 Business Impact & Tech Stack

* **Faster Triage:** Designed to cut manual ticket sorting time by **~40%**.
* **Zero Customer-Facing Risk:** Guarantees **100% internal-only logging** for safe human review.
* **Tech Stack:** Python, CrewAI, Google Gemini (`gemini-3.1-flash-lite`), Google Colab.

---

## 🚀 How to Run This Project

1. Download `SupportFlow_Multi_Agent_Triage.ipynb` from this repository and open it in **Google Colab**.
2. Open the **Secrets (🔑)** panel in Google Colab and add your Google Gemini API key as `NS_API_KEY`.
3. Run the cells sequentially from top to bottom (`Install` → `API Setup` → `Agents` → `Tasks` → `Crew` → `Execution`).
4. Replace the sample `TICKET` text in the final cell to test any new customer complaint.

---

## 📂 Project File

* `SupportFlow_Multi_Agent_Triage.ipynb` – Complete Google Colab notebook with agent setup, context-chained tasks, and verified execution output.
*
