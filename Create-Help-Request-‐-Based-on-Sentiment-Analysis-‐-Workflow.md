# Description

The Help Request workflow governs how a submitted request moves from initial creation to either becoming an active, volunteer-matched task or being filtered out as spam/abuse/risk. It's the entry point into Saayam For All's core matching system, and it's built around a single automated decision point — sentiment analysis — that classifies every incoming request and routes it accordingly.

# Background

When a user submits a new Help Request, the request is first run through sentiment analysis to classify it as a "Good Request" or "Bad Request." Good Requests proceed into the normal matching/fulfillment workflow. Bad Requests are tracked, and repeated or severe bad-faith requests trigger escalation — either removing the user or alerting local emergency services when the request suggests a beneficiary may be in danger.

# Workflow
## 1. Submission
A user creates a new Help Request through the UI, providing details such as category (e.g. "clothes"), a description of the need, and beneficiary information (location, profile).

## 2. Sentiment Analysis (triage gate)
| Score | Classification | Action |
|---|---|---|
| **0** | Good Request | Insert into `Good Requests` table → start Step Function fulfillment workflow |
| **1** | Bad Request (low severity) | Insert into `Bad Requests` table → check user's attempt count |
| **2** | Bad Request (high severity) | Insert into `Bad Requests` table → alert local emergency system |
| **3** | Bad Request (high severity) | Insert into `Bad Requests` table → alert local emergency system |

</div>
<p dir="ltr"><strong>Score 1 detail — attempt-based escalation:</strong></p>
<ul dir="ltr">
<li>1st attempt → request is returned to the user</li>
<li>2nd attempt → user is removed from the community</li>
</ul>
<p dir="ltr"><strong>Score 2/3 detail — emergency escalation:</strong></p>
<ul dir="ltr">
<li>The local emergency system is alerted with the beneficiary's location, address, and profile — the working assumption is that these scores indicate possible danger to the beneficiary, not just a bad-faith request.</li></ul><!--EndFragment-->
</body>
</html>

3. Fulfillment (Good Requests only)

Once a request is classified as Good and the Step Function workflow starts, it's routed to a matching service based on whether help is needed remotely or in person:

Remote → Volunteer microservice → matches on skill set
In-Person → Geo-Spatial microservice → matches on skill set + profile (age, gender, language)


# Workflow Diagram:

stateDiagram-v2
    [*] --> Submitted: User creates Help Request
    Submitted --> SentimentAnalysis

    SentimentAnalysis --> GoodRequest: score = 0
    SentimentAnalysis --> BadRequest: score = 1
    SentimentAnalysis --> BadRequest: score = 2 or 3

    GoodRequest --> WorkflowStarted: Insert into Good Requests table\nStart Step Function workflow
    WorkflowStarted --> MatchVolunteer

    state MatchVolunteer {
        [*] --> Remote: In-person = false
        [*] --> InPerson: In-person = true
        Remote: Volunteer microservice\n(skill-set match)
        InPerson: Geo-Spatial microservice\n(skill-set + profile match:\nage, gender, language)
    }
    MatchVolunteer --> [*]

    BadRequest --> CheckSeverity: Insert into Bad Requests table

    CheckSeverity --> CheckAttempts: score = 1
    CheckAttempts --> ReturnToUser: 1st attempt
    CheckAttempts --> RemoveUser: 2nd attempt
    ReturnToUser --> [*]
    RemoveUser --> [*]

    CheckSeverity --> EmergencyAlert: score = 2 or 3
    EmergencyAlert --> [*]: Alert local emergency system\nwith beneficiary details