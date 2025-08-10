WhatsApp-Driven Google Drive Assistant (n8n Workflow)
📌 Overview
This project provides an n8n automation workflow that listens to WhatsApp messages and performs Google Drive operations—including listing files, deleting, moving, and summarising documents—directly from your chat.

The workflow uses Twilio WhatsApp API (or WhatsApp Cloud API) for inbound commands, integrates with Google Drive via OAuth2, and leverages OpenAI GPT-4o (or Claude) for AI-powered document summarisation.

🎯 Features
WhatsApp Command Interface

Send commands from WhatsApp to control Google Drive.

Supported commands:

LIST /FolderName → List files in a folder.

<img width="1125" height="850" alt="Screenshot 2025-08-10 140243" src="https://github.com/user-attachments/assets/e8c6f394-8d5f-44e8-b0fe-852649d30a6e" />


DELETE /FolderName/file.pdf → Delete a file (with confirmation).

MOVE /FolderName/file.pdf /TargetFolder → Move a file to another folder.

SUMMARY /FolderName → Get bullet-point summaries of all documents in a folder.

<img width="1194" height="853" alt="Screenshot 2025-08-10 140313" src="https://github.com/user-attachments/assets/716cb427-8352-4dd0-a9d5-a9517309a6c1" />


Google Drive Integration

Secure OAuth2 authentication.

MIME-type aware reading for PDF, DOCX, TXT.

AI Summarisation

<img width="1125" height="793" alt="Screenshot 2025-08-10 140435" src="https://github.com/user-attachments/assets/c12d85da-81cb-4b0f-8d8d-f76d1aedb8f9" />


Uses OpenAI GPT-4o or Claude to summarise documents into concise, digestible bullet points.

Safety & Logging

Prevents accidental mass deletion with a confirmation keyword.

Maintains an audit log in a Google Spreadsheet.

🛠 Requirements
n8n (self-hosted or cloud)

Docker for deployment

Twilio WhatsApp Sandbox or WhatsApp Cloud API

Google Drive API with OAuth2 credentials

OpenAI or Claude API key
