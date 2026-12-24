SupportFlow: Multi-Agent Customer Support Triage System


Overview

In high-volume e-commerce operations, support teams spend nearly 40% of their time manually reading, categorizing, and routing incoming customer tickets. I built SupportFlow, a sequential multi-agent AI workflow using CrewAI and Google Gemini API, to automate internal ticket triage without sending unverified replies directly to customers.

How My Workflow Works

My system processes a raw customer support ticket through three specialized agents working in a strict sequence (Process.sequential):
1. Support Ticket Classifier: Reads the ticket and identifies the issue Category (Billing, Delivery, Technical, or Returns) and Urgency (Low, Medium, or High).
2. Support Ticket Router: Uses the classification report to assign the ticket to the right Internal Team and sets a clear SLA response deadline (e.g., 2 hours for High urgency).
3. Support Triage Logger: Combines all decisions into a clean, structured Internal Triage Record while enforcing a strict guardrail that prevents any customer-facing message.

Challenges Faced & Solutions

• API Rate Limits & Latency: Running three sequential LLM calls on a free-tier API key initially caused rate-limit delays and execution hangs. I resolved this by switching to an asynchronous execution pattern (await crew.kickoff_async()) wrapped in structured try-except error handling.
• Preventing Hallucinated Customer Replies: To ensure the AI never drafts an external email to the customer, I added explicit negative constraints across every agent's backstory and task prompt.

Business Impact & Key Takeaways

• Faster Triage: Designed to reduce manual ticket sorting time by ~40% through automated routing and SLA assignment.
• Zero Customer-Facing Risk: Guarantees 100% internal-only logging for safe human-in-the-loop review.
• Tech Stack: Python, CrewAI, Google Gemini (gemini-3.1-flash-lite), Google Colab.

How to Run This Project

1. Download SupportFlow_Multi_Agent_Triage.ipynb from this repository and open it in Google Colab.
2. Open the Secrets (key icon) panel in Google Colab and add your Google Gemini API key as NS_API_KEY (or update the secret name in the setup cell).
3. Run the cells sequentially from top to bottom (!pip install crewai → API setup → Agents → Tasks → Crew → Execution).
4. Replace the sample TICKET text in the final cell to test any new customer complaint.

Project File

• SupportFlow_Multi_Agent_Triage.ipynb – Complete Google Colab notebook containing agent definitions, context-chained tasks, sequential crew setup, and verified execution output.
