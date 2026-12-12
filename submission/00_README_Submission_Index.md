# Brandy: Zero-Hallucination Product Copilot · Evidence package

Siddharth Pachpor · 12 December 2026

| File | Content |
|---|---|
| 01_Evaluation_Report.pdf (and .docx) | Report with automated and manual evaluation results, sample interactions, agent configuration, deployment confirmation, incidents, rubric mapping |
| 02_Deployment_Confirmation.png | Agent Running, active version 5, Responses endpoint Active with Azure RBAC |
| 03_Sample_Interactions/ | Successful_Price_Query, Waterproof_Tent_Query, Incomplete_Response, Playground_Price_Query_Agent_v4, Rate_Limit_Error_Agent_v3 |
| 04_Agent_Configuration.png, 04b, 04c | Foundry agent configuration (replaces the Prompt Flow screenshot per the updated instructions) |
| 05_outlander_evaluation.jsonl | Evaluation dataset used for the automated evaluation |
| 06_Evaluation_Evidence/ | Automated_Evaluation, Automated_Evaluation_Duration_Tokens, Manual_Evaluation_01, Manual_Evaluation_02, Evaluation_Setup_Review, Evaluators_Selected, Evaluation_Dataset_Selection |
| 07_Build_Evidence_Full_Chronology/ | All 52 build screenshots in order |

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
