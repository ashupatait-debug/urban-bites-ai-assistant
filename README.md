# Urban Bites Smart Assistant

**AI-powered restaurant customer support and table reservation request automation built with n8n.**

## Project Overview

Urban Bites Smart Assistant is a demonstration AI agent designed for a restaurant in Nashik, India. It handles customer enquiries, provides menu information, collects table reservation requests, stores booking details in Google Sheets, and sends acknowledgment emails through Gmail with customer consent.

## Key Features

- Conversational customer support in professional English
- Restaurant menu, pricing and opening-hours information
- Collection and validation of reservation details
- Duplicate booking request checks using email, date and time
- Automated booking IDs and timestamps
- Google Sheets integration for booking and enquiry records
- Consent-based Gmail acknowledgment emails
- Error-handling instructions and human confirmation of reservations

## Technology Stack

| Technology | Purpose |
| --- | --- |
| n8n | AI agent orchestration and chat interface |
| Google Gemini 3.1 Flash-Lite | Conversational AI model |
| Google Sheets | Configuration and booking records |
| Gmail | Automated acknowledgment emails |
| JSON | Exported agent configuration |

## How It Works

1. A customer starts a conversation through n8n Chat.
2. The AI assistant identifies the enquiry or reservation request.
3. For reservations, it collects the customer's name, phone, email, date, time, guest count and email consent.
4. It checks booking rules when needed and searches for duplicate requests.
5. A new request is recorded in Google Sheets with a booking ID and `Pending Confirmation` status.
6. If the customer consents, Gmail sends an acknowledgment after the request is successfully saved.
7. Restaurant staff review the request and confirm availability separately.

## Agent Tools

| Tool | Function |
| --- | --- |
| `read_config` | Reads restaurant booking rules |
| `read_bookings` | Checks existing booking records |
| `save_booking_request` | Stores reservation requests and enquiries |
| `send_booking_acknowledgment` | Sends booking acknowledgment emails |

## Google Sheets Structure

- **Config:** Restaurant booking rules, including opening and last booking times.
- **Bookings:** `booking_id`, `type`, `name`, `phone`, `email`, `date`, `time`, `guests`, `status`, `message`, `created_at`.

## Setup

1. Use an n8n environment that supports the exported AI assistant configuration.
2. Load or recreate the assistant from the supplied JSON configuration using the supported import or setup options in your environment.
3. Configure Google Gemini, Google Sheets and Gmail credentials.
4. Create your own Config and Bookings sheets and update the document and sheet references.
5. Enable n8n Chat and test using fictional customer details and an authorized test email address.

The export is an AI assistant configuration, not a standard n8n workflow export. Import compatibility depends on the n8n environment.

## Business Value

- Reduces repetitive customer support tasks
- Centralizes reservation requests and enquiries
- Helps reduce duplicate records
- Streamlines customer communication and staff follow-up

## Project Status and Limitations

This is a portfolio demonstration project. The agent is designed to collect reservation requests, not verify real-time table availability or confirm reservations. Final confirmation remains with restaurant staff. Delivery information is not currently supported. Production deployment would require additional testing, privacy controls and access management.

## Security and Privacy

Before publishing the JSON, remove private spreadsheet references, credential identifiers and any sensitive information. Use your own credentials when configuring the assistant. Never publish real customer records or API keys.

---

**Project Category:** AI Agents | Restaurant Automation | Customer Support | n8n
