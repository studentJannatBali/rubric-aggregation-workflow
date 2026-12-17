
# Rubric Aggregation Automation Workflow using n8n

## Project Overview

This project automates the evaluation of rubric-based submissions using **n8n**. It receives reviewer scores through a webhook, validates the input, prevents duplicate processing, calculates weighted scores, supports human approval, simulates notification delivery with retry logic, and generates JSON log files for auditing.

The workflow demonstrates a complete automation pipeline following common enterprise workflow patterns.

---

## Features

- Webhook-based submission intake
- Duplicate event detection using Data Tables
- Input validation
- Weighted score calculation
- Automatic Pass / Review / Reject decision
- Human-in-the-loop approval using Wait node
- Mark processed submissions
- Mock external notification
- Retry mechanism
- JSON log generation
- Local file storage

---

## Workflow

```text
Webhook
    │
    ▼
Check Duplicate
    │
    ▼
Validate & Score
    │
    ▼
Is OK?
 ┌──┴──┐
 │     │
No    Yes
 │      │
 ▼      ▼
Log   Human Approval
          │
          ▼
    Mark Processed
          │
          ▼
 Mock Send + Retry
          │
          ▼
 Create Final Log
          │
          ▼
 Convert to File
          │
          ▼
 Write File to Disk
```

---

## Technologies Used

- n8n
- JavaScript (Code Nodes)
- Data Tables
- Webhooks
- Wait Node
- JSON
- Read/Write Files
- PowerShell (Testing)

---

## Duplicate Detection

The workflow checks whether an incoming `event_id` already exists in the `processed_events` Data Table.

If found:

- Processing stops
- Duplicate event is logged

Otherwise:

- Workflow continues normally

---

## Validation

The workflow validates:

- event_id exists
- submission_id exists
- reviewer list is present
- reviewer scores are numeric
- scores remain between 0 and 10

Invalid submissions are rejected and logged.

---

## Weighted Score Calculation

Each reviewer receives a weighted score.

The workflow then calculates the final aggregated score.

Based on configurable thresholds, the workflow generates one of the following decisions:

- Pass
- Review
- Reject

---

## Human Approval

Before completing the workflow, execution pauses using the Wait node.

A human reviewer resumes the workflow, demonstrating a Human-in-the-Loop approval process.

---

## Retry Logic

The workflow simulates sending results to an external service.

If delivery fails, retry logic attempts again until the configured maximum number of retries is reached.

Each attempt is logged.

---

## Logging

The workflow generates JSON log files containing:

- Event ID
- Submission ID
- Reviewer Scores
- Final Score
- Decision
- Human Approval Status
- Retry Attempts
- Timestamp

---

## Example Output

```json
{
  "event_id": "EVT001",
  "submission_id": "SUB001",
  "status": "Completed",
  "final_score": 8.1,
  "decision": "Pass",
  "approval": "Approved by human",
  "attempts": 1
}
```

---

## Learning Outcomes

Through this project, the following concepts were implemented:

- Workflow Automation
- Human-in-the-loop Systems
- Duplicate Detection
- Data Validation
- Retry Mechanisms
- Logging and Auditing
- Webhook Integrations
- State Management

---

## Author

**Jannat Bali**

B.Tech Computer Science Engineering

Agentic AI & Automation Enthusiast
