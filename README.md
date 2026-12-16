# CampusX Automated Refund Agent

An agentic AI capstone project using Google Agent Development Kit (ADK), Python and SQLite to automate course refund requests for a simulated EdTech platform.

## Overview

The agent is designed to identify students, retrieve course enrollments, evaluate refund eligibility, collect feedback, request confirmation and persist refund requests. Students can also check the status of previously submitted requests in a new conversation.

This is a learning project inspired by the CampusX Google ADK tutorial. It uses synthetic data and does not process real payments.

## Tech Stack

- Python
- Google Agent Development Kit (ADK)
- SQLite and Python's `sqlite3` module
- LLM function calling and custom tools
- ADK Web development interface

## Refund Policy

An enrollment is eligible when:

- The purchase was made within the last seven days.
- Course completion is at most 20% (inclusive, following the supplied seed data).
- The enrollment is active and has no existing refund request.

The refund amount is the actual amount paid, not the listed course price. A non-empty refund reason and user confirmation are required before submission.

## Agent Workflow

```mermaid
flowchart TD
    A[Student requests refund] --> B[Identify student by registered email]
    B --> C[Retrieve enrollments]
    C --> D[Select course]
    D --> E[Check refund eligibility]
    E -->|Not eligible| F[Explain rejection]
    E -->|Eligible| G[Display refund amount and collect reason]
    G --> H{User confirms?}
    H -->|Yes| I[Save refund request in SQLite]
    H -->|No| J[Do not modify database]
    I --> K[Return request status]
```

## Custom Agent Tools

The planned agent exposes six function tools. Names below describe their intended responsibilities.

| Tool | Responsibility |
| --- | --- |
| `identify_student` | Find a student using their registered email. |
| `get_my_enrollments` | Retrieve the student's course enrollments. |
| `get_refund_policy` | Return the applicable refund rules. |
| `check_refund_eligibility` | Validate purchase age, completion and enrollment status. |
| `request_refund` | Record a confirmed refund request and its reason. |
| `get_refund_status` | Retrieve the current refund status. |

## Database Design

The SQLite database contains three relational tables:

| Table | Key fields | Seed records |
| --- | --- | ---: |
| `students` | student_id, name, email | 5 |
| `courses` | course_id, course_name, price | 3 |
| `enrollments` | enrollment_id, student_id, course_id, purchased_at, amount_paid, completion_percent, status, refund_reason | 10 |

```mermaid
erDiagram
    STUDENTS ||--o{ ENROLLMENTS : has
    COURSES ||--o{ ENROLLMENTS : includes
```

The schema uses primary keys, foreign keys, unique student emails and CHECK constraints for prices, completion percentages and enrollment statuses. Purchase timestamps are stored in UTC ISO 8601 format. Monetary values are stored in whole INR.

### Enrollment Statuses

| Status | Meaning |
| --- | --- |
| `active` | Active enrollment without a refund request. |
| `refund_requested` | Refund request recorded and awaiting processing. |
| `refunded` | Refund marked as completed in the sample database. |

## Project Structure

Target layout (agent and tool files are described by the tutorial; their local implementation has not been verified):

```text
campusx_refund_agent/
├── __init__.py
├── agent.py
├── tools.py
├── setup_database.py
├── campusx.db          # Generated locally
├── .env                # Local API credentials
└── .gitignore
```

## Getting Started

### 1. Create a virtual environment (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install google-adk
```

SQLite is included in Python's standard library; no separate Python package is required.

### 2. Initialize the database

From the agent directory, assuming the setup script is named `setup_database.py`:

```powershell
python setup_database.py
```

Expected record counts:

```text
courses: 3
students: 5
enrollments: 10
```

The script creates `campusx.db` alongside itself and refuses to overwrite an existing database. Purchase dates are relative to the time the database is created, so eligibility changes as time passes.

### 3. Configure the agent

Once `agent.py` and `tools.py` are implemented, configure the model credentials in the agent's `.env` file. For a Gemini API configuration, for example:

```dotenv
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=your_api_key_here
```

Use the model configured in your agent implementation.

### 4. Run the agent

From the parent directory containing the ADK agent package:

```powershell
adk web
```

Open the local URL printed in the terminal and select the refund agent.

## Sample Test Scenarios

These expected outcomes apply to a freshly seeded database, before any status changes.

| Enrollment | Student | Course | Expected result |
| --- | --- | --- | --- |
| ENR001 | Rahul | Google ADK | Eligible: INR 1,499 |
| ENR002 | Rahul | LLMOps | Outside purchase window |
| ENR003 | Priya | Google ADK | Eligible: INR 1,999 |
| ENR004 | Priya | Advanced RAG | Completion exceeds 20% |
| ENR005 | Aman | LLMOps | Already requested |
| ENR006 | Aman | Advanced RAG | Already refunded |
| ENR007 | Neha | Google ADK | Eligible: exactly 20% completion |
| ENR008 | Neha | LLMOps | Both policy limits exceeded |
| ENR009 | Vikram | Advanced RAG | Eligible: INR 1,999 |
| ENR010 | Vikram | LLMOps | Completion exceeds 20% |

Example conversation to test once the agent is implemented:

```text
User: I want a refund for my Google ADK course.
Agent: Please provide your registered email.
User: rahul@example.com
Agent: You are eligible for a refund of INR 1,499. Please provide a reason.
User: The course does not meet my learning requirements.
Agent: Please confirm your refund request.
User: Confirm.
Agent: Your refund request has been recorded and is awaiting processing.
```

## Inspecting the Database

`campusx.db` is a binary SQLite file, not a text document. Use the SQLite Viewer extension in VS Code, or Python 3.12+:

```powershell
python -m sqlite3 campusx.db
```

```sql
SELECT * FROM students;
SELECT * FROM courses;
SELECT * FROM enrollments;
```

## Git and Security

Recommended `.gitignore` entries:

```gitignore
.env
.venv/
__pycache__/
*.pyc
*.db
*.db-journal
*.db-wal
*.db-shm
```

Commit the database setup script rather than the generated database. Never commit API keys. Email lookup is suitable for this synthetic demo, but it is not authentication. A production system must verify identity and enrollment ownership before exposing or modifying records, enforce policy and duplicate-request protection in backend tools, and integrate a payment provider securely.

## Current Status and Scope

- Database initialization and sample dataset: supplied implementation.
- Agent orchestration, six custom tools, confirmation and status lookup: target functionality from the tutorial; local implementation not verified.
- Real payment transfers and live CampusX integration: out of scope.

## Learning Objectives

- Build tool-enabled agents with Google ADK.
- Connect LLM workflows to relational databases.
- Enforce deterministic business rules through Python tools.
- Design multi-turn workflows with confirmation before database writes.
- Separate agent instructions, business logic and database initialization.

## Acknowledgments

Inspired by the CampusX Google ADK course capstone on automated refund agents.


![Testing the agent](Test.png)
![Testing the agent](Test-1.png)
![alt text](Test-2.png)
![alt text](Test-3.png)
![alt text](Test-4.png)

![alt text](Checking-the-status-after-succesfully-requesting-refund-5.png)