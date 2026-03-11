# n8n-sales-automation
Automated Sales Reporting Workflow using n8n
# Automated Sales Reporting Workflow using n8n

## Project Overview
This project demonstrates an automated data workflow built using **n8n** to process sales data and generate automated reports.

The workflow reads sales data from Google Sheets, calculates key performance metrics, and sends an automated email report.

---

## Workflow Architecture

Schedule Trigger  
↓  
Google Sheets (Read Sales Data)  
↓  
Code Node (Calculate KPIs)  
↓  
Gmail (Send Email Report)

---

## Features

- Automated workflow execution using schedule triggers
- Data extraction from Google Sheets
- KPI calculation using JavaScript
- Automated email reporting
- No manual intervention required

---

## Technologies Used

- n8n
- Google Sheets API
- JavaScript
- Gmail API
- Workflow Automation

---

## Business Value

This workflow simulates a real-world **data automation pipeline** used in organizations for:

- Automated reporting
- KPI monitoring
- Data processing
- Reducing manual data analysis work

---

## Future Improvements

- Add Power BI dashboard integration
- Generate weekly sales insights
- Integrate Slack notifications
- Implement anomaly detection
