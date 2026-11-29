# Project Status & Archive Report Dashboard

This directory contains Groovy scripts designed for Atlassian Jira Data Center & Server (ScriptRunner) to perform project status audits, track epic progress and sprint activity, and report on active and archived projects through a self-contained HTML dashboard.

🚀 Overview
The scripts in this section help Jira administrators monitor active projects, review epic completion and overdue dates, track active sprint activity, and inspect archived project metrics. The responsive dashboard includes interactive filtering and sorting, project category grouping, and direct access to selected issue attachments.

📋 1. Project Status & Archive Report (ProjectStatusAndArchiveReport.groovy)
This script audits active and archived Jira projects, summarizes project details and epic progress, identifies overdue epics, tracks active sprints, and renders a clean HTML dashboard.

✨ Key Features
- Epics Progress & Overdue Tracking
- Sprint Activity Monitoring
- Project Archival Metrics & Category Grouping
- Attachment Audit & Direct Access
- Self-Contained RTL Dashboard with interactive filtering & sorting

🛠️ Prerequisites & Dependencies
- Atlassian Jira Data Center / Server (Tested on Jira DC v11+)
- Adaptavist ScriptRunner for Jira installed and licensed.
- Jira Administrator permissions.

⚙️ Configuration & Installation
- Navigate to Manage apps -> ScriptRunner -> REST Endpoints.
- Create a new Custom REST Endpoint and paste the contents of `ProjectStatusAndArchiveReport.groovy` into the script editor.
- Endpoint name: `projectwithdesc`
- Method: `GET`
- Configure `EXCLUDED_PROJECT_KEYS` in the script to omit projects from the report.
- Save and enable the endpoint. Configure access according to your organization's security policy.
- Access URL: `https://<your-jira-base-url>/rest/scriptrunner/latest/custom/projectwithdesc`

🛡️ License
Distributed under the MIT License - Author: Nasim Navaei
