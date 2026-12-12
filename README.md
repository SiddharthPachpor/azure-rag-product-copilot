<p align="center"><img src="assets/brandy_hero.png" alt="Brandy, Zero-Hallucination Product Copilot on Azure AI Foundry" width="100%"></p>

# Brandy: Zero-Hallucination Product Copilot (Azure AI Foundry)

Brandy is a retrieval-augmented generation (RAG) copilot that answers customer questions only from the Outlander Gear product catalogue and cites the source document for every answer. It scored 100% groundedness in automated evaluation: nothing in its answers was invented. In Azure the agent resource is named Outlander-Product-Copilot. Built on Azure AI Foundry with the Microsoft Foundry Agent workflow, Azure AI Search and gpt-5-mini.

Siddharth Pachpor · December 2026

| | |
|---|---|
| **Source data** | 25 product files (Azure-Samples `product-info`) |
| **Index** | `product-info-public` · 138 chunks · 1,536-dim vectors (text-embedding-ada-002) · semantic ranker on |
| **Agent** | `Outlander-Product-Copilot` v5 · gpt-5-mini Global Standard · knowledge base `outlander-knowledge` |
| **Automated evaluation (v4)** | Overall **78%** (7/9) · Groundedness **100%** · Relevance 67% · Similarity 67% |
| **Deployment** | Status **Running** · Responses endpoint **Active, Azure RBAC** · authenticated preview web app |

## What it does

Ask a product question. The agent queries the knowledge base, reads the matching product chunks and answers with numbered citations.

> **Q:** How much do the TrailWalker Hiking Shoes cost?
> **A:** The TrailWalker Hiking Shoes cost $110. `[1] product_info_11.md` `[2] product_info_11.md`

> **Q:** Which tent is the most waterproof?
> **A:** The Alpine Explorer Tent is the most waterproof. Its rainfly has a 3000 mm waterproof rating. `[1] product_info_15.md` `[2] product_info_8.md`

## Architecture

```mermaid
flowchart LR
  subgraph Ingestion [Ingestion, ran once]
    A[25 product files<br/>Blob Storage] --> B[Indexer + skillset<br/>Azure AI Search]
    B --> C[text-embedding-ada-002<br/>1,536-dim vectors]
    C --> D[(Index product-info-public<br/>138 chunks)]
  end
  subgraph Query [Query, per question]
    U[User] --> G[Foundry agent<br/>Outlander-Product-Copilot v5]
    G --> K[Knowledge base<br/>outlander-knowledge]
    K --> D
    D --> K --> M[gpt-5-mini]
    M --> R[Answer + citations]
  end
  I[Managed identity + Azure RBAC] -.-> B
  I -.-> C
  I -.-> G
```

Every service-to-service call used the system-assigned managed identity of the search service (Storage Blob Data Reader, Cognitive Services OpenAI User). No API keys were used anywhere in the build.

## Results

| Metric | Value |
|---|---|
| Overall score | 78% (7 of 9 checks) |
| Groundedness | 100% (3/3) |
| Relevance | 67% (2/3) |
| Similarity | 67% (2/3) |
| P50 / P95 latency | 18.1 s / 22.1 s |
| Target tokens / evaluation tokens | 76,249 / 78,895 |
| Judge model | gpt-5-mini |

Manual evaluation on the traces of v5: one Bad (narration only, no price) and one Good (correct price with citations). The full write-up is in [`submission/01_Evaluation_Report.pdf`](submission/01_Evaluation_Report.pdf).

## What broke and how it was fixed

| Incident | What happened | Resolution |
|---|---|---|
| A. Retired ingestion API | The legacy Foundry 'Create a vector index' wizard failed with NotFound: the Azure OpenAI On Your Data ingestion APIs have been retired. | Switched to the Azure AI Search import wizard (RAG scenario) in the Azure portal. |
| B. Managed identity and roles | The RAG wizard warned that the search service had no system-assigned managed identity and could not verify read access to Blob Storage. | Enabled the managed identity, assigned Storage Blob Data Reader on the storage account and Cognitive Services OpenAI User on the Foundry resource. The wizard then showed all permissions granted. |
| C. Full index, zero results | The first index product-info reached 138 chunks but returned nothing for the signed-in user because document-level permission filtering was enabled. | Created product-info-public without document-level filtering. Search Explorer then returned the TrailWalker chunk with a semantic answer containing the $110 price. |
| D. Rate limit exceeded | The first grounded question returned a 429 rate_limit_exceeded error from gpt-5-mini. | Waited for the per-minute window; later turns completed. Token usage per turn is documented in the traces. |
| E. Grounded but incomplete answer | The web preview returned citations and a narration of steps but no price. | Rewrote the instructions so the answer comes first, then the citations. Published as version 5 and verified in the preview web app. |

## Repository layout

```
assets/                       Brandy hero image
screenshots/                  52 build screenshots in chronological order, descriptive names
submission/                   evidence package (also zipped as Outlander_Copilot_Submission.zip)
  01_Evaluation_Report.pdf    evaluation report (docx included)
  02_Deployment_Confirmation.png
  03_Sample_Interactions/     successful, comparison, incomplete, playground, rate-limit
  04_Agent_Configuration.png  + 04b model and tools, 04c knowledge base (replaces the Prompt Flow screenshot)
  05_outlander_evaluation.jsonl
  06_Evaluation_Evidence/     automated results, manual annotations, evaluation setup
  07_Build_Evidence_Full_Chronology/   all 52 screenshots
```

## Evidence checklist

| Criterion | Evidence |
|---|---|
| AI model is deployed within the project | 04_Agent_Configuration.png, 04b_Agent_Configuration_Model_and_Tools.png (gpt-5-mini Global Standard deployment selected in the agent); 07_Build_Evidence/16 (text-embedding-ada-002 deployment selected for vectorisation) |
| Upload and management of data | 07_Build_Evidence/03 (source dataset), 09 (product-info blob folder selected as data source), 14 (read permission granted on the storage account) |
| AI Search index using the uploaded data | 07_Build_Evidence/17 to 30 (index creation, schema, indexing progress to 138 chunks, retrieval test); 04c (knowledge base connected to the index) |
| Implementation of the copilot (Foundry Agent workflow) | 04_Agent_Configuration.png, 04b, 04c and section 8 of the evaluation report |
| Copilot tested with relevant questions | 03_Sample_Interactions (five screenshots) |
| Automated evaluation with a structured dataset | 05_outlander_evaluation.jsonl; 06_Evaluation_Evidence/Automated_Evaluation.png and Automated_Evaluation_Duration_Tokens.png; evaluation setup screenshots |
| Manual prompt evaluation | 06_Evaluation_Evidence/Manual_Evaluation_01.png and Manual_Evaluation_02.png |
| Copilot deployed and verified | 02_Deployment_Confirmation.png; 07_Build_Evidence/47 and 49 (authenticated preview web app) |

## Notes

- The copilot uses the current Microsoft Foundry Agent workflow, not the legacy Prompt Flow. The agent configuration screenshots and section 8 of the report document the equivalent components.
- The automated evaluation ran on agent v4. The deployed agent is v5, which only moves the answer before the citations; v5 was verified manually.
- Known limitations: 16,000 to 20,000 input tokens per turn, occasionally incomplete final answers, one 429 rate limit on the 45,000 tokens-per-minute deployment, no document-level access control on the final index (fictional public data), no load test or security review.

## Reproduce

1. Create an Azure AI Foundry project and an Azure AI Search service with a system-assigned managed identity.
2. Upload the `product-info` folder as a data asset; it lands in the workspace Blob Storage.
3. In the search service run **Import data → RAG**, point at the blob folder, pick a text-embedding-ada-002 deployment with managed-identity authentication, enable the semantic ranker, leave document-level permissions off for public data, and create.
4. Grant the search identity Storage Blob Data Reader on the storage account and Cognitive Services OpenAI User on the Foundry resource.
5. Create a Foundry agent with a gpt-5-mini deployment, add a knowledge base that references the index, disable the harness tools, and instruct the agent to retrieve, answer, then cite.
6. Upload `05_outlander_evaluation.jsonl` as a dataset and run an evaluation with the Similarity, Relevance and Groundedness evaluators.
7. Annotate traces, publish the agent, and verify the Responses endpoint and preview web app.
