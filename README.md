# Job Application Automation – Progress Update

I've been building a job application automation system using **n8n, Microsoft Outlook, Gemini AI and Google Sheets**.

The goal is to automate the boring parts of my job search: collecting job opportunities, tracking applications, monitoring company feedback and eventually generating tailored CVs and cover letters based on my actual skills and experience.

## What I've managed to set up

![n8n workflow showing the Outlook, Gemini and Google Sheets automation](data/work-flow.png)

_The current workflow: collect emails, remove duplicates, prepare the data, classify it with Gemini, and append or update the tracker._

### 1. Outlook integration

- Connected my Microsoft Outlook account to n8n.
- Added an Outlook Trigger configured for newly received messages.
- Initially, I struggled to get the trigger to retrieve older emails. It kept pulling the same old email.
- Discovered that the trigger listens for new messages rather than importing historical emails.
- Resolved this by adding a separate Manual Trigger and a Microsoft Outlook Get Many Messages action.

Outlook OAuth was configured as a multitenant Microsoft Entra ID application so the workflow could use personal Microsoft accounts.

![Microsoft Entra ID supported account types configured for Any Entra ID tenant plus personal Microsoft accounts](data/azure-id-multitenant.png)

### 2. Email collection and filtering

- Configured Get Many Messages with a limit of 5 for initial testing.
- Added search filters for job-related emails.
- Tested keywords such as `career` and `recruit`.
- Added another Outlook search for `careers@`.
- Used a Merge node in Append mode to combine the results.
- Added Remove Duplicates, comparing emails using their unique `id`.

This gives me a way to collect existing job-related emails without repeatedly processing the same messages.

### 3. Email standardisation

Added an Edit Fields node to standardise the information coming from Outlook.

Created these fields:

- `subject`
- `sender`
- `body`

Kept the original input fields as well so important information like the email ID and received date wouldn't be lost.

### 4. Gemini AI integration

I decided to use Gemini directly through n8n instead of trying to integrate OpenCode into the workflow.

Reasons:

- Simpler integration.
- No need to expose a local OpenCode installation to Docker.
- Fixed AI tasks don't require a complicated agent.
- Gemini offers a free API tier with usage limits.

Created a Google Gemini API credential and configured the Gemini 2.5 Flash-Lite model.

![Gemini model node configured in n8n with the Google Gemini credential](data/ai-gemini-setup.png)

The AI prompt instructs Gemini to classify emails and extract:

- Company
- Job title
- Email type
- Application status
- Job location
- Salary
- Job URL
- Summary
- Email ID
- Date received

Email types include:

- Job alerts
- Application confirmations
- Interviews
- Rejections
- Offers
- Other

Application statuses include:

- Interested
- Applied
- Interview
- Rejected
- Offered
- Unknown

I enabled JSON output so the results could be processed by n8n.

### 5. JavaScript processing

Gemini returned its structured JSON inside a text response.

I added a JavaScript Code node to parse that response and expose the information as individual fields.

The first attempt failed because the code referenced an Edit Fields node that wasn't directly connected to the Code node.

I resolved this by changing the approach: Gemini now includes the original email ID and received date in its response, and the Code node extracts those fields directly.

The JavaScript now works successfully.

### 6. Google Sheets integration

Created a Google Cloud project called `Job Automation`.

Enabled:

- Google Sheets API
- Google Drive API

Configured Google OAuth:

- Created a Web Application OAuth client.
- Added the n8n callback URL.
- Configured the app for External access.
- Added my Google account as a test user after initially encountering Google's access-blocked verification warning.

Successfully connected Google Sheets to n8n.

Google OAuth initially returned an access-blocked screen while the app was in testing and before my account had been added as a test user.

![Google access-blocked verification screen for the Job Automation app](data/google-sheet-access-denied.png)

Created a spreadsheet called **Job Application Tracker**, with an `Applications` tab.

Added these columns:

- Email ID
- Company
- Job Title
- Email Type
- Status
- Location
- Salary
- Job URL
- Summary
- Date Received

Configured Google Sheets using **Append or Update Row**, matching records using Email ID.

Mapped all the fields from the JavaScript node.

![Google Sheets append-or-update configuration with fields mapped by column name](data/sheets-append-setup.png)

### 7. Current result

**SUCCESS: The first complete test execution worked.**

Outlook emails were retrieved, processed by Gemini, converted into structured data and successfully written to Google Sheets.

One example Gemini correctly identified:

- Company: FDM Group
- Position: Junior Solution Analyst
- Email type: Application confirmation
- Status: Applied

It also generated a summary confirming receipt of the application.

## What still needs to be done

This is where I want to take the project next:

1. Connect the original Outlook Trigger to the processing pipeline so future emails are handled automatically.
2. Expand email classification to catch application feedback, interview invitations, rejections and offers.
3. Make sure existing applications are updated rather than duplicated.
4. Improve job alert extraction so actual vacancies are captured, not just application emails.
5. Build a job scoring system that evaluates opportunities against my existing skills and experience.
6. Integrate my master CV, skills and project information.
7. Generate tailored CVs and cover letters for suitable vacancies.
8. Save generated documents into a dedicated output folder.
9. Keep OpenCode with Gemini available for reviewing and refining generated documents.
10. Eventually add application follow-up reminders and useful job-search analytics.

## My intended architecture

- **n8n:** Workflow orchestration and automation.
- **Outlook:** Email collection and monitoring.
- **Gemini:** Email classification, job analysis and document generation.
- **Google Sheets:** Application tracking and status management.
- **OpenCode:** Development assistance and manual document refinement.
- **Local storage:** CVs, cover letters and generated application documents.

The main objective is to build something that genuinely helps me manage my job search, rather than just another AI demo.

I want the system to reduce repetitive admin, help me identify suitable opportunities and make it easier to apply consistently while keeping everything grounded in my real skills and experience.
