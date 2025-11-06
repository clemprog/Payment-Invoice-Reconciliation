# Payment-Invoice-Reconciliation

Problem: Businesses manually reconcile payments and invoices across systems. Solution: Matches incoming payments to invoices, updates CRM/finance records, sends client confirmations, and alerts finance teams. Nodes: Payment webhook, Function to match invoice, CRM update, SMTP email, Slack finance alert. Import File: 5_Payment_Reconciliation_Automation.json

How to Use

Import the workflow JSON into your n8n instance.

Add credentials for all nodes (Google, CRM, SMTP, Slack, etc.).

Configure triggers and sheet IDs/API keys.

Activate workflows and monitor via n8n dashboard.
