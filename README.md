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

<!-- Add Agent 1 workflow screenshot here -->

![Agent 1 - Marketing Idea & Campaign Agent](<img width="1418" height="381" alt="image" src="https://github.com/user-attachments/assets/da5ea5a5-beb0-4e27-adc9-5c97f3ce8757" />
)

#### Workflow Summary

- Reads company and brand configuration from **Google Sheets**.
- Processes each company individually using the **Loop Over Companies** workflow.
- Retrieves and prepares company-specific marketing data.
- Uses **Anthropic Claude** to generate marketing ideas and campaign concepts.
- Processes the generated structured output.
- Saves the final marketing ideas to **Google Sheets**.
- Continues processing until all configured companies are completed.
