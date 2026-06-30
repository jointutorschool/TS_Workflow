# CRM Schema

Implement these tables in PostgreSQL, Airtable, Baserow, or Google Sheets. PostgreSQL is recommended once workflows are stable.

## leads

| Field | Type | Notes |
| --- | --- | --- |
| lead_id | string | Unique ID |
| name | string |  |
| phone | string | Normalized Indian phone format |
| role | enum | tutor, parent, student, institute, school, partner, unknown |
| city | string |  |
| locality | string |  |
| source | string | Original source |
| latest_source | string | Latest touchpoint source |
| campaign_id | string | Nullable |
| language_preference | string |  |
| lead_score | number | 0-100 |
| stage | enum | new, qualified, onboarding, trial, payment, converted, nurture, unresponsive, lost |
| owner | string | Team member |
| next_action | string |  |
| next_follow_up_at | datetime |  |
| created_at | datetime |  |
| updated_at | datetime |  |

## tutors

| Field | Type | Notes |
| --- | --- | --- |
| tutor_id | string | Unique ID |
| lead_id | string | Foreign key |
| full_name | string |  |
| phone | string |  |
| city | string |  |
| locality | string |  |
| subjects | list |  |
| grades | list |  |
| boards | list | CBSE, ICSE, State, IB, etc. |
| teaching_mode | enum | home, online, both |
| languages | list |  |
| experience_years | number |  |
| hourly_fee | number | Nullable |
| monthly_fee | number | Nullable |
| availability | json |  |
| qualification | string |  |
| demo_video_url | string | Nullable |
| profile_photo_url | string | Nullable |
| verification_status | enum | not_started, pending, approved, rejected |
| profile_completeness | number | 0-100 |
| quality_score | number | 0-100 |
| marketplace_status | enum | draft, review, active, paused, rejected |
| created_at | datetime |  |
| updated_at | datetime |  |

## students

| Field | Type | Notes |
| --- | --- | --- |
| student_id | string | Unique ID |
| parent_id | string | Nullable |
| name | string |  |
| grade | string |  |
| board | string |  |
| city | string |  |
| locality | string |  |
| learning_goal | string |  |
| vygot_profile_id | string | Nullable |

## match_requests

| Field | Type | Notes |
| --- | --- | --- |
| match_request_id | string | Unique ID |
| lead_id | string | Parent/student lead |
| student_id | string | Nullable |
| subject | string |  |
| grade | string |  |
| board | string |  |
| city | string |  |
| locality | string |  |
| mode | enum | home, online, either |
| budget | number |  |
| preferred_language | string |  |
| availability | json |  |
| urgency | enum | low, medium, high |
| status | enum | open, shortlisted, trial_scheduled, converted, failed, closed |
| created_at | datetime |  |

## matches

| Field | Type | Notes |
| --- | --- | --- |
| match_id | string | Unique ID |
| match_request_id | string |  |
| tutor_id | string |  |
| match_score | number | 0-100 |
| fit_reason | string |  |
| status | enum | proposed, tutor_confirmed, sent_to_parent, trial_scheduled, accepted, rejected, failed |
| outcome_reason | string | Nullable |

## support_tickets

| Field | Type | Notes |
| --- | --- | --- |
| ticket_id | string | Unique ID |
| user_phone | string |  |
| user_role | enum | tutor, parent, student, institute, school |
| category | enum | payment, scheduling, profile, matching, class_quality, technical_issue, refund, account, other |
| priority | enum | low, medium, high, urgent |
| sentiment | enum | positive, neutral, negative, angry |
| status | enum | open, pending_customer, pending_internal, resolved, closed |
| owner | string |  |
| summary | string |  |
| resolution | string | Nullable |
| created_at | datetime |  |
| resolved_at | datetime | Nullable |

