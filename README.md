# Multi-Company AI Marketing Agent Platform

## Overview

The **Multi-Company AI Marketing Agent Platform** is a scalable, AI-powered marketing automation system designed to manage marketing operations for multiple companies through specialized AI agents.

The platform follows a **company-aware AI agent architecture**, where each agent has a clearly defined role while accessing only the memory, branding, services, target audience, messaging, marketing objectives, approved assets, and links associated with the company it is currently working for.

This architecture prevents **cross-company information contamination** and ensures that generated content, marketing assets, customer responses, and published communications remain aligned with the correct company's identity and marketing strategy.

The platform automates the complete marketing lifecycle — from **marketing idea and campaign generation to image/video creation, social media publishing, and customer communication** — through modular AI-powered workflows.

The system is designed to be **modular, reusable, and scalable**, allowing new companies, campaigns, products, offers, and marketing configurations to be added without rebuilding the core AI agents.

### Core Architecture Principle

> **Agent Role + Company ID + Company-Specific Memory + Approved Marketing Assets = Company-Correct Output**

The `company_id` is maintained throughout the workflow so that every stage knows which company the content belongs to and retrieves information only from the corresponding company-specific memory.

---

## Key Features

### 🤖 Multi-Agent AI Architecture

- Specialized AI agents for different marketing responsibilities.
- Each agent has a clearly defined role and workflow.
- Agents operate within a consistent company context.
- The architecture supports adding future AI agents without redesigning the entire system.

### 🏢 Multi-Company Support

- Supports multiple companies using the same core AI-agent architecture.
- Each company maintains its own marketing and communication context.
- Prevents information, branding, offers, and messaging from being mixed between companies.
- New companies can be added through configuration and company-specific memory.

### 🧠 Company-Specific Memory

Each company maintains its own information and marketing context, including:

- Brand identity
- Products and services
- Target audience
- Customer profiles
- Value propositions
- Offers
- Brand voice
- Marketing objectives
- Previous campaigns
- Successful content
- Approved messaging
- Company-specific rules
- Marketing links and contact information

### 🔐 Company Identity Preservation

- Maintains `company_id` throughout the complete content lifecycle.
- Ensures every AI agent works with the correct company context.
- Prevents cross-company branding and messaging contamination.
- Keeps company-specific offers, audiences, services, and communication styles separated.

## System Architecture

### Agent 1 — Marketing Idea & Campaign Agent

The **Marketing Idea & Campaign Agent** generates company-specific marketing ideas and campaign concepts using **Anthropic Claude** with company data and configuration stored in **Google Sheets**.

#### Workflow Architecture

```text
Brand Configuration
        ↓
Manual Trigger
        ↓
Read Brand Config
        ↓
Loop Over Companies
        ↓
Get Company Data
        ↓
Process Company Context
        ↓
Merge
        ↓
Anthropic Claude
        ↓
Structured Output Processing
        ↓
Save to Google Sheets
```

#### Workflow Screenshot

<img width="1418" height="381" alt="image" src="https://github.com/user-attachments/assets/31d48498-00b3-4959-887b-ec55a0dec89e" />



#### Workflow Summary

- Reads company and brand configuration from **Google Sheets**.
- Processes each company individually using the **Loop Over Companies** workflow.
- Retrieves and prepares company-specific marketing data.
- Uses **Anthropic Claude** to generate marketing ideas and campaign concepts.
- Processes the generated structured output.
- Saves the final marketing ideas to **Google Sheets**.
- Continues processing until all configured companies are completed.

### Agent 2 — Image Generation Agent

The **Image Generation Agent** creates company-specific marketing visuals based on approved campaign content, company information, and branding assets. It uses **Google Gemini** for AI image generation and applies the company's logo when required.

#### Workflow Architecture

```text
Google Sheets Trigger
        ↓
Pending Creative Check
        ↓
Get Company Profile
        ↓
Merge Company Context
        ↓
AI Creative Prompt
        ↓
Code Processing
        ↓
Google Gemini
        ↓
Generate AI Image
        ↓
Logo Asset Check
        ↓
Company Logo Processing
        ↓
Upload Image to Google Drive
        ↓
Extract Image URL
        ↓
Save Image Data
        ↓
Agent 4 — Multi-Platform Publishing
```

#### Workflow Screenshot

<img width="1638" height="497" alt="image" src="https://github.com/user-attachments/assets/d4eb1f95-a87e-4202-a00d-147b68c64133" />


#### Workflow Summary

- Triggers when new creative content is available in **Google Sheets**.
- Checks whether the campaign is pending creative generation.
- Retrieves the relevant **company profile and marketing context**.
- Prepares the creative input for image generation.
- Uses **Google Gemini** to generate the marketing image.
- Checks whether the company has an approved logo asset.
- Processes and applies the company logo when required.
- Uploads the generated image to **Google Drive**.
- Extracts the generated image URL.
- Stores the image information for the next stage.
- Passes the generated creative to **Agent 4 — Multi-Platform Publishing Agent**.

### Agent 3 — Video Generation Agent

The **Video Generation Agent** creates company-specific marketing videos from approved creative content and campaign context. It uses **Kling** for AI-powered video generation and manages the generation, status checking, and final video processing workflow.

#### Workflow Architecture

```text
Google Sheets Trigger
        ↓
Is Creative Ready?
        ↓
Get Company / Campaign Data
        ↓
Merge Company Context
        ↓
Generate Video Prompt
        ↓
Kling — Generate Video
        ↓
Store Task Information
        ↓
Wait & Poll Task Status
        ↓
Check Video Status
        ↓
Download Generated Video
        ↓
Save to Google Drive
        ↓
Extract Video URL
        ↓
Update Campaign Record
        ↓
Agent 4 — Multi-Platform Publishing
```

#### Workflow Screenshot

<img width="1552" height="445" alt="image" src="https://github.com/user-attachments/assets/f6a9fab5-ec04-4f26-aa8c-6645f7aabdc0" />


#### Workflow Summary

- Checks whether the campaign is ready for video creation.
- Retrieves the relevant company and campaign information.
- Prepares the video generation prompt.
- Uses **Kling** to generate the marketing video.
- Polls the video generation task until the video is ready.
- Downloads and stores the generated video in **Google Drive**.
- Extracts the final video URL.
- Updates the campaign record with the generated video information.
- Passes the completed video to **Agent 4** for multi-platform publishing.

---

### Agent 4 — Multi-Platform Publishing Agent

The **Multi-Platform Publishing Agent** publishes the generated marketing videos across multiple social media platforms using **Upload-Post**.

#### Publishing Architecture

```text
Generated Video
      ↓
Video URL
      ↓
Upload-Post
      ↓
┌────────────┬────────────┬────────────┐
↓            ↓            ↓            ↓
Facebook   TikTok      YouTube    Instagram
      ↓
      X
      ↓
  Pinterest
```

#### Publishing Summary

- Receives the completed video from **Agent 3**.
- Uses **Upload-Post** for multi-platform publishing.
- Publishes video content to supported social media platforms.
- Maintains the connection between the generated creative and its campaign record.

### Agent 5 — Multi-Tenant Media Response Agent

The **Multi-Tenant Media Response Agent** handles customer interactions received through **Instagram and Facebook**. It identifies the relevant company context, processes the incoming message, and generates company-specific responses using **Anthropic Claude**.

#### Workflow Architecture

```text
Instagram / Facebook Webhook
            ↓
      Message Processor
            ↓
   Page Directory Lookup
            ↓
   Company Profile Lookup
            ↓
       Build Context
            ↓
        AI Agent
            ↓
      Channel Router
       ↙          ↘
Instagram          Facebook
   ↓                  ↓
DM / Comment       DM / Comment
Response            Response
```

#### AI Agent Tools

```text
                 AI Agent
                    │
        ┌───────────┼───────────┐
        ↓           ↓           ↓
  Platform      Lead Capture  Website
   Memory          Tool       Fetch Tool
        │           │           │
        └───────────┼───────────┘
                    ↓
             Escalation Tool
                    ↓
          Appointment Scheduler
```

#### Workflow Screenshot

<img width="1326" height="462" alt="image" src="https://github.com/user-attachments/assets/5f6e78b2-4206-403f-8c3b-21cbd9f027cd" />


#### Workflow Summary

- Receives incoming messages through **Instagram and Facebook webhooks**.
- Identifies the relevant page and company profile.
- Builds company-specific context before processing the message.
- Uses **Anthropic Claude** as the AI model.
- Uses platform-specific memory and tools for response generation.
- Supports **lead capture, website information retrieval, escalation, and appointment scheduling**.
- Routes responses to the appropriate Instagram or Facebook channel.
- Supports both **DM responses and comment replies**.

### Agent 6 — Email Marketing Agent

The **Email Marketing Agent** generates and sends company-specific marketing emails using **Anthropic Claude**, with company information retrieved from **Google Sheets**.

#### Workflow Architecture

```text
Google Sheets Trigger
        ↓
Read Company Mail
        ↓
Merge Company Context
        ↓
Anthropic Claude
        ↓
Parse JSON
        ↓
Gmail Send Email
        ↓
Update Email Status
        ↓
Append to Email Campaign Sheet
```

#### Workflow Screenshot

<img width="955" height="217" alt="image" src="https://github.com/user-attachments/assets/2aa44d90-471c-496d-a28a-009d55509746" />


#### Workflow Summary

- Retrieves company email and marketing information from Google Sheets.
- Merges company-specific context with the email generation workflow.
- Uses **Anthropic Claude** to generate structured email content.
- Sends marketing emails through **Gmail**.
- Updates the email delivery status.
- Records campaign activity in Google Sheets.

---

### Agent 7 — AI Email Reply & Appointment Booking Agent

The **AI Email Reply & Appointment Booking Agent** handles incoming customer emails, generates company-specific responses, and supports automated appointment booking.

#### Workflow Architecture

```text
Gmail Trigger
      ↓
Detect Company from Email
      ↓
Get Email Response Memory
      ↓
Merge Company Context
      ↓
Anthropic Claude
      ↓
Parse JSON
      ↓
Decision / IF
   ↙       ↘
Booking   Normal Reply
   ↓          ↓
Google       Gmail
Calendar     Reply
   ↓          ↓
Confirmation  Response
   ↓          ↓
   └──────→ Update Google Sheets
```

#### Workflow Screenshot
<img width="936" height="217" alt="image" src="https://github.com/user-attachments/assets/77ed98d7-8d00-4af8-b4e3-e025af3fe31d" />


#### Workflow Summary

- Receives incoming emails through **Gmail**.
- Detects the associated company from the incoming message.
- Retrieves the company's email response memory.
- Uses **Anthropic Claude** to understand and process the email.
- Determines whether the request requires appointment booking or a normal response.
- Creates appointments through **Google Calendar** when required.
- Sends confirmation or email replies through **Gmail**.
- Records the interaction in **Google Sheets**.
