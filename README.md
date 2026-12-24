# 🤖 SupportFlow: Multi-Agent Customer Support Triage System

**Tech Stack:** `Python 3.10+` • `CrewAI` • `Google Gemini API` • `Google Colab` • **Status:** `Completed ✅`

---

## 📌 Overview

In high-volume e-commerce operations, support teams spend nearly **40% of their time** manually reading, categorizing, and routing incoming customer tickets. I built **SupportFlow**, a sequential multi-agent AI workflow using **CrewAI** and **Google Gemini API**, to automate internal ticket triage without sending unverified replies directly to customers.


## 🗺️ System Architecture (Workflow Diagram)

```mermaid
flowchart LR
    A[📩 Raw Customer Ticket] --> B[🤖 Agent 1: Classifier\nCategory & Urgency]
    B --> C[🔀 Agent 2: Router\nInternal Team & SLA]
    C --> D[📋 Agent 3: Logger\nStructured Internal Record]
    D --> E[✅ Internal Triage Log\nZero Customer Reply]
---

## ⚙️ How My Workflow Works

My system processes a raw customer support ticket through **three specialized agents** working in a strict sequence (`Process.sequential`):

| Step | Agent Role | Core Responsibility |
| :--- | :--- | :--- |
| **1** | **Support Ticket Classifier** | Identifies issue **Category** (Billing, Delivery, Technical, Returns) & **Urgency** (Low, Medium, High). |
| **2** | **Support Ticket Router** | Assigns the right **Internal Team** & sets a clear **SLA** response deadline (e.g., `2 Hours` for High). |
| **3** | **Support Triage Logger** | Compiles a structured **Internal Triage Record** with a strict guardrail against customer-facing replies. |

---
## 🧪 Sample Input & Verified Execution Output

**Input Customer Ticket:**
"My order #4829 was marked delivered yesterday, but I never received the package. The payment of ₹3,499 is already deducted, and I need this resolved urgently before my trip tomorrow."

**Verified CrewAI Output:**
<--- (<img width="1901" height="950" alt="Screenshot 2026-12-24 183447" src="https://github.com/user-attachments/assets/3fbb1ce8-c7c2-4fd2-b3ff-e1e13bd827f1" />
) --->
* **Ticket Summary:** Customer reported a missing package for a pre-paid order. Immediate investigation required as the customer is departing for travel within 24 hours.
* **Category:** Delivery
* **Urgency:** High
* **Assigned Team:** Logistics Team
* **SLA:** 2 Hours

## 🛠️ Challenges Faced & Solutions

* **API Rate Limits & Latency:** Running three sequential LLM calls on a free-tier API key initially caused rate-limit delays. I resolved this by using asynchronous execution (`await crew.kickoff_async()`) wrapped in structured `try-except` error handling.
* **Preventing Hallucinated Replies:** To ensure the AI never drafts an external message to the customer, I added explicit negative constraints across every agent's backstory and task prompt.

---

## 📈 Business Impact & Key Takeaways

* **Faster Triage:** Designed to cut manual ticket sorting time by **~40%**.
* **Zero Customer-Facing Risk:** Guarantees **100% internal-only logging** for safe human review.
* **Model Used:** Google Gemini (`gemini-3.1-flash-lite`) orchestrated via CrewAI.

---

## 🚀 How to Run This Project

1. Download `SupportFlow_Multi_Agent_Triage.ipynb` from this repository and open it in **Google Colab**.
2. Open the **Secrets (🔑)** panel in Google Colab and add your Google Gemini API key as `NS_API_KEY`.
3. Run the cells sequentially from top to bottom (`Install` → `API Setup` → `Agents` → `Tasks` → `Crew` → `Execution`).
4. Replace the sample `TICKET` text in the final cell to test any new customer complaint.

---

## 📂 Project File

* `SupportFlow_Multi_Agent_Triage.ipynb` – Complete Google Colab notebook with agent setup, context-chained tasks, and verified execution output.
