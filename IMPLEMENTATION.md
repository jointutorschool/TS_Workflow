# Implementation Guide

This guide turns the TutorSchool Agentic OS into working automations.

## Recommended First Implementation

Use this setup if you want speed without heavy engineering:

- WhatsApp Business API provider: WATI, Interakt, AiSensy, Gupshup, or Meta Cloud API
- Workflow engine: n8n
- CRM: Airtable or Google Sheets first, PostgreSQL later
- AI endpoint: OpenAI-compatible chat completion with JSON output
- Dashboard: Looker Studio, Airtable Interface, or Metabase

## Architecture

```text
Website forms
WhatsApp Business
Payment events
Manual imports
     |
     v
Webhook / n8n trigger
     |
     v
Lead Capture Agent
     |
     +--> Tutor Onboarding
     +--> Student Requirement Intake
     +--> Sales Follow-Up
     +--> Support
     +--> Analytics
     |
     v
CRM / Database
     |
     v
Daily reports, dashboards, approval tasks
```

## Step 1: Create the CRM

Create the tables listed in `schemas/crm-schema.md`.

Minimum launch tables:

- `leads`
- `tutors`
- `match_requests`
- `matches`
- `support_tickets`
- `tasks`

Add these mandatory fields to every table:

- `created_at`
- `updated_at`
- `owner`
- `source`
- `status`

## Step 2: Connect WhatsApp

Configure webhooks for:

- Incoming messages
- Message delivery status
- Template message sends
- Button replies, if supported

For each incoming WhatsApp message:

1. Normalize phone number.
2. Find or create lead by phone.
3. Save message to `conversations`.
4. Call the Lead Capture Agent or Support Agent depending on intent.
5. Send approved response template.
6. Update `next_follow_up_at`.

## Step 3: Implement the Lead Router

Routing logic:

```text
if lead_type = tutor:
  run tutor onboarding
elif lead_type in parent, student:
  run student matching intake
elif lead_type in school, institute:
  assign B2B sales owner
else:
  ask clarifying question
```

## Step 4: Implement Human Approval Inbox

Create a `tasks` table with:

| Field | Type |
| --- | --- |
| task_id | string |
| task_type | approval, follow_up, review, escalation |
| title | string |
| description | string |
| related_record_type | string |
| related_record_id | string |
| owner | string |
| priority | low, medium, high, urgent |
| status | open, approved, rejected, done |
| due_at | datetime |

Approval tasks are required for:

- Tutor activation
- Tutor rejection
- Discounts
- Refunds
- New public marketing content
- Partnership proposals
- Pricing changes
- Account suspension

## Step 5: Build n8n Workflows

Create one workflow per file in `workflows/`:

1. `01-lead-capture.json`
2. `02-tutor-onboarding.json`
3. `03-student-matching.json`
4. `04-sales-follow-up.json`
5. `05-marketing-content.json`
6. `06-support.json`
7. `07-product-intelligence.json`
8. `08-analytics.json`

Each n8n workflow should use this node pattern:

```text
Trigger
  -> Fetch CRM record
  -> AI Agent node with matching prompt
  -> Parse JSON
  -> Validate required fields
  -> Update CRM
  -> Send WhatsApp or create task
  -> Log analytics event
```

## Step 6: Configure AI Calls

Use the matching prompt from `agents/`.

Required model behavior:

- Return JSON only.
- Do not invent missing facts.
- Set `approval_required: true` when a sensitive action is requested.
- Include `next_action`.
- Include risk flags.

## Step 7: Launch Order

Launch in this order:

1. Lead capture
2. Tutor onboarding
3. Sales follow-up
4. Support
5. Student matching
6. Analytics
7. Marketing content
8. Product intelligence

## Team Assignment for 4 People

| Role | Ownership |
| --- | --- |
| Founder/CEO | Approvals, weekly dashboard, partnerships, pricing |
| Growth/Sales | Cold outreach, lead follow-up, parent/student conversion |
| Tutor Ops | Tutor onboarding, verification, quality, supply gaps |
| Product/Tech/Ops | Workflows, dashboards, product feedback, support automation |

## Minimum Daily Operating Rhythm

9:00 AM:

- Analytics Agent sends daily report.
- Team reviews hot follow-ups, new tutor leads, supply gaps, support escalations.

11:00 AM - 5:00 PM:

- Agents execute follow-ups and onboarding.
- Humans clear approval inbox.

6:00 PM:

- Support Agent reports unresolved issues.
- Sales Follow-Up Agent reports pending trial/payment actions.

Monday:

- Weekly founder dashboard.
- Marketing Agent proposes city/subject campaigns.
- Product Intelligence Agent proposes top product fixes.

