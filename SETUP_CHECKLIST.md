# Setup Checklist

## Foundation

- [ ] Choose CRM/database: Airtable, Google Sheets, Baserow, or PostgreSQL.
- [ ] Create core tables from `schemas/crm-schema.md`.
- [ ] Add team members and owner fields.
- [ ] Define priority Tier-2/Tier-3 cities.
- [ ] Define top subjects and grades for private tutor acquisition.

## WhatsApp

- [ ] Select WhatsApp Business API provider.
- [ ] Configure incoming message webhook.
- [ ] Configure outbound message API.
- [ ] Add opt-out handling.
- [ ] Submit required templates from `schemas/whatsapp-templates.md`.
- [ ] Create team alert group for escalations.

## AI Agents

- [ ] Add prompts from `agents/`.
- [ ] Enforce JSON output validation.
- [ ] Add approval gates for sensitive actions.
- [ ] Log all agent decisions in CRM.
- [ ] Add fallback message when AI confidence is low.

## Workflows

- [ ] Implement lead capture.
- [ ] Implement tutor onboarding.
- [ ] Implement sales follow-up.
- [ ] Implement support.
- [ ] Implement student matching.
- [ ] Implement analytics.
- [ ] Implement marketing content drafts.
- [ ] Implement product intelligence.

## Dashboards

- [ ] Daily operating dashboard.
- [ ] Weekly founder dashboard.
- [ ] City supply/demand dashboard.
- [ ] Tutor onboarding dashboard.
- [ ] Matching performance dashboard.
- [ ] Support SLA dashboard.

## Launch Tests

- [ ] New tutor WhatsApp message creates lead.
- [ ] Tutor onboarding collects required profile fields.
- [ ] Incomplete tutor gets follow-up.
- [ ] Tutor approval creates task.
- [ ] Parent requirement creates match request.
- [ ] Matching recommends available tutors only.
- [ ] Support issue creates ticket.
- [ ] Refund request escalates to human.
- [ ] Daily report is generated.
- [ ] Public marketing draft requires approval.

