# Schematix

**Schematix** is an intelligent hardware copilot designed to bridge the gap between high-level hardware design and low-level circuit logic. 

Standard retrieval-augmented generation (RAG) struggles with the complex relationships found in technical datasheets. Schematix solves this using **GraphRAG**. By parsing hardware datasheets into an interconnected Knowledge Graph, it understands pinouts, voltage requirements, and component relationships (e.g., connecting an ESP32 to a BTS7960 motor driver).

## Version 1.0 Scope (The MVP)
The current MVP is focused strictly on localized Knowledge Graph generation and retrieval:
* **Ingestion:** Parses 3-5 local hardware datasheets (PDFs).
* **Graph Generation:** Extracts hardware entities (pins, voltages, protocols) and relationships using a local LLM.
* **Storage:** Stores the network in a cloud-hosted Neo4j Graph Database.
* **Retrieval:** Allows users to query the graph for accurate, logic-based wiring and compatibility answers.

*(Note: Web searching, automated BOM generation, and UI are planned for future versions).*

## Tech Stack (V1)
* **Language:** Python 3.11
* **Database:** Neo4j (AuraDB)
* **LLM Engine:** DeepSeek R1 (Local)
* **Graph Orchestration:** LlamaIndex / LangChain

## Author
**Sanketvardhan Bhonsle**
*AI Robotic Engineer*

---
*Built to make hardware engineering faster, safer, and smarter.*