# Smart Factory Multi-Agent Orchestration System

This directory contains the n8n implementation and reference material for a shop-floor automation exercise that coordinates IoT telemetry, anomaly triage, and ERP/PLC handoffs via specialized agents.

## Contents
- `Smart Factory Multi-Agent Orchestration System.json` – complete n8n export of the workflow.
- `Smart Manufacturing Implementation at AutoParts Inc.pdf` – narrative briefing that explains the scenario, KPIs, and rollout constraints.

## Workflow highlights
- **Sentinel trigger** polls every five minutes (`Schedule Trigger`) and initializes shared configuration.
- **Telemetry ingestion** pulls IoT readings (`Pull IoT Telemetry`), normalizes payloads, and computes summary stats for downstream decisioning.
- **Anomaly channel** listens for push events (`Sentinel - IoT Anomaly Webhook`), classifies severity (`Classify Anomaly (CRITICAL/NORMAL)`), and logs into a Google Sheet for auditability.
- **Human-in-the-loop checks** decide whether calibration jobs can auto-apply or must be escalated for operator approval before sending instructions to the PLC gateway.
- **Enterprise sync** fetches ERP/HR data to align production schedules and can push updates back via `Update Schedule in ERP`.

## Required configuration
Several nodes contain placeholders that must be set before execution:

| Variable | Purpose |
| --- | --- |
| `iotApiUrl` | Source endpoint for raw telemetry pulls. |
| `orchestratorWebhookUrl` | Callback URL exposed by the orchestrator (for anomaly pushes). |
| `plcGatewayUrl` | API that forwards validated calibration commands to shop-floor PLCs. |
| `erpApiUrl` | ERP/HR system endpoint used for staffing and production updates. |
| `googleSheetsId` | Sheet that stores anomaly logs (defined inside the `Log Anomaly` nodes). |

Store these as n8n credentials or environment variables rather than hard-coding sensitive values.

## How to use the workflow
1. Import the JSON file into n8n (`Import from File`).
2. Create credentials for the HTTP Request, Webhook, and Google Sheets nodes noted above.
3. Enable the workflow and trigger it manually once to confirm the configuration.
4. Switch the schedule trigger to “active” to process telemetry on the five-minute cadence.

## Hosted reference instance
The assignment’s canonical build is deployed here: https://niko07.app.n8n.cloud/workflow/Qr9V93swTi0cgUCn  
Use it to see the live node map, inspect execution history, or demo behavior without a local setup.

## Supporting research
Consult the PDF in this folder for narrative context (factory layout, agent responsibilities, risk mitigations). Capture any experiment notes or scenario tweaks in the `analysis/` folder to keep the submission aligned with the source material.

