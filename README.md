# AI Job Application Tracker

An automated job search and application tracking system built with **NestJS, PostgreSQL, Prisma, Docker, n8n, Gemini AI, and Google Sheets**.

![n8n workflow showing Outlook, Gemini, and Google Sheets automation](data/work-flow.png)

---

## Architecture & Tech Stack

- **Backend:** NestJS (TypeScript) with local testing and e2e setup.
- **Database:** PostgreSQL running locally via Docker Compose, managed with Prisma ORM.
- **Automation & Orchestration:** n8n for workflow pipelines (Outlook email ingestion, Gemini AI extraction, and Google Sheets updates).
- **AI Engine:** Google Gemini for parsing job alerts, confirmation emails, and status updates.

---

## Local Setup & Testing

### 1. PostgreSQL with Docker
Spin up local database services using Docker Compose:
```bash
docker compose up -d
```
![PostgreSQL local container running in Docker](data/postgres-local-docker.png)

Verify database connectivity via command line:
```bash
pg_isready -h localhost -p 5432
```
![Database connection test via command line](data/db-conection-test-via-cmd.png)

### 2. Prisma Setup & DB Configuration
Configured Prisma ORM (adapting from legacy v6/v7 commands to the modern approach) to interactively initialize connection files (`db.ts`, `contract.d.ts`, etc.):
![Prisma setup verification test](data/prisma-setup-test.png)

### 3. Backend & Testing Setup
Navigate to the backend directory, install dependencies, and run test suites:
```bash
cd backend
npm install
npm run test
npm run test:e2e
```
Verify CLI and `npx` execution paths for test runners and local tooling:
![NPX path test for local tooling and execution](data/path-test-npx.png)

---

## Workflow & Integrations

### n8n Automation Pipeline
- **Outlook Integration:** Multitenant Microsoft Entra ID OAuth configured for personal Microsoft accounts and Outlook triggers.
- **Microsoft Entra ID Setup:**
  ![Microsoft Entra ID supported account types configuration](data/azure-id-multitenant.png)
- **Gemini AI Classification:** Extracts company details, job titles, salary, status, and summary into structured JSON.
  ![Gemini model node configured in n8n](data/ai-gemini-setup.png)
- **Google Sheets Integration:** Automatically appends or updates application rows using unique email IDs.
  - *OAuth Setup & Test Users:*
    ![Google OAuth access verification screen](data/google-sheet-access-denied.png)
  - *Sheet Append / Update Mapping:*
    ![Google Sheets append configuration](data/sheets-append-setup.png)
