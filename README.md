# Meeting Minutes → AI Analysis → Department Emails (n8n)

An n8n automation that turns messy, unstructured weekly meeting notes into clean, department-specific action items, and emails each head of department only the tasks that belong to them. No manual sorting, no copy-pasting, no follow-up chasing.

## The Problem

Companies hold weekly meetings where every department head contributes notes and requests. The notes are random and mixed together: IT items next to Sales items next to HR items. Someone has to read everything, work out which department each point belongs to, and forward the right parts to the right people. It is slow, error-prone, and easy to forget.

## The Solution

Paste the raw notes into a form. The workflow does the rest:

1. **Intake**: a web form collects the meeting title, date, attendees, and raw minutes.
2. **Deduplication**: the content is hashed, so submitting the same minutes twice is detected and skipped (and logged).
3. **AI analysis**: an AI agent reads the notes and classifies them into *decisions*, *action items*, *discussion points*, and *unresolved questions*. Each action item is assigned to a department from a list of valid departments (e.g. IT, Sales) and, where mentioned, a responsible person.
4. **Validation**: the AI output is checked against a strict JSON schema and verified against the original text. Invalid output is never emailed; it is marked as failed and logged.
5. **Storage**: the meeting, its AI summary, and every task are saved to Google Sheets, giving a full audit trail.
6. **Routing**: tasks are grouped per department, matched to each department's manager email, and sent as one formatted email per head of department.

## Workflow Overview

```
Form Submission
   ↓
Normalize Input → Hash Content → Generate Meeting ID
   ↓
Duplicate? ── yes → Log & stop
   ↓ no
Save Meeting → Load Departments
   ↓
AI Agent (extract decisions / tasks / departments)
   ↓                         ↓ (on failure)
Validate Output          Mark Meeting Failed + Log
   ↓
Save Tasks → Build Per-Department Emails → Send via Gmail
```

## Tech Stack

- **n8n** (workflow engine)
- **OpenAI** via n8n LangChain nodes (structured output parser for reliable JSON)
- **Google Sheets** (database: Meetings, Tasks, Departments, Processed_Items)
- **Gmail** (email delivery)

## Google Sheets Structure

| Sheet | Purpose |
|---|---|
| `Meetings` | One row per meeting: ID, date, title, attendees, original notes, AI summary, status |
| `Tasks` | One row per extracted action item, linked by `Meeting_ID` |
| `Departments` | Department names and manager emails (the routing table) |
| `Processed_Items` | Log of duplicates, failures, and other processing events |

## Key Features

- **Fully hands-off** after form submission
- **Duplicate protection** via content hashing
- **Structured, validated AI output** (no free-text guessing)
- **Department routing driven by a sheet**, so adding a department needs no workflow changes
- **Error handling**: failed analyses are flagged and logged instead of silently dropped
- **Audit trail** of every meeting, task, and event

## Setup

1. Import `WF01_Meeting_Intake_AI_Analysis.json` into n8n (**Workflows → Import from file**).
2. Create a Google Sheet with the four tabs above and the required columns.
3. Add the sheet to the Google Sheets nodes (replace the document ID).
4. Add your credentials in n8n: Google Sheets, OpenAI, and Gmail.
5. Fill the `Departments` sheet with `Department_Name` and `Manager_Email`.
6. Activate the workflow and open the form URL (path: `meeting-minutes`).

## Roadmap

- Follow-up reminders for open tasks
- Task status tracking and completion updates
- Weekly digest across all departments

## Author

**Moaz Sameh**
