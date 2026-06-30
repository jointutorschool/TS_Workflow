# TutorSchool Agentic Operating System

This package defines an automated operating system for TutorSchool, focused on private tutor acquisition in Tier-2 and Tier-3 India while supporting student demand, matching, follow-up, support, product feedback, and analytics.

## Business Context

TutorSchool is an AI-native education ecosystem owned by Egregore Education Pvt. Ltd. It combines a tutor marketplace with VYGOT, an AI Learning Intelligence Engine that profiles learner behavior, teacher style, learning signals, compatibility, and outcomes.

Current stage:

- Paying users
- Website, marketplace, payments, and dashboard already exist
- WhatsApp Business is the primary operating channel
- Cold outreach is the primary lead source
- Initial growth focus is private tutors in Tier-2 and Tier-3 India
- Team size is 4

## Operating Principle

Automate execution, keep humans on policy.

Agents can execute routine work end to end: capture leads, qualify, follow up, onboard, match, support, report, and recommend. Human approval remains required for business-sensitive actions such as discounts, public claims, pricing changes, partnerships, refunds, contract terms, tutor rejection, and major escalations.

## Core Agent System

1. Marketing Agent
   - Creates localized tutor acquisition campaigns.
   - Produces WhatsApp, Instagram, Facebook, and landing page copy.
   - Converts city, subject, and exam trends into weekly campaigns.

2. Lead Capture Agent
   - Captures tutor and student/parent leads from forms, WhatsApp, website, and manual imports.
   - Normalizes data into the CRM schema.
   - Scores source quality and intent.

3. Tutor Acquisition Agent
   - Qualifies tutors.
   - Runs onboarding sequence.
   - Collects profile, subjects, grades, location, pricing, demo video, ID, bank/payment details, and availability.

4. Sales Follow-Up Agent
   - Follows up with tutors, parents, and institutes.
   - Handles reminders, objections, demo scheduling, and payment nudges.

5. Matching Agent
   - Matches student demand to tutors using location, subject, grade, budget, mode, language, availability, experience, ratings, and VYGOT compatibility when available.

6. Support Agent
   - Resolves common support issues over WhatsApp.
   - Creates escalation tasks for payments, tutor quality, missed classes, refunds, and parent complaints.

7. Product Intelligence Agent
   - Converts support tickets, sales objections, tutor feedback, and student outcomes into product backlog items.
   - Flags repeated friction in onboarding, matching, payments, and dashboards.

8. Analytics Agent
   - Produces daily and weekly business dashboards.
   - Tracks acquisition, onboarding, activation, conversion, matching success, payment, retention, support SLA, and city-level growth.

## System of Record

Use one operational database or CRM as the source of truth. If the current stack does not have a CRM yet, start with Airtable, Google Sheets, Baserow, or PostgreSQL. The schemas in `schemas/` can be implemented in any of these.

Required core tables:

- `leads`
- `tutors`
- `students`
- `parents`
- `match_requests`
- `matches`
- `payments`
- `conversations`
- `support_tickets`
- `campaigns`
- `tasks`
- `analytics_events`

## Human Approval Rules

Agents may automatically:

- Send first-contact and follow-up WhatsApp messages from approved templates.
- Capture and enrich leads.
- Score leads.
- Assign tutor onboarding tasks.
- Recommend matches.
- Schedule calls or demos.
- Generate marketing content drafts.
- Create support tickets.
- Generate reports.
- Update CRM fields.

Agents must request approval before:

- Publishing public content not already template-approved.
- Changing pricing, discounts, commissions, or refunds.
- Rejecting or banning a tutor.
- Making legal, financial, or compliance commitments.
- Sending partnership proposals to schools/institutes.
- Spending on ads or changing budgets.
- Promising guaranteed outcomes.
- Escalating sensitive customer complaints externally.

## Recommended Stack

Minimum no-code stack:

- WhatsApp Business API provider: Interakt, WATI, AiSensy, Gupshup, or Meta Cloud API
- Workflow engine: n8n
- CRM/database: Airtable, Baserow, Google Sheets, or PostgreSQL
- Forms: website forms or Typeform/Tally
- Calendar: Google Calendar
- Email: Gmail/Google Workspace
- Analytics: Looker Studio, Metabase, or Airtable Interfaces
- AI: OpenAI-compatible LLM endpoint with structured JSON outputs

Engineering stack:

- Next.js website and dashboard
- Node.js/Express backend
- PostgreSQL source of truth
- Redis queue
- FastAPI AI services
- LangGraph for multi-agent orchestration
- Webhooks from WhatsApp, payments, website forms, and dashboard events

## Folder Guide

- `workflows/`: automation workflows that can be implemented in n8n, LangGraph, or backend jobs.
- `agents/`: system prompts and operating rules for each agent.
- `schemas/`: tables, fields, enums, and scoring rules.
- `dashboards/`: KPI definitions and reporting cadence.

## 30-Day Build Sequence

Week 1:

- Implement CRM schema.
- Connect WhatsApp inbound/outbound webhooks.
- Launch lead capture workflow.
- Launch tutor onboarding workflow.

Week 2:

- Add sales follow-up automation.
- Add support ticket automation.
- Add daily analytics report.

Week 3:

- Add student matching workflow.
- Add marketing content workflow.
- Add city and subject campaign planning.

Week 4:

- Add product intelligence workflow.
- Add weekly founder dashboard.
- Add approval inbox for sensitive actions.

