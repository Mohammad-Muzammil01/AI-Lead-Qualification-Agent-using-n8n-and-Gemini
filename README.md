# AI Lead Qualification Agent using n8n & Gemini

## Overview

This project is an AI-powered Lead Qualification Agent built using n8n, Google Gemini API, and JavaScript. It automatically receives customer inquiries through a webhook, analyzes the lead using AI, and returns structured business insights such as intent, service type, industry, location, and priority score.

## Features

- Capture leads through a webhook endpoint
- Analyze customer inquiries using Google Gemini AI
- Detect customer intent and service requirements
- Extract industry and location information
- Assign lead priority scores
- Return structured JSON output
- No custom backend required

## Tech Stack

- n8n
- Google Gemini API
- JavaScript
- REST APIs
- Webhooks

## Workflow

```text
Webhook
   ↓
HTTP Request (Gemini API)
   ↓
JavaScript Parser
   ↓
Structured Lead Analysis
```

## Sample Input

```json
{
  "name": "Mohammad Muzammil",
  "email": "example@gmail.com",
  "message": "I need a website for my clothing business in Dubai"
}
```

## Sample Output

```json
{
  "lead_analysis": {
    "intent": "request_service",
    "service_type": "website_development",
    "industry": "clothing_fashion",
    "location": "Dubai",
    "priority_score": 7
  }
}
```

## Project Architecture

```text
