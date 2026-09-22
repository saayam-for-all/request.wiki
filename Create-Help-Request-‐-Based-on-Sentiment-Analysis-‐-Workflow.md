# Description

Define and implement the end-to-end workflow for handling new Help Requests, from submission through sentiment-based triage, volunteer matching, and (where needed) emergency escalation.

# Background

When a user submits a new Help Request, the request is first run through sentiment analysis to classify it as a "Good Request" or "Bad Request." Good Requests proceed into the normal matching/fulfillment workflow. Bad Requests are tracked, and repeated or severe bad-faith requests trigger escalation — either removing the user or alerting local emergency services when the request suggests a beneficiary may be in danger.

# Workflow
1. Submission — User creates a new Help Request via UI.
2. Sentiment Analysis — The request is scored and returns one of four values:
* 0 → Insert into Good Requests table → kick off a new fulfillment workflow (Step Functions).
* 1 → Insert into Bad Requests table → check attempt count for this user:
   1. 1st attempt → return to user with feedback.
   2. 2nd attempt → remove user from the community.
* 2 or 3 → Insert into Bad Requests table → alert local emergency system with beneficiary details (location, address, profile).
3. Volunteer Matching (Good Requests only) — Route to the matching service:
* Remote → Volunteer microservice (skill-set match against volunteer pool).
* In-Person → Geo-Spatial microservice (skill-set match + profile match: age, gender, language).