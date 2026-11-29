# Project Status & Archive Report Dashboard

This directory contains Groovy scripts designed for Atlassian Jira Data Center & Server (ScriptRunner) to perform project status audits, epic progress tracking, and archival metrics reporting.

---

## 🚀 Overview

The scripts in this section help Jira administrators gain full visibility over active and archived projects. It extracts real-time sprint data, epic completion percentages, overdue deadlines, and project documentation directly into a self-contained, interactive RTL dashboard rendered via a ScriptRunner custom REST endpoint.

---

## 📋 1. Project Status & Archive Report (`ProjectStatusReport.groovy`)

This script audits all Jira projects, groups them by project category, tracks active sprints and overdue epics, logs due-date revision histories, and outputs a complete responsive HTML/JS dashboard.

---

## ✨ Key Features

- **Epics Progress & Overdue Tracking:** Automatically calculates completion rates based on issue resolution status and highlights overdue epics along with due-date change history.
- **Sprint Activity Monitoring:** Detects active sprints across projects in real-time.
- **Project Archival Metrics:** Segregates active vs. archived projects with dynamic rate calculations and last-update audit (within 7/30 days).
- **Document & Attachment Audit:** Aggregates linked project attachments (PDF, DOCX, XLSX, PPTX) accessible via embedded modal dialogs.
- **Interactive RTL Dashboard:** Clean, self-contained dashboard with fast client-side filtering, sorting, and stats cards.
- **Configurable Exclusions:** Easily exclude maintenance or continuous projects from the scan list.

---

## 🛠️ Prerequisites & Dependencies

- **Atlassian Jira Data Center / Server** (Tested on Jira DC v11+)
- **Adaptavist ScriptRunner for Jira** installed and licensed.
- **Jira System Administrator** permissions to register REST endpoints.

---

## ⚙️ Configuration & Installation

1. Navigate to **Jira Administration** ➔ **Manage apps** ➔ **ScriptRunner** ➔ **REST Endpoints**.
2. Click **Add Endpoint** ➔ select **Custom Endpoint**.
3. Set the endpoint details:
   - **HTTP Method:** `GET`
   - **Endpoint Name:** `projectwithdesc`
4. Paste the content of `ProjectStatusReport.groovy` into the script editor.
5. In the top section of the script, customize `EXCLUDED_PROJECT_KEYS` to exclude your ongoing/internal projects:
```groovy
   def EXCLUDED_PROJECT_KEYS = ['PROJ1', 'PROJ2'] // Add keys to ignore
   
