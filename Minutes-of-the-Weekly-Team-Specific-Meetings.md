# Welcome to the Request Microservices Wiki!  

**Purpose:**  
This page is designed to document weekly check-in updates where team members share what they worked on, what they are working on, and any blocks they’re facing, keeping everyone aligned, improving collaboration, and removing roadblocks to ensure smooth progress and project transparency.
---
## Table of Contents  
- Every Wednesday at 1 PM PST our request microservices meeting is scheduled.

<details>
<summary>Meeting - 12/16/2026</summary>

### Time

- 4:00–4:27 PM EST

### Project Manager

- Siddardth Pathipaka

### Attendees

- Siddardth Pathipaka, Gaurav, Suja Prabaharan, Dhara Deshpande, Kapil Hingu, Aditi Sahu, Kalpana Santhanam, Harsh Patel, Uddharsh Vasili, and Tejaswi Baggam.
- Attendance reflects speakers identified in the recording. Sumit Bhadouria and Shritej Vasal sent their regrets. Shashank Reddy was also absent.

#### **Progress**

- **Sentiment analysis and Create Help Request.** Gaurav completed the sentiment analysis API integration, incorporated Suja's create-request changes, and committed the latest code to the Request repository's sentiment analysis branch. He also walked Suja and Aditi through AWS deployment. Suja confirmed deployment, reported that local testing returned the expected responses, and notified Rashmi. Multiple-file uploads still require frontend changes.
- **Step Functions Part 1.** Dhara met with Sumit and Shritej to address their questions and directed them to Gaurav for sentiment analysis questions. She shared a guide for testing Step Functions locally and identified four legacy issues for closure. No implementation ETA was given. [Part 1 #93](https://github.com/saayam-for-all/request/issues/93) · [Step Functions #88](https://github.com/saayam-for-all/request/issues/88)
- **Step Functions Part 2.** Aditi completed her assigned work and the additional volunteer-matching changes. She planned to review the changes and raise a PR by December 17. Kapil received the handover from Pranay and reviewed the request status flow. He will decide whether to build on Pranay's PR. [Part 2 #94](https://github.com/saayam-for-all/request/issues/94) · [BA #88](https://github.com/saayam-for-all/ba/issues/88) · [PR #98](https://github.com/saayam-for-all/request/pull/98)
- **Step Functions Part 3.** Harsh completed the S7–S11 code locally and submitted the access form. He needs repository write access to push it for review. [Part 3 #95](https://github.com/saayam-for-all/request/issues/95)
- **Step Functions Part 4.** Tejaswi built the rating configuration service. Tejaswi and Uddharsh reported that their individual pieces were complete and were waiting for the group to coordinate integration. [Part 4 #96](https://github.com/saayam-for-all/request/issues/96)
- **MVP rate limiting.** Siddardth confirmed that Shashank is working on the issue. Progress and ETA are pending his update. [Request #103](https://github.com/saayam-for-all/request/issues/103)

#### **Challenges / Blockers**

- Lead volunteer assignment is the immediate MVP priority. The acceptance and implementation APIs depend on it for integration. [Step Functions #88](https://github.com/saayam-for-all/request/issues/88)
- Unmerged PRs in the Request repository are a major blocker to connecting the Step Functions workflow.
- Part 3 code review depends on Harsh receiving repository write access. Part 4 integration depends on coordinating the remaining contributors and reviewing the handoff from Part 3.

#### **Action Items**

- **Suja** will post the deployment and test results on the relevant GitHub issues.
- **Kapil** will prioritize task 6, lead volunteer assignment. He will use the task table and linked requirements in Request #88 to confirm scope, then decide whether to build on PR #98. **Kalpana** will coordinate with Kapil on moving several other tasks to available developers. [Step Functions #88](https://github.com/saayam-for-all/request/issues/88)
- **Aditi** will review and raise the Part 2 PR, targeting December 17. [Part 2 #94](https://github.com/saayam-for-all/request/issues/94)
- **Harsh** will send Siddardth his GitHub ID and access request details via WhatsApp. **Siddardth** will escalate the access request. Harsh will push S7–S11 once access is granted. [Part 3 #95](https://github.com/saayam-for-all/request/issues/95)
- **Tejaswi and Uddharsh** will coordinate with the Part 4 group, review the Part 3 handoff with Yaswanth Mullamuri (Venkat), and update Siddardth once the rating components are integrated. [Part 4 #96](https://github.com/saayam-for-all/request/issues/96)
- **Siddardth** will close the four superseded Step Functions issues and find someone to help review the unmerged Request PRs. [#77](https://github.com/saayam-for-all/request/issues/77) · [#78](https://github.com/saayam-for-all/request/issues/78) · [#79](https://github.com/saayam-for-all/request/issues/79) · [#80](https://github.com/saayam-for-all/request/issues/80)
- **Siddardth** will ask **Shashank** for a rate-limiting status update on GitHub and in the team group. **Shashank** should pull Gaurav's sentiment analysis branch changes before continuing related integration work. [Request #103](https://github.com/saayam-for-all/request/issues/103)
- **Siddardth** will confirm Monday timesheet requirements for the holiday break with HR and report back to Gaurav.

#### **Holiday Break**

- The next standup is expected the week of January 4, 2027. During the break, the team will use the group chat to keep priority MVP work moving. Gaurav can answer sentiment analysis questions. Yaswanth Mullamuri, Aditi, and Dhara can help with Step Functions questions.

#### **Post-meeting update · December 17**

- Kalpana confirmed that Kapil should focus on task 6 and assigned task 5 to Pranav Bhale. Pranshu is waiting on task 6. [GitHub update](https://github.com/saayam-for-all/request/issues/88#issuecomment-7819630583)

</details>

<details>
<summary>Meeting - 11/25/2026</summary>

### Time:
- 1:00 pm - 1:20 pm PST

### Project Manager's:
- Siddardth Pathipaka

### Attendees:
- Siddardth Pathipaka, Yaswanth Mullamuri (Venkat), Pranay Beela, Pradnya Mandale, Sumit Bhadouria, Shritej Vasal, Tejaswi Baggam, Shashank Reddy, and Kapil Hingu.

> **Note:** Attendance is based on people who spoke in the transcript. Several team members were absent around the Thanksgiving break; no update was given for their assigned work.

#### **Progress:**
- **[Issue #95 — Part 3](https://github.com/saayam-for-all/request/issues/95), Yaswanth Mullamuri / Harsh Patel:** Yaswanth and Harsh split the OTP-verification work. Yaswanth has started the OTP-generation half and gave a tentative maximum of two weeks for *his code* (approximately December 9). Harsh's ETA and the integration timeline for both halves are not yet confirmed. Yaswanth plans to raise PRs as parts are completed.
- **[Issue #94 — Part 2](https://github.com/saayam-for-all/request/issues/94), Pranay Beela / Pradnya Mandale / Aditi Sahu:** Pranay has not progressed this week because of interview preparation and expects to resume next week. Pradnya started her portion the day before the meeting and needs to resolve questions with Aditi before continuing. The team said its work was divided, but the split has not yet been recorded on the issue.
- **[Issue #93 — Part 1](https://github.com/saayam-for-all/request/issues/93), Sumit Bhadouria / Shritej Vasal:** Sumit and Shritej prepared a document of technical questions about the workflow and existing database. They need an agreed written description of the flow and what is already implemented versus what Part 1 must build. Sumit had limited implementation time because of interviews and assessments; Shritej is also reviewing the database and workflow. Neither gave an implementation ETA.
- **[Issue #96 — Part 4](https://github.com/saayam-for-all/request/issues/96), Tejaswi Baggam:** Tejaswi reported that she built her notification component and shared an update in the group. The remaining pieces need coordination with the other developers. She said Kush was handling database status; the current GitHub assignment should be reconciled with the team before recording that as settled ownership.
- **[Request #17](https://github.com/saayam-for-all/request/issues/17) / [BA #62](https://github.com/saayam-for-all/ba/issues/62), Shashank Reddy:** Shashank simplified the comments API route structure as Rashmi requested and sent the revised endpoints to her. Rashmi plans to test them in Postman and report whether they work end to end. Shashank also contacted Chetan on the BA side. BA contact continuity should be confirmed; Shashank heard secondhand that Mayur left.
- **[Issue #103 — Help Request rate limits](https://github.com/saayam-for-all/request/issues/103), Gaurav / Shashank:** Siddardth assigned Shashank alongside Gaurav to review the newly created issue, agree on the scope and work split, and continue it if Gaurav becomes unavailable. No development update or ETA was given.
- **Kapil Hingu:** Reported that onboarding and setup are complete and requested a new task. The [Getting Started issue #37](https://github.com/saayam-for-all/request/issues/37) is closed; Siddardth will assign his next issue.

#### **Challenges/Blockers:**
- Part 1 lacks an agreed workflow and database specification; Sumit and Shritej need answers from Rao and Rashmi to distinguish existing work from required implementation.
- Part 2 progress is limited by Pranay's availability and Pradnya's unanswered questions for Aditi.
- Part 3 has no ETA for Harsh's half or the combined integration; Yaswanth's two-week estimate applies only to his half.
- Part 4 still needs a coordinated integration plan and confirmation of database-status ownership.
- Comments API frontend/end-to-end completion is not confirmed until Rashmi finishes the revised endpoint tests and QA follows.

#### **Action Items:**
- **Yaswanth / Harsh:** Post the Part 3 split and individual progress to Issue #95. Harsh to provide his ETA; both to confirm the integration plan.
- **Pranay / Pradnya / Aditi:** Record the Part 2 task split on Issue #94. Pradnya to connect with Aditi about her questions; Pranay to report when work resumes.
- **Sumit / Shritej:** Post their consolidated Part 1 questions in the team group, tagging Rao and Rashmi; seek an agreed written workflow and database baseline. Sumit may join Rao's scrum early next week if questions remain. Record the blocker and progress on Issue #93.
- **Tejaswi and Part 4 team:** Post the completed notification-component work on Issue #96, meet to integrate the remaining pieces, and confirm who owns the database-status work.
- **Shashank:** Post the revised comments API status on Request #17, tagging Kalpana; follow up with Rashmi on Postman results and coordinate BA #62 communication with Chetan. Review Issue #103 with Gaurav, document ownership and scope, and post an update before starting implementation.
- **Gaurav / Shashank:** Agree on the Issue #103 work split and continuity plan.
- **Siddardth:** Assign Kapil a new issue. Update Dhara's SAP portal details after HR confirms the required information.

---

### Team Communication
1. Developers will record task splits, progress, blockers, and PR links on their GitHub issues so the team can see the current state without relying on meeting chat.
2. Open Part 1 architecture and database questions should be raised directly with Rao and Rashmi in the team group; answers should be reflected back on Issue #93.

</details>

<details>
<summary>Meeting - 11/11/2026</summary>

### Time:
- 3:00 PM CST

### Project Manager's:
- Siddardth Pathipaka

### Attendees:
- Siddardth Pathipaka, Dhara Deshpande, Gaurav Bharat Jethwani, Shashank Reddy, Sumit Singh Bhadouria, Shritej Vasal, Yaswanth Mullamuri, Harsh Patel, Pranay Beela, Pradnya Mandale, Aditi Sahu, Tejaswi Baggam, Uddharsh, Gayatri Munukutla, and Kapil.

> **Note:** Suja Prabaharan, Kush Ahir, Harish Balaji, Krishna Sharma, and Yashwanth Kumar Chundru did not provide live updates. Yashwanth Kumar Chundru has accepted a job and is leaving the organization; his final working date is being confirmed.

#### **Progress:**
- **Leadership transition** - Gaurav accepted temporary responsibility for Yashwanth's Request-team handoff while Siddardth discusses a permanent team lead with Rao and Rashmi. Gaurav also expects to leave in approximately six weeks after starting a new job.
- **Gaurav Bharat Jethwani** - Will take over Yashwanth's Create Help Request work, sentiment-analysis integration with Vighnesh, Suja's pending deployment, and review of the API inventory for missing Request issues. Siddardth will arrange a detailed handoff call with Yashwanth. Target: complete the inherited work within one to two weeks.
- **Shashank Reddy** - BA #62 APIs are working in Rashmi's testing. Rashmi requested simpler endpoint and route structures. Shashank is implementing the changes and will notify Mayuri and the BA lead after completion.
- **Dhara Deshpande** - Reviewed the reports after returning from travel. She requested one day to decide whether and how the API/Lambda inventory should continue. No additional Step Functions issues will be created meanwhile. Dhara also requested a Yashwanth demo covering his completed workflow work.
- **Issue #93 - Part 1** - Sumit and Shritej reviewed the state diagram, documentation, Docker setup, and related work. They identified unresolved questions around flagged/fraud-request storage, table ownership, referral codes, severity scores, SQL migration versions, the correct PR baseline, and how the workflow should begin. Sumit prepared a document and will post the consolidated questions in the group, tagging Rao, Rashmi, and Dhara.
- **Issue #94 - Part 2** - Pranay, Pradnya, and Aditi reviewed the issue and divided the work. Implementation has not started. The team must define the Part 2 output contract required by Part 3.
- **Issue #95 - Part 3** - Yaswanth Mullamuri and Harsh reviewed the OTP-verification workflow. They are blocked until Part 2 confirms the volunteer-accepted state and output payload. The business requirement for the OTP retry count is still unconfirmed.
- **Issue #96 - Part 4** - Tejaswi reviewed the issue and contacted the team. Harish was expected to be available Friday for a planning call. Uddharsh completed Getting Started #37 and was assigned to #96 in place of unavailable Kush.
- **Aditi Sahu** - Ready to start #94 but remains blocked on AWS access despite multiple requests. Siddardth will share an escalation contact.
- **Gayatri Munukutla** - GitHub access was granted. She was assigned Getting Started Issue #37.
- **Kapil** - New volunteer. Supervisor details were submitted. Kapil will request GitHub access and begin #37 after access is granted.

#### **Challenges/Blockers:**
- Yashwanth's Create Help Request work, database changes, deployment knowledge, and sentiment-analysis context require a formal handoff before he leaves.
- A permanent Request technical lead is not yet selected. Gaurav's interim coverage is time-limited because he will also be leaving.
- Part 1 cannot implement confidently until storage, schema, migration, severity-score, and baseline-branch questions are answered.
- Part 3 depends on the input/output contract from Part 2.
- The OTP retry requirement is not confirmed by the business team.
- Aditi's AWS access is still pending.
- BA #21 status was requested by the BA lead but no new developer update was provided during the call.
- Suja's changes still require deployment as part of the Yashwanth-to-Gaurav handoff.

#### **Action Items:**
- **Siddardth**: Schedule Yashwanth's handoff and demo with Gaurav and the Step Functions team; confirm Yashwanth's final working date.
- **Siddardth / Rao / Rashmi**: Select a permanent Request team lead before Gaurav's departure.
- **Gaurav**: Take over Create Help Request, sentiment-analysis integration, Suja's deployment, and the API-gap review after the handoff; target completion in one to two weeks.
- **Shashank**: Simplify BA #62 endpoints as requested by Rashmi and update Mayuri/BA lead after completion.
- **Dhara**: Decide the inventory approach and confirm the OTP retry requirement or identify the correct business owner.
- **Sumit / Shritej**: Post the Part 1 technical questions in the group and tag Rao, Rashmi, and Dhara.
- **Pranay / Pradnya / Aditi**: Define and share the Part 2 output contract with Yaswanth Mullamuri and Harsh so Part 3 can proceed.
- **Yaswanth Mullamuri**: Post the Part 2-to-Part 3 contract question in the group.
- **Aditi / Siddardth**: Escalate the outstanding AWS access request and target resolution within one to two days.
- **Tejaswi / Harish / Uddharsh**: Meet, divide Issue #96, and begin implementation.
- **Gayatri**: Complete Getting Started Issue #37 and notify Siddardth.
- **Kapil**: Submit the GitHub access request; Siddardth will assign #37 after access is granted.
- **Siddardth**: Provide the updated team-lead contact for the SEVP portal after the new lead is confirmed.

---

### Decisions
1. Gaurav will provide temporary Request-team technical coverage during Yashwanth's departure handoff; this is not the permanent lead appointment.
2. Each of Issues #93-#96 will be implemented as its own child state machine. The four child workflows will later be connected through a parent state machine.
3. No additional Step Functions issues will be created until Dhara decides the inventory approach.
4. Part 2 must define its output contract before Part 3 OTP implementation can proceed.
5. Three OTP retries were discussed as a possible default, but the final requirement remains pending business confirmation.

</details>

<details>
<summary>Meeting - 11/04/2026</summary>

### Time:
- 3:00 PM – 3:21 PM CST

### Project Manager's:
- Siddardth Pathipaka

### Attendees:
- Siddardth Pathipaka, Gaurav Bharat Jethwani, Shashank Reddy, Suja Prabaharan, Shritej Vasal, Harsh Patel, Harish Balaji, Aditi Sahu, Sumit Singh Bhadouria, Yaswanth Mullamuri (Venkat), Pranay Beela, Pradnya Mandale, Gayatri Munukutla, and Tejaswi Baggam.

> **Note:** Dhara Deshpande was unavailable and is expected to return Thursday. Kush Ahir was assigned work but did not attend the call.

#### **Progress:**
- **Gaurav Bharat Jethwani** - Continued the Request API inventory sheet. He will coordinate with Vighnesh Sridhar and Yashwanth Kumar Chundru on sentiment-analysis integration. New core Request issues will be created after gaps are identified from the inventory.
- **Shashank Reddy** - Delivered the BA #62 comments APIs to Rashmi. Postman testing exposed errors; Shashank is working with Rashmi and is close to resolving them. After validation, he will notify both Rashmi and Mayur.
- **Suja Prabaharan** - Completed the Issue #53 response-body changes and merged them into Yashwanth's branch. Deployment is pending while Yashwanth works on the Create Request API. After deployment, Suja will test the API and inform Rashmi for frontend integration.
- **Shritej Vasal, Harsh Patel, and Harish Balaji** - Completed Getting Started Issue #37 and moved to Step Functions implementation work.
- **Aditi Sahu** - Raised the README PR and shared it with Yashwanth for review. She is now assigned to Step Functions Issue #94.
- **Step Functions #93** - **Part 1: Request Submission to Created State Workflow Implementation** — Sumit Singh Bhadouria, Shritej Vasal, and Krishna Sharma.
- **Step Functions #94** - **Part 2: Request Created State to MatchingVolunteer Workflow Implementation** — Pranay Beela, Pradnya Mandale, and Aditi Sahu.
- **Step Functions #95** - **Part 3: Volunteer Matched to InProgress (OTP Verification) Workflow Implementation** — Yaswanth Mullamuri and Harsh Patel.
- **Step Functions #96** - **Part 4: InProgress to Resolved and Rating States Workflow Implementation** — Harish Balaji, Kush Ahir, and Tejaswi Baggam.
- **Gayatri Munukutla** - Ready to begin onboarding but is still waiting for GitHub access.

#### **Challenges/Blockers:**
- Issue #53 cannot be tested or handed to the frontend until the merged changes are deployed to AWS.
- BA #62 still has Postman errors that must be resolved and revalidated with Rashmi.
- Gayatri's GitHub access request from the prior week has not been completed.
- No additional core Request issues are ready for assignment until the API inventory identifies missing work and new issues are created.
- Dhara's Step Functions inventory plan remains pending until her return on Thursday.

#### **Action Items:**
- **Gaurav**: Contact Vighnesh and coordinate with Yashwanth on sentiment-analysis integration; complete the Request API gap inventory.
- **Shashank**: Resolve the BA #62 Postman errors with Rashmi, confirm the APIs work, and notify Mayur for BA validation.
- **Yashwanth / Suja**: Deploy the merged Issue #53 changes; Suja will test afterward and inform Rashmi.
- **Siddardth**: Follow up with Yashwanth on Issue #53 deployment. If Yashwanth is unavailable, coordinate deployment support with Gaurav.
- **Step Functions teams**: Review the assigned issue, coordinate within each group, and bring an implementation plan and work split to the next standup.
- **Dhara**: Provide the inventory plan after returning Thursday so inventory and implementation can proceed in parallel.
- **Gayatri**: Resubmit the GitHub access form and share the response copy with Siddardth. Siddardth will escalate to DevSecOps if access is not granted.

---

### Decisions
1. Issues #77–#80 will not be continued because the earlier scope was incomplete. The newly scoped Issues #93–#96 will be used for Step Functions implementation.
2. Each Step Functions issue has a primary developer paired with additional contributors. One consolidated update per issue is sufficient for the next standup.
3. The next-step expectation is an implementation plan and division of work, not full completion by the next standup.
4. The Step Functions inventory and the four implementation issues will proceed in parallel once Dhara provides the inventory plan.

</details>


<details>
<summary>Meeting - 10/21/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PT

### Project Manager's:
- Siddardth and Jaswin

### Attendees:
- Siddardth, Gaurav Bharat Jethwani, Suja Prabaharan, Aditi Sahu, Shashank, Rashmi, Pranay Beela, Pradnya, Sumit Bhadouria, Venkat, Uddharsh, Harish, Harsh Patel, Shritej Vasal, and Jaswin.

> **Note:** Prakriti, Kush, Tejaswi Baggam, and Yashwanth Kumar Chundru were absent. Yashwanth was unavailable because of an interview.

#### **Progress:**
- **Gaurav Bharat Jethwani:** Will continue his pending Request work this week. Siddardth will arrange an early-week working session with Gaurav and Yashwanth to review the remaining issues together and document the required actions. Gaurav confirmed that he is available after completing his interviews on Tuesday.
- **Suja Prabaharan — BA #27, #63, and #65:** Deployment is complete for all three related issues. Anshul contacted Suja regarding BA #63 and requested the GitHub link, which she provided. Siddardth has shared the completion status with the BA lead and the concerned BAs. Renuka and the BA team are deciding whether Suja or the respective BA will lead the demonstrations.
- **Shashank — BA #62:** Initially could not locate the comments table required for the comments CRUD implementation. Rashmi identified an existing comments table during the meeting and shared its name in the chat. Shashank will verify that the table meets the requirement, proceed with the implementation, and contact Yashwanth if he has questions.
- **Pranay Beela — Issue #78:** Completed a set of changes locally. Kush has not responded despite repeated follow-ups over the last two weeks. Pranay will continue independently but will not merge the changes until a Step Functions reviewer or guide is confirmed.
- **Pradnya — Issue #77:** Created a Step Functions workflow and architecture diagram. She paused further coding after identifying missing dependencies and implementation details. She will share the diagram in the Backend Request group so Rao and Rashmi can review it.
- **Rashmi — Issues #77–#80:** Will inspect the existing Step Functions issues, diagrams, available code, and missing Lambda functions. She noted that some workflow steps may query the database directly instead of requiring separate Lambda functions. This review is interim support while the main scoping session with Dhara Deshpande is arranged.
- **Venkat — Issue #80:** Reviewed the issue and found that the documented requirements lack sufficient context and knowledge transfer, including the agreed input shape and the component that initiates the workflow.
- **Sumit Bhadouria — Issue #80 / Step Functions scope:** Reconfirmed mismatches between the frontend payload and backend model, including request-ID handling. The team needs an agreed workflow, API stubs, input/output contracts, and a clear integration approach before implementation can proceed reliably.
- **Aditi Sahu — Onboarding:** GitHub ID is available. Siddardth will consult Yashwanth and assign her a Request issue.
- **Uddharsh — Issue #37:** Received GitHub repository access and was assigned Getting Started Issue #37. He will complete the setup by the next weekly meeting and will then shadow an experienced developer on a production issue.
- **Harish — Onboarding:** Submitted the GitHub access form. He will notify Siddardth when access is granted, receive Issue #37, and target completion by the next weekly meeting.
- **Harsh Patel and Shritej Vasal — Onboarding:** Both are waiting for GitHub access. Shritej will send his full name, GitHub ID, and access-request date so Siddardth can follow up with DevSecOps.
- **Jaswin:** Joined as the new Project Manager for the Backend Request team.

#### **Challenges/Blockers:**
- **Step Functions leadership:** The team has no dedicated guide or reviewer after Rishabh and Srinivas left. Work on Issues #77–#80 cannot be reviewed or merged confidently without technical ownership.
- **Incomplete Step Functions scope:** It is unclear whether Issues #77–#80 cover the complete workflow. The current documentation is high-level and does not fully define frontend/backend integration, API contracts, input/output payloads, missing Lambda functions, or database interactions.
- **Issue #78 review:** Pranay's implementation is ready locally, but no reviewer has been confirmed. Kush has been unresponsive for two weeks.
- **Onboarding access:** Harish, Harsh Patel, and Shritej Vasal cannot start Issue #37 until GitHub access is granted.
- **BA demonstrations:** Backend work for BA #27, #63, and #65 is complete, but demo ownership and scheduling are still being finalized by Renuka and the BA team.

#### **Action Items:**
- **Siddardth:** Schedule the Gaurav/Yashwanth working session early this week and capture the remaining Request issue details and actions.
- **Siddardth:** Arrange a Step Functions scoping meeting with Dhara Deshpande, Rashmi, Yashwanth, Sumit, and Venkat during this week or early next week.
- **Dhara Deshpande, Rashmi, Yashwanth, Sumit, and Venkat:** Map the complete Step Functions workflow, agree on frontend/backend contracts and API stubs, identify missing Lambda functions or direct database steps, confirm whether Issues #77–#80 cover the full scope, and define any additional issues required.
- **Siddardth:** Create and assign any additional Step Functions issues after the scoping group defines them.
- **Rashmi:** Review Issues #77–#80 and Pradnya's workflow/architecture diagram and provide interim technical feedback.
- **Pradnya:** Post the Issue #77 workflow and architecture diagram in the group for review before resuming implementation.
- **Pranay:** Hold the Issue #78 merge until the new reviewer confirms the approach and continue independently without waiting for Kush.
- **Siddardth:** Follow up directly with Kush regarding two weeks of non-responsiveness.
- **Shashank:** Validate the comments table shared by Rashmi, continue BA #62, and contact Yashwanth with any technical questions.
- **Siddardth and Suja:** Coordinate with Renuka and the concerned BAs on demo ownership and scheduling for BA #27, #63, and #65.
- **Aditi:** Await the new Request issue assignment and begin work after Siddardth confirms it.
- **Uddharsh:** Complete Issue #37 by the October 28 weekly meeting and notify Siddardth when finished.
- **Harish:** Confirm GitHub access, receive Issue #37, and target completion by the October 28 weekly meeting.
- **Harsh and Shritej:** Notify Siddardth when GitHub access is granted. Shritej must also provide his GitHub ID and access-request details for escalation.

---

### Step Functions Direction
1. Dhara Deshpande is the recommended technical guide for the Step Functions work, based on Rao's direction.
2. Rashmi will inspect the existing issues and artifacts in the interim. The broader technical direction will be established collaboratively during the scoping meeting.
3. The team will first agree on the complete workflow and data contracts, verify the coverage of Issues #77–#80, create any missing issues, and then continue implementation and merging.
4. Gaurav and Yashwanth will remain focused on critical Backend Request APIs rather than taking ownership of Step Functions, since neither currently has sufficient familiarity with that workflow.

</details>

<details>
<summary>Meeting - 10/14/2026</summary>

### Time:
- 1:00 PM – 1:45 PM PT

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav Bharat Jethwani, Suja Prabaharan, Pranay Beela, Tejaswi Baggam, Sumit Bhadouria, Aditi Sahu, Harsh Patel, Shritej Vasal, Yashwanth Kumar Chundru, and Vighnesh Sridhar.

> **Note:** Shashank, Kush, Megha, Pradnya, Venkat, and Prakriti did not provide live updates. Srinivas and Vishaak have left the organization after accepting new jobs.

#### **Progress:**
- **Gaurav Bharat Jethwani — BA #26 and Issue #47:** Completed deployment. Rashmi confirmed that the API is working and will proceed with the enum integration. The implementation is complete from the backend side, but the PR is still pending because Gaurav is encountering errors that appear to affect the existing repository code.
- **Suja Prabaharan — Issue #53 / BA #27, #63, and #65:** Resolved the file-upload issue. Yashwanth redeployed the API to AWS, Suja tested it successfully, and Kalpana was informed. The backend dependency is now cleared for the three related BA issues.
- **Pranay Beela and Kush — Issue #78:** Pranay has a proposed fix on his local branch but has not opened a PR because the approach was awaiting approval. Kush separately reported that his work was nearly complete, so the pair must confirm whether their implementations overlap.
- **Tejaswi Baggam — Issue #79:** Completed the initial data-model structure and persistence/storage implementation. Prakriti has been unavailable, so Tejaswi is continuing independently. Target completion is the next weekly standup, October 21.
- **Sumit Bhadouria — Issue #80:** Reviewed the workflow and identified mismatches between the frontend payload and backend fields, including request identifiers/types and enum mappings. He also identified dependencies on Issues #77, #78, and #53. The workflow contract and complete sequence of steps must be clarified before implementation continues.
- **Aditi Sahu — Onboarding:** GitHub access is active. She will share her GitHub ID and be assigned Getting Started Issue #37 in the Request repository.
- **Harsh Patel — Onboarding:** Submitted a request for GitHub write access to the Request repository. AWS access is not required for onboarding. Issue #37 will be assigned after access is granted.
- **Shritej Vasal — Onboarding:** Joined the Request team with Harsh and was completing the repository-access form. He will notify Siddardth after GitHub access is granted so Getting Started Issue #37 can be assigned.
- **Vighnesh Sridhar and Yashwanth Kumar Chundru — Content-filter integration:** Vighnesh completed a sentiment/content-filter API that flags normal, profane, depressive, or threatening language. The endpoint will be integrated into the create-help-request API owned by Yashwanth.

#### **Challenges/Blockers:**
- **PR and branch health:** Gaurav cannot raise the BA #26/#47 PR because of errors affecting the existing codebase. The team must confirm whether dev/test branch drift or prior force-pushes are contributing to the problem.
- **Step Functions leadership:** The Step Functions team currently has no technical lead following the departures of Rishabh, Srinivas, and Vishaak. Gaurav declined the role because he does not yet have sufficient Step Functions/AWS experience and may also be leaving if his final-stage interviews result in an offer.
- **Issue #78 duplication risk:** Pranay and Kush may be implementing the same fix without a coordinated approach.
- **Issue #80 scope:** The frontend/backend contract, sample payloads, workflow steps, enum mappings, attachment handling, and target branch are not sufficiently documented.
- **MVP coverage:** Some APIs listed as blockers for the 1.0 MVP do not appear to have corresponding issues in the Request repository.
- **Demo visibility:** Completed backend work is not consistently being demonstrated by the BA teams, creating the impression that issues remain blocked on Backend Request.

#### **Action Items:**
- **Gaurav:** Inform Nivedita Deshpande that BA #26 backend work is complete and offer demo support; investigate the repository/PR errors and report the root cause; review the frontend MVP API list and BA blockers against existing Request issues; identify missing issues and clean up branches where appropriate.
- **Suja:** Inform Harish, Rudrani, Keerthi, and Rashmi that the Issue #53 file-upload API is working and the backend blocker for BA #27, #63, and #65 is cleared; remain available for approximately one week of BA/demo support.
- **Siddardth:** Share Rudrani's and Keerthi's contact details with Suja; identify a new Step Functions lead; share the MVP API and BA-blocker documentation with Gaurav; follow up on new-volunteer repository access if it is not granted within 24 hours.
- **Pranay:** Contact Kush immediately, compare the two Issue #78 implementations, and agree on one path before opening a PR.
- **Tejaswi:** Continue Issue #79 independently and target completion by October 21.
- **Sumit:** Post the Issue #80 scope questions in the Backend Request group, tagging Rao and Rashmi; attend Rao's 10:00 AM PT daily scrum if needed; ask Yashwanth which branch to use; target a documented roadmap by October 21.
- **Aditi:** Share her GitHub ID and begin Issue #37 after assignment.
- **Harsh:** Confirm GitHub write access when granted and begin Issue #37 after assignment.
- **Shritej:** Complete the GitHub write-access request, notify Siddardth when access is granted, and begin Issue #37 after assignment.
- **Vighnesh:** Send Yashwanth the content-filter endpoint and representative input/output payloads.
- **Yashwanth:** Review the content-filter endpoint and integrate it into the create-help-request API this week, coordinating directly with Vighnesh if needed.

---

### Decisions and Process Clarifications
1. Gaurav will support the regular Request repository but will not lead the Step Functions team.
2. Step Functions work will be handled in this order: clarify the complete scope, confirm whether Issues #77–#80 cover it, create any missing issues, document each issue, and then continue implementation.
3. Technical scope questions for Step Functions should be discussed in the Backend Request group with Rao and Rashmi so the decisions remain visible to the team.
4. Suja will remain assigned to Issue #53 for approximately one week to support BA validation and demonstrations before moving to Step Functions work.
5. New Request volunteers need GitHub write access only for initial onboarding; AWS access is not required before completing Issue #37.
6. Completed backend work must be communicated to the responsible BAs, who should update their trackers and arrange demonstrations when required.

</details>

<details>
<summary>Meeting - 10/07/2026</summary>

### Time:
- 1:00 PM – 1:38 PM PT

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth Pathipaka, Gaurav Bharat Jethwani, Shashank Reddy Pala, Suja Prabaharan, Kush Jayesh Ahir, Vishaak Ramesh Babu, Sumit Bhadouria, Yashwanth Kumar Chundru, Tejaswi Baggam, Vighnesh Sridhar, Onam Priya, Renuka Challa, and Aditi Sahu.

> **Note:** Attendees above are confirmed by speaking in the transcript. Prakriti and Pranay did not give updates. Srinivas's departure was reported secondhand during the call and needs direct confirmation.

#### **Progress:**
- **Gaurav — [BA #26](https://github.com/saayam-for-all/ba/issues/26) and [Request #47](https://github.com/saayam-for-all/request/issues/47):** Worked with Yashwanth on the BA #26 changes, but testing returns an error. His AWS credentials remain unreset despite resubmitting the access form on Monday. He sent the error to Yashwanth and will resume the nearly complete #47 deployment after BA #26 and access are resolved. Friday, October 9 is a conditional target for BA #26; Gaurav said he could finish sooner if access is restored.
- **Shashank — [BA #62, Comments](https://github.com/saayam-for-all/ba/issues/62):** Illness prevented deployment progress last week. He expects to complete the deployment Friday or Saturday, October 9–10. The issue number was confused briefly on the call; Siddardth clarified that the comments BA feature is #62.
- **Suja — [Request #53](https://github.com/saayam-for-all/request/issues/53); [BA #27](https://github.com/saayam-for-all/ba/issues/27), [#63](https://github.com/saayam-for-all/ba/issues/63), and [#65](https://github.com/saayam-for-all/ba/issues/65):** Code was deployed to AWS today. Rashmi granted the missing AWS permission, and Suja confirmed that uploading one file while creating a request works. Multi-file and other use cases still need testing before the API is handed to Rashmi and demonstrated to the three BAs. Siddardth set Friday, October 9 as the overall target; Suja expected the remaining tests could finish Thursday.
- **Kush and Pranay — [Request #78](https://github.com/saayam-for-all/request/issues/78):** Kush pushed request-status model changes; Pranay documented the mismatch with database seed data. They still need a canonical status mapping agreed with the database team and verification against the RDS deployment. The issue remains blocked. Siddardth set a shared issue target of Wednesday, October 14, subject to that coordination, and will obtain Pranay's update separately.
- **Vishaak and Sumit — [Request #80](https://github.com/saayam-for-all/request/issues/80):** Vishaak resumed work today, received supporting documents from Rao, and gained AWS access. He is also working on Volunteer-team priorities and has no ETA yet for #80. Sumit is reviewing the Step Functions work and will coordinate with Vishaak on the documents; he suggested progress by the end of this week but the pair did not commit to a joint #80 ETA. They will provide one after reviewing the scope.
- **Vighnesh and Vishaak — cross-team API integration:** Vighnesh needs Request-team help integrating a sentiment-analysis API. Siddardth connected him with Yashwanth for technical support and asked Vishaak to clarify his role with Vighnesh; Vishaak had not yet received the task details.
- **Yashwanth — [BA #64](https://github.com/saayam-for-all/ba/issues/64) and [BA #21](https://github.com/saayam-for-all/ba/issues/21):** A request-location database change caused issues in BA #64. Yashwanth is clearing them and will run another test. He confirmed BA #21 is deployed to AWS but will check the code once more and report back. Saturday, October 10 was the latest target discussed for his remaining checks.
- **Tejaswi and Prakriti — [Request #79](https://github.com/saayam-for-all/request/issues/79):** They did not connect last week because of scheduling conflicts. Tejaswi said Prakriti is responsive and they plan to meet this week; no substantial progress was reported today.
- **Aditi — onboarding:** Interested in joining Request backend development. She submitted the GitHub access form for Bkend Request during the meeting. After access arrives, Siddardth will assign Getting Started [#37](https://github.com/saayam-for-all/request/issues/37), then arrange shadowing and feature work.
- **BA coordination:** Onam and Renuka reviewed Rashmi's MVP API list and the BA developer tracker with Siddardth. They requested developer status, API integration/testing status, and ETAs on the relevant GitHub issues so the BA team can follow progress. Siddardth is mapping Request issues to BA features and will continue the blocker relationships once access is available. Renuka noted a BA–Request WhatsApp group for direct coordination. For BA #21 while Prakriti is traveling, Yashwanth is the technical contact; Shashank is the current deployment contact for BA #62.

#### **Challenges/Blockers:**
- **AWS access:** Gaurav cannot independently test or deploy BA #26/#47 until his credentials are reset. Siddardth committed to follow up with Arushi in DevSecOps by end of day October 7.
- **Database changes:** BA #26 testing fails, BA #64 needs another fix/test cycle, and Request #78 awaits a canonical status mapping and RDS verification.
- **Testing and handoff:** Request #53 is deployed, but only single-file upload has been verified. Multi-file testing, Rashmi's frontend handoff, and BA demonstration remain.
- **Step Functions leadership:** Vishaak reported that Srinivas may have left the organization. Siddardth will verify this directly and determine who owns pending technical decisions and coordination.
- **Cross-team visibility:** BA stakeholders cannot yet rely on complete Request-to-BA blocker links and current issue-level ETA/status updates. Siddardth reported insufficient BA repository permission to make the needed relationship changes.

#### **Action Items:**
- **Siddardth:** Follow up with Arushi on Gaurav's AWS reset and update Gaurav by end of day October 7; verify Srinivas's status directly and establish a Step Functions decision owner if needed.
- **Gaurav and Yashwanth:** Diagnose BA #26's testing error; Gaurav to retest/deploy when AWS access is restored, then complete Request #47 deployment. Reconfirm the Friday, October 9 target if access remains blocked.
- **Shashank:** Complete the BA #62 comments deployment by Friday–Saturday, October 9–10, and share the result for frontend review.
- **Suja:** Test Request #53 with multiple files and remaining use cases; send the verified API to Rashmi and coordinate a demo/update with the BAs for #27, #63, and #65. Target Friday, October 9.
- **Kush and Pranay:** Agree on a canonical status mapping with the database team, verify it against RDS, and provide one ETA for Request #78. Siddardth's target is Wednesday, October 14; Siddardth will request Pranay's update separately.
- **Vishaak and Sumit:** Review Rao's #80 documents together, divide work, and report a joint ETA by the next Request meeting. Vishaak to clarify the sentiment-analysis integration task with Vighnesh and coordinate Request-side support with Yashwanth.
- **Yashwanth:** Finish BA #64's request-location fix and test; recheck the deployed BA #21 code and confirm status to Siddardth and BA contacts. Latest discussed target: Saturday, October 10.
- **Tejaswi and Prakriti:** Connect this week and continue Request #79; Tejaswi to send a progress update even if Prakriti's travel limits meeting time.
- **Aditi and Siddardth:** Aditi to notify Siddardth when Request GitHub access is granted; Siddardth to assign Getting Started #37, then arrange a shadowing task.
- **Siddardth:** Update Request issues with developer, API status, and ETA; complete and verify BA blocker relationships once BA repository access permits; share issue-level updates with Onam and Renuka by Thursday or Friday, October 8–9. Update the BA tracker contacts for #21 and #62.

---

### Decisions and Coordination
1. BA stakeholders will use linked Request GitHub issues for developer progress, API testing/integration state, and ETAs; BA feature issues remain owned by the BA team.
2. Request #53 remains in testing despite AWS deployment and a successful single-file upload. The team will not treat broader file-upload use cases as verified until Suja completes testing.
3. Request #78 has one shared target for Kush and Pranay, dependent on database-team agreement and RDS verification.
4. The BA–Request group chat will be used for direct coordination; Yashwanth can provide BA #21 technical updates while Prakriti is traveling.

</details>

<details>
<summary>Meeting - 09/30/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Krishna Katta, Gaurav Bharat Jethwani, Yashwanth Kumar Chundru, Pranay Beela, Sumit Bhadouria, Tejaswi Baggam, Akshaj Kurra Satishkumar, Sudeepta Bal, Mithil, and Likhita Sathvik Potineni.

> **Note:** Srinivas, Shashank, Suja, and Prakriti were absent. Suja was unwell; Prakriti is traveling to India and will coordinate asynchronously due to the time-zone difference.

#### **Progress:**
- **Gaurav Bharat Jethwani — BA #26 and Issue #47:** The database team changed the request table, which broke the BA #26 delete/update APIs and also affects Issue #47. Gaurav will incorporate Yashwanth's updated create-request code, rework the affected APIs, and redeploy.
- **Yashwanth Kumar Chundru — Create-request updates:** Updated the create-request code for the changed request-table field and will raise a PR so Gaurav can build on it. Rashmi is testing from her side.
- **Yashwanth Kumar Chundru — MVP API reconciliation:** Will review Rashmi's Saayam 1.0 MVP API list and identify items marked pending that have already been implemented, including the comments functionality.
- **Suja and Shashank — Pending deployments:** Their deployments are delayed by the database changes. Yashwanth will coordinate with both; Suja expects to reconnect when she is feeling better.
- **Pranay Beela and Kush — Issue #78:** Found a mismatch between the Java implementation and the CSV description. Pranay proposed a fix and is waiting for Srinivas's approval before proceeding.
- **Sumit Bhadouria — Issue #37:** Completed repository setup, local environment configuration, and Docker setup. He is ready for a Step Functions assignment and will resend his GitHub ID.
- **Tejaswi Baggam and Prakriti — Issue #79:** Work remains in progress. Progress was limited last week due to other commitments. They will coordinate offline while Prakriti is in India, and Tejaswi may provide updates for both.
- **Team structure:** Request API work continues under Yashwanth, while the Step Functions track continues under Srinivas. Approximately 10–12 active volunteers are currently contributing to the Request team.

#### **Challenges/Blockers:**
- **Database schema change:** The latest request-table change broke BA #26 delete/update APIs, blocks Issue #47, and delays Suja's and Shashank's deployments.
- **Issue #78 approval:** Pranay and Kush cannot proceed until Srinivas confirms the proposed solution for the Java/CSV mismatch.
- **Step Functions staffing:** Sumit is ready for assignment, but Sid needs his GitHub ID and must identify the departing volunteer's work to transfer.
- **Issue #79 coordination:** Prakriti's travel and IST schedule will limit meeting attendance, requiring asynchronous coordination with Tejaswi.
- **Volunteer churn:** The team continues to lose volunteers to jobs and STEM OPT starts while onboarding replacements.

#### **Action Items:**
- **Yashwanth:** Raise the updated create-request PR; review Rashmi's 1.0 MVP API list and report the actual gaps; coordinate the pending deployments with Suja and Shashank.
- **Gaurav:** Sync with Yashwanth on pulling the updated code without losing local work; rework BA #26 and Issue #47 for the new request-table structure; redeploy.
- **Srinivas:** Review Pranay's proposed Issue #78 fix and confirm whether the team should proceed.
- **Pranay and Kush:** Hold implementation until Srinivas approves the proposed fix, then coordinate the work and continue Issue #78.
- **Tejaswi and Prakriti:** Continue Issue #79 through offline coordination and provide a combined progress update at the next standup.
- **Sumit:** Resend his GitHub ID and begin the Step Functions issue assigned by Siddardth/Srinivas.
- **Siddardth:** Assign Sumit to the appropriate Step Functions work; share the Request WhatsApp group with Akshaj; onboard Likhita; coordinate with Yashwanth and Srinivas and propose a time to Krishna for the broader cross-team meeting.
- **Krishna Katta:** Invite BAs, PMs, and newly onboarded volunteers after the meeting time is confirmed.

---

### Decisions and Team Coordination
1. Pranay will not implement the proposed Issue #78 fix until Srinivas approves it.
2. Sudeepta Bal will remain with the Data Engineering team because the Request microservice work is Java-based.
3. Akshaj will join the Request WhatsApp group and explore contributing to the Request microservice.
4. Mithil may attend both Data and Request meetings while deciding where to contribute.
5. Likhita will join the Request microservices group and receive setup guidance.
6. A broader cross-team meeting will be scheduled this week to map pending work and plan October–December delivery.

</details>
<details>
<summary>Meeting - 09/23/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav Bharat Jethwani, Suja Prabaharan, Shashank, Srinivas Vasudevan, Pradnya Mandale, Megha N, Pranay Beela, Tejaswi Baggam, Sushant, Vishaak Ramesh Babu, Sumit, and Venkat.

#### Progress:
- **Gaurav Bharat Jethwani — Issue #47:** Development is complete, but testing found incorrect enum values after database changes. Gaurav is updating the implementation and will confirm with Rashmi whether the frontend needs one combined enum API or separate APIs before deployment.
- **Gaurav Bharat Jethwani — BA #26:** Deployment is complete. Rashmi and the BA stakeholders were informed, and no integration issues have been reported. Frontend integration is assumed successful unless further feedback is received.
- **Suja Prabaharan — File-attachment API / BA #27, #63 and #65:** Merged her updated code into Eshwant's branch. Since Eshwant has limited availability this week, Gaurav will guide the AWS deployment. Suja currently has S3 access and will verify whether Lambda and API Gateway access are available.
- **Shashank — BA #62:** Approximately halfway through AWS deployment using Gaurav's deployment walkthrough. He has the required credentials and expects to complete deployment by the end of the weekend. He will join Gaurav and Suja's deployment session if additional help is required.
- **Pradnya Mandale and Megha N — Issue #77:** Pradnya drafted the workflow with 44 states and is refining the workflow logic. She will brief Megha and divide the remaining state-machine skeleton and stub-Lambda work. Srinivas recommended validating the implementation locally in a Docker container configured with AWS settings before deploying.
- **Pranay Beela and Kush — Issue #78:** Pranay was delayed by interviews and plans to start the work the day after the meeting. He will coordinate with Kush to divide the request-status reconciliation work and avoid overlapping changes.
- **Tejaswi Baggam and Sushant — Issue #79:** Tejaswi reviewed the Request microservice and confirmed that no callback-token service currently exists. Srinivas advised using mock database values and testing the service locally in Docker before connecting it to AWS Step Functions. Sushant completed Issue #37 and was assigned to work with Tejaswi on #79.
- **Vishaak Ramesh Babu and Venkat — Issue #80:** Vishaak completed his local repository setup but needs more context on the Step Functions workflow and is still awaiting AWS access. Venkat completed Issue #37 and was assigned to collaborate with Vishaak on #80.
- **Sumit — Issue #37:** Repository setup is still in progress. He plans to complete Getting Started by the end of the weekend and will then join Issue #80.

#### Challenges/Blockers:
- **Issue #47:** Deployment is waiting on the enum-value correction and Rashmi's decision on whether the enum functionality should use one API or multiple APIs.
- **AWS deployment access:** Suja must confirm access to Lambda and API Gateway before deployment. Gaurav has contacted Arush from DevSecOps regarding an AWS password reset.
- **Step Functions documentation:** Vishaak needs additional context for Issue #80. The original documentation was created by Rishabh, who has left the organization but remains available for questions.
- **AWS access:** Vishaak is still waiting for AWS access.
- **Issue #78:** Work was delayed because of Pranay's interview schedule; coordination with Kush is required when work begins.

#### Action Items:
- **Gaurav:** Confirm the enum API structure with Rashmi, complete the database-related enum changes, and deploy Issue #47; connect with Suja today or tomorrow and guide the AWS deployment; follow up with Arush on the AWS password reset.
- **Suja:** Verify Lambda and API Gateway access, resubmit the access form if needed, and coordinate deployment with Gaurav.
- **Shashank:** Continue the BA #62 AWS deployment and target completion by the end of the weekend; join Gaurav's deployment session if blocked.
- **Pradnya:** Brief Megha on the 44-state workflow, divide the remaining Issue #77 work, and continue refining the workflow logic.
- **Megha:** Coordinate with Pradnya and begin the assigned portion of Issue #77; test locally in Docker before AWS deployment.
- **Pranay:** Start Issue #78 the day after the meeting and coordinate the work split with Kush.
- **Tejaswi and Sushant:** Build and test the Issue #79 callback-token service locally using Docker and mock database values before AWS deployment.
- **Vishaak and Venkat:** Coordinate on Issue #80 and consolidate technical questions after reviewing the existing documentation.
- **Sumit:** Complete Issue #37 by the end of the weekend and notify Siddardth when ready to join Issue #80.
- **Siddardth:** Share Rishabh's contact with Vishaak or forward the team's Step Functions questions to Rishabh; continue access escalation through DevSecOps when needed.

---

### Decisions and Assignments
1. Issue #77 — Pradnya Mandale and Megha N.
2. Issue #78 — Pranay Beela and Kush.
3. Issue #79 — Tejaswi Baggam and Sushant.
4. Issue #80 — Vishaak Ramesh Babu and Venkat; Sumit will join after completing Issue #37.
5. Step Functions work should be validated locally in Docker before being pushed to AWS.

</details>

<details>
<summary>Meeting - 09/16/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Shashank, Yashwant, Srinivas Vasudevan, Pragna, Kush, Tejasri Bagam, Venkat, Achyutha Sushanth Ariga, Sumit, and Ishan Javde.

#### Progress:
- **Shashank — BA #62 (Comments):** Made Rashmi's requested CRUD API changes and sent them for her review. The changes are not yet deployed to AWS; he plans to check his credentials and deploy this week. He reported no other blocker and is available for another issue after deployment.
- **Yashwant — Suja's file-attachment PR:** Verification is complete. AWS deployment remains, followed by coordination with Rashmi for frontend testing and integration.
- **Yashwant — Prakriti's BA #21 PR:** Review has not yet been completed; he will check it.
- **Yashwant — BA #64:** Implementation and testing are complete. AWS deployment remains. He plans to clear pending PRs after the deployments.
- **Srinivas Vasudevan — Step Functions:** Assigned the initial Request issues #77–#80. Confirmed pairings: #77 — Megha and Pragna; #78 — Kush and Pranay; #79 — Tejasri Bagam. More issues may need to be created as additional developers become available.
- **Pragna — #77:** Reviewed the existing workflow requirements and earlier Step Functions work, and created a feature branch. Next: build the state-machine skeleton and stub Lambdas.
- **Kush — #78:** Assigned yesterday; reviewing the codebase and planning the request-status reconciliation across code, database, and documentation.
- **Tejasri Bagam — #79:** Received the issue link during the meeting and will begin work.
- **Venkat — #37:** Confirmed Getting Started is complete. He will share his GitHub ID so Srinivas can assign Step Functions work.

#### Challenges/Blockers:
- **AWS deployment:** BA #62, Suja's file-attachment API, and BA #64 are awaiting deployment before Rashmi can complete the relevant review, testing, or frontend integration.
- **Pending PR review:** Prakriti's BA #21 PR has not yet been checked; other PRs remain in the queue.
- **Unassigned contributors:** A contributor reported not receiving a task after sharing their ID last week; Venkat also needs a Step Functions assignment after completing #37.
- **Repository access:** Achyutha and Sumit still lack GitHub access and cannot begin Getting Started. Siddardth is following up with DevSecOps as the access workflow is being updated.

#### Action Items:
- **Shashank:** Check AWS credentials and deploy the BA #62 API changes this week; follow up with Rashmi after deployment.
- **Yashwant:** Deploy Suja's verified changes and BA #64 to AWS; coordinate Rashmi's testing/frontend integration; review Prakriti's BA #21 PR and then work through the remaining PR queue.
- **Srinivas:** Confirm assignments for #77–#80, including the contributor still awaiting a task and Venkat; create more Step Functions issues if the available work is fully allocated.
- **Pragna:** Build the #77 state-machine skeleton and stub Lambdas; coordinate with Megha.
- **Kush:** Continue #78 request-status reconciliation and documentation work.
- **Tejasri Bagam:** Begin the #79 task-token callback work.
- **Venkat:** Share GitHub ID for Step Functions assignment.
- **Siddardth:** Follow up with DevSecOps on Achyutha's and Sumit's repository access, with a target of the day after the meeting; assign Getting Started once access is granted.

---

### Team Communication
- Post technical questions in the group and tag Yashwant or Srinivas. Escalate unresolved technical questions, access issues, and other blockers to Siddardth. Group messages are preferred for time-sensitive help.

</details>



<details>
<summary>Meeting - 09/09/2026</summary>

### Time:
- 1 pm - 1:40 pm PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav Jethwani, Srinivas Vasudevan, Shasank Reddy, Yashwanth Kumar Chundru, Prakriti Sharma, Pradnya, Kush, Megha, Pranay, Tejaswi, Venkat, Ishan, Karthik Goud, Achyutha Sushanth Ariga, Alisha Rawat, Sri Vishaak Ramesh Babu, and Kalpana Santhana Gopala Krishnan.

#### **Progress:**
- **Gaurav Jethwani** - BA #26 deployment is complete. Gaurav asked Rashmi to proceed with frontend integration and informed the BA team. He has moved to issue #47, where most development is complete. He plans to finish development and local testing by Friday and deploy by Monday.
- **Srinivas Vasudevan** - Created the initial Step Functions issues in the Request repository. Issues #77-#80 were confirmed during the meeting and labeled under Step Functions. These initial issues focus on checking the existing implementation and adding missing pieces. Srinivas expects approximately six additional development-focused issues after the first set is complete.
- **Srinivas Vasudevan - Notification Service** - Demonstrated the notification feature to Rao. Rao requested complete end-to-end integration and a full demonstration. Srinivas raised PRs against the test and dev branches for both the Request and Volunteer microservices. His next steps are to merge the changes, create the AWS Lambda functions, and proceed with end-to-end integration. This work is expected to support BA #39 and BA #41.
- **Shasank Reddy** - Completed the requested changes for issue #62, as identified during the call, after receiving feedback from Rashmi. He raised a PR and will share the APIs with Rashmi after the meeting. He will continue making any changes required for frontend integration.
- **Yashwanth Kumar Chundru** - BA #64 is in testing. Yashwanth expects to complete testing and update the BA within one or two days. PR reviews were delayed because of interview preparation and interviews this week. He will discuss a plan with Siddardth and Srinivas for distributing or delegating the pending PR reviews.
- **Prakriti Sharma** - Her PR remains under review. She will stay in communication with Yashwanth, who is expected to review it this week.
- **Suja Prabaharan / Yashwanth Kumar Chundru** - The file-attachment integration required by BA #27, BA #63, and BA #65 has been developed and a PR has been raised. Suja completed the development work, and Yashwanth is reviewing the PR. After review, Yashwanth will deploy the API and send it to Rashmi for frontend integration. The PR review was targeted for the day of the meeting, with frontend coordination expected by the weekend.
- **Step Functions team** - Megha, Pranay, Tejaswi, Venkat, Ishan, Kush, and Pradnya are awaiting assignments from the newly created Step Functions issues. Siddardth and Srinivas will pair team members and publish the final assignments in the group.
- **Karthik Goud** - Joined the team as a new full-stack developer with experience in Java, Spring Boot, REST APIs, and microservices. He still needs to submit the correct GitHub access request for the Backend Request repository.
- **Achyutha Sushanth Ariga** - Joined as a new developer with prior Oracle experience in Java, Spring Boot, microservices, and REST APIs. He confirmed that he submitted an access request for the Backend Request repository.
- **Alisha Rawat** - Joined the team as a Project Manager with a data-focused background. She confirmed that she already has access.
- **Sri Vishaak Ramesh Babu** - Joined as a new contributor with five years of software-development experience and skills in Java, Spring Boot, Python, and MLOps. He requested access to both the Request and Volunteer repositories. He will begin with the Request team, complete onboarding, and evaluate his availability before contributing to both teams.
- **Kalpana Santhana Gopala Krishnan** - Requested clarification on the MVP-critical BA #65 Housing Assistance issue. Siddardth clarified that BA #27, BA #63, and BA #65 share the same blocker: integrating the file-upload functionality into the Create Help Request API. Kalpana will coordinate with Suja and Yashwanth and receive the relevant PR details from Siddardth.

#### **Challenges/Blockers:**
- **BA #27, BA #63, and BA #65** - All three issues depend on the file-attachment API being integrated into the Create Help Request API, deployed, and provided to Rashmi for frontend integration.
- **Pending PR reviews** - Yashwanth's interview schedule limited his availability, creating a backlog of PR reviews. The team needs a clear review and delegation plan.
- **Notification Service** - Rao requested full end-to-end integration before the final demo. The Request and Volunteer microservice changes still need to be merged and deployed as AWS Lambda functions.
- **Step Functions assignments** - The initial issues exist, but developers had not yet been assigned during the meeting.
- **New-member access** - Karthik needs to submit the correct repository-access request. Achyutha and Sri Vishaak are waiting for their requested access.
- **Issue #62 identification** - The issue number was corrected verbally during the call, but the exact repository and title should be verified before posting.

#### **Action Items:**
- **Siddardth:** Confirm the meeting date and time; send Srinivas the list of available Step Functions developers; publish the Step Functions pairings and issue assignments in the group by EOD; send Kalpana the file-attachment PR and developer details; guide Karthik to the correct Backend Request access request; help Sri Vishaak locate the Volunteer Microservice group if he decides to contribute there.
- **Gaurav:** Complete issue #47 development and local testing by Friday; deploy by Monday.
- **Srinivas:** Publish the newly created Step Functions issues in the group; assign developers with Siddardth; merge the Notification Service PRs; create the required AWS Lambda functions; continue toward end-to-end integration and a complete demo.
- **Shasank:** Share the updated APIs with Rashmi after the call; make any additional changes requested for integration.
- **Yashwanth:** Complete BA #64 testing within one or two days and update the BA; review the file-attachment PR; deploy and share the API with Rashmi; review Prakriti's PR; establish a delegation plan for pending PR reviews with Siddardth and Srinivas.
- **Suja:** Coordinate with Yashwanth on any remaining file-attachment PR changes and support deployment or integration follow-up.
- **Prakriti:** Stay in communication with Yashwanth regarding her pending PR review.
- **Megha, Pranay, Tejaswi, Venkat, Ishan, Kush, and Pradnya:** Check the group for Step Functions assignments and begin work after the pairings are posted.
- **Karthik:** Submit the access request for the Backend Request repository and complete onboarding after access is granted.
- **Achyutha:** Follow up on the pending Backend Request repository access request and begin onboarding once access is available.
- **Sri Vishaak:** Wait for Request repository access, complete onboarding, and begin with the Request team before deciding whether to contribute to the Volunteer team.
- **Kalpana:** Connect with Suja and Yashwanth for the current BA #65 and file-attachment integration status.

</details>

<details>
<summary>Meeting - 09/02/2026</summary>

### Time:
- 1:00 - 1:40 PM PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav Jethwani, Srinivas Vasudevan, Megha N, Suja Prabaharan, Prakriti Sharma, Tejaswi Baggam, Shasank Reddy, Kush Ahir, Venkat Mullamuri, Pranay Beela, Ishan, Yashwanth Kumar Chundru (Team Lead).


#### **Progress:**
- **Gaurav** - BA #26: Deployment for the delete and additional-details part is complete; asked Rashmi to go ahead with front-end integration. Has an interview Friday and will prep for that until then; picking up #47 over the weekend after.
- **Srinivas** - Gave the notification service demo to Rao today; only minor non-core feedback (additional features, not core functionality), so development is essentially done. Will push the code to the test branch in both the volunteer and request microservice repos and post it in the group. Step-functionality issue creation is not done yet (the notification demo took priority) but he'll prioritize it since people are waiting. Sid gave him a heads-up that Vignesh Sridhar (also working on step functions with Rishabh) may reach out.
- **Megha N** - Missed last week's call; finished her onboarding tasks and is waiting on a new issue. Confirmed she's on the step-functionality team and will pick up work once Srinivas posts issues in the group.
- **Suja Prabaharan** - Issue #53: coding and local testing complete, file attachments now work when creating a request; informed Yashwanth, who needs to review and deploy to AWS before the PR conversation. Separately flagged confusion around BA task #28 (a request from Nirupama that Suja isn't actually assigned to, involving BRD docs, user journeys, and test cases) and a status check from a BA contact (Arish) on BA #27 (clothing support), which Suja said depends on #53 being reviewed. Sid will handle both the #28 mixup and follow up with Nirupama directly. No blockers on #53 itself, just waiting on Yashwanth's review.
- **Yashwanth (on Suja's #53)** - Needs to verify two things and deploy to AWS; API needs to be stood up before the PR conversation happens.
- **Prakriti Sharma** - Raised PR #73 for issue #46 (tied to BA #21), asked Sid to review and merge; Yashwanth to verify. Asked for additional work, but Sid asked her to stay on #46/BA #21 until it's fully done, deployed, and demoed, then she'll join the step-functionality team.
- **Tejaswi Baggam** - Completed her initial assigned task, following up (as she did last week) on a new one; told to stand by for Srinivas's issues.
- **Shasank Reddy** - Finished and tested his work, flow is working as expected, sent the APIs to Rashmi and Sid, and raised a PR. Had briefly lost Rashmi's contact but found it and sent the APIs about 10 minutes before the call. Sid asked him to post a confirmation in the group tagging Rashmi and Rao so Rao knows it's ready.
- **Kush Ahir** - Finished the request workflow/state diagram task last week and raised the PR. Still waiting on a step-functionality issue Sid mentioned assigning him; texted Sid directly with no response yet. Ready to start as soon as it's assigned.
- **Venkat Mullamuri** - Finished the onboarding issue, currently setting up his dev environment, ready to pick up issues. Added to the step-functionality team by Sid on this call.
- **Pranay Beela** - Still waiting on an issue, no new update.
- **Ishan** - Also waiting on an issue; was busy the last two weeks and couldn't join. Asked to be added to Slack; Sid explained that's currently blocked since it's unclear who has admin access to the BA/backend Slack group, and will add him once that's resolved. Also asked Sid to resend the weekly tracking form link so he can keep it updated.
- **Yashwanth (team-wide DB update)** - Confirmed the regressions from the recent database changes (create request, dashboards) are fixed. Currently building a new admin dashboard; once done, will test BA #64 and report back. Sid noted Yashwanth has multiple PRs pending review (Prakriti's #73 among them); the conversation on branch cleanup and review priority was still in progress when the transcript cut off. Per the call's own notes, Yashwanth also has a long-standing (~6 month) branch issue to assess and report back on, and wants 2-3 senior volunteers to help address it.

#### **Challenges/Blockers:**
- **Step-functionality issue creation:** Still not done; Srinivas prioritized the notification demo this week. Multiple people (Megha, Tejaswi, Kush, Venkat, Pranay, Ishan) are idle waiting on this.
- **Kush - no response from Sid:** Texted directly about the step-functionality assignment with no reply yet; resolved live on this call.
- **BA #28 confusion:** Suja was pinged about a task she isn't assigned to; needs Sid to sort out directly with Nirupama.
- **Slack access:** Nobody has clear ownership of BA/backend Slack group admin access, blocking Ishan (and possibly others) from being added.
- **PR/branch review backlog:** Yashwanth has multiple PRs pending (including Prakriti's #73) plus a long-standing branch issue to assess; needs bandwidth and possibly senior volunteer help.

#### **Action Items:**
- **Siddardth:** Sort out the BA #28 mixup directly with Nirupama; figure out who owns Slack group admin access and add Ishan once resolved; resend the weekly tracking form link to Ishan; take over day-to-day step-functionality team management once Srinivas finishes creating issues.
- **Gaurav:** Start #47 over the weekend, after Friday's interview.
- **Srinivas:** Push notification service code to the test branch in both the volunteer and request microservice repos and post in the group; create the step-functionality issues, run them by Kabir first, then post them in the group; push the resulting APIs as Lambdas to AWS.
- **Suja Prabaharan:** Wait on Yashwanth's review and AWS deploy for #53; no action needed on BA #28 (Sid handling).
- **Prakriti Sharma:** Stay on #46/BA #21 until fully deployed and demoed, then join the step-functionality team.
- **Shasank Reddy:** Post a confirmation in the group tagging Rashmi and Rao that the APIs were sent.
- **Kush Ahir, Venkat Mullamuri, Tejaswi Baggam, Megha N, Pranay Beela, Ishan:** Wait for Srinivas to post step-functionality issues in the group and pick up from there (assignment method, post-and-pick-up vs. direct assignment, is Srinivas's call).
- **Yashwanth:** Review pending PRs (including Prakriti's #73); deploy Suja's #53 API to AWS; finish the admin dashboard, then test and report on BA #64; assess the status of the long-standing branch issue and report back on an approach, factoring in the need for 2-3 senior volunteers.

</details>

<details>
<summary>Meeting - 08/26/2026</summary>

### Time:
- 1 pm - 1:20 Pm PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Pradnya Mandale, Srinivas, Pranay, Yaswanth Mullamuri ("Venkat").

> **Note:** Turnout was low this week, most of the team called off. This was a short meeting, mainly a step-functionality sync plus a GitHub access follow-up.

#### **Progress:**
- **Pradnya** - Reported no task currently assigned. Confirmed she was at last week's regular standup but missed the separate handoff call where Srinivas, Kabir, and others met with Rishab, she wasn't aware that meeting had happened. Sid recapped the new structure for her: Srinivas now leads the step-functionality team alongside Kabir, the team will keep using the same Backend Request WhatsApp group rather than a separate one, there's no separate weekly meeting for this sub-team, and Srinivas is currently creating issues to assign to the group.
- **Srinivas** - Finished pushing his integration code yesterday so Nirupama can start integration testing (she's also working on notifications, from a different angle than his). Now starting to create issues for the step-functionality work and expects to have them assigned to the team by start of tomorrow. Sid asked him to loop in Kabir before finalizing the issues, since Kabir has more context on what Rishab covered and Sid doesn't want issues scoped without that context. Srinivas agreed to message Kabir first.
- **Pranay** - Confirmed he's part of the step-functionality team and is waiting on Srinivas to assign him an issue.
- **Yaswanth Mullamuri ("Venkat")** - Still hasn't received GitHub/org access, no organization invite email either. Confirmed he'd already sent his GitHub ID to Sid by text two weeks ago and will resend it. Sid explained the access delay is org-wide: the DevSecOps person who used to handle these requests has left, and every team is currently affected. Sid has already followed up once and will push again today; asked Venkat to check back tomorrow if it's still not resolved. Venkat offered to reach out to someone directly if that would help move it along.

#### **Challenges/Blockers:**
- **Pradnya - missed context:** Wasn't aware of the Rishab handoff call or the resulting step-functionality team restructure until this call surfaced it. Resolved on this call via Sid's recap.
- **Yaswanth Mullamuri ("Venkat") - GitHub/org access:** Still pending after multiple weeks; root cause is the DevSecOps access owner having left the org, affecting every team, not specific to Venkat.
- **Step-functionality issue creation:** Srinivas needs to sync with Kabir before finalizing issues, to make sure nothing Rishab covered gets missed in scoping.

#### **Action Items:**
- **Siddardth:** Follow up again today on Venkat's GitHub/org access; confirm his GitHub ID once resent; ask Kabir to reach out to Srinivas before issue creation starts.
- **Srinivas:** Message Kabir before finalizing step-functionality issues; finish creating and assigning issues to the team by start of tomorrow; confirm handoff with Nirupama on integration testing.
- **Pradnya:** Wait for Srinivas to create and assign an issue.
- **Pranay:** Wait for Srinivas to assign an issue.
- **Yaswanth Mullamuri ("Venkat"):** Resend his GitHub ID to Sid; check back tomorrow if access still hasn't come through; message the group directly going forward per Sid's suggestion, rather than individual messages.

</details>

<details>
<summary>Meeting - 08/19/2026</summary>

### Time:
- 1:00 Pm - 1:40 Pm PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav (Bharat Jethwani), Yashwanth Kumar Chundru (Team Lead), Megha N, Tejaswi (new), Shasank Reddy, Suja Prabaharan, Pranay, Sameer Nagar, Srinivas, Kush (ahir).

> **Note:** Pradnya and Kabir were referenced as part of the newly formed sub-teams (BA issues and step functionality respectively) but were not confirmed as live on this call. Sid will loop Prakriti in separately; Kabir's involvement in the step-functionality sub-team was named by Sid but his attendance on this call is unconfirmed.

#### **Progress:**
- **Gaurav** - BA #26: Resumed work now that the database changes are complete. Code is done, doing local testing today, expects deployment to start tomorrow. #47: Started some coding but paused it midway to focus on BA #26; will resume once BA #26 is deployed. Separately, locked out of AWS (forgot credentials, reset flow points to an IAM admin who has since left the org) and asked who to contact. Also flagged that the request table was renamed to "requests" with new/changed fields; for BA #26 he'd added a delete-reason field to the old request table locally and needs the updated table details before he can update his entity classes and deploy to AWS.
- **Yashwanth Kumar Chundru (Team Lead)** - Reported that several database tables were renamed as part of recent schema work, and that this broke the "create request" flow; he is fixing it now and will notify the team once resolved so testing can resume. Also directed to assign new issues to Megha and Tejaswi after the call, and named as lead of the new BA-issues sub-team.
- **Megha N** - Finished the initial local project setup. No issue assigned yet; asked to stay on after the call so Yashwanth can assign her something to start on. Folded into the step-functionality sub-team under Srinivas.
- **Tejaswi (new)** - Completed her onboarding task (#37). Asked for a new issue; asked to stay behind for Yashwanth to assign one. Folded into the step-functionality sub-team under Srinivas.
- **Shasank Reddy** - Confirmed he's finished (or nearly finished) his task and has raised the PR for #40. Ready to pick up a new issue; asked to stay behind. Folded into the step-functionality sub-team.
- **Suja Prabaharan** - Issue #53: Had a call Monday with Yashwanth and Rashmi to align on the backend approach. Currently coding; will test once done and update Yashwanth. Folded into the new BA-issues sub-team.
- **Pranay** - Confirmed the task Sid had assigned him is done and the PR is raised. Asked for a new issue.
- **Sameer Nagar** - Also asked for a new issue. Confirmed (in response to Sid's question) that he's also working as a full-stack developer on the GenAI/media team, covering frontend, backend, and microservices work there in addition to Backend Request. Folded into the step-functionality sub-team.
- **Srinivas** - Confirmed the notification-service demo is set up with a separate coordination group; he's now checking additional edge cases (including ones Kalpana covered in her demo) and expects to be done once that's verified. Named by Sid as lead of the new step-functionality sub-team.
- **Kush** - Finished the workflow/state-diagram task and raised the PR. Also raised a PR against the step-functionality issue but hasn't started actual work on it, since he hasn't been able to reach Rishab. Folded into the step-functionality sub-team.

#### **Team Restructure (announced this call):**
Sid split the team into two sub-teams:
1. **BA issues team**, led by Yashwanth. Members: Gaurav (BA #26), Prakriti (not on this call, Sid to inform her separately), Suja (#53), Shashank (BA #62).
2. **Step-functionality team**, a large cross-cutting feature (step functionality needs to be added across most existing APIs/features) currently owned by Rishab (India-based). Sid named Srinivas as team lead for this sub-team. New additions from this call: Megha, Tejaswi, Sameer, Kush, Pranay. Pradnya and Kabir were already working on this before today.

Sid is scheduling a handoff call with Rishab for tomorrow (08/20) so he can walk through what's done and what's left; everyone on the step-functionality sub-team is asked to join. After that, Srinivas and Sid will scope the remaining work into individual issues and assign them.

Rishab's availability, shared live on the call (times given in CST): Thursday 8:00 AM - 12:30 PM, Saturday 12:00 AM - 5:30 AM and 10:00 PM - 11:30 PM, Sunday same as Saturday. The group leaned toward Thursday around 12:30 PM CST (10:30 AM PT for the one Bay Area-based attendee). Sid will book the slot and share details in the group.

The team also agreed to keep coordinating in the existing Backend Request WhatsApp group rather than spin up a separate one for the step-functionality sub-team.

#### **Challenges/Blockers:**
- **Gaurav - AWS credential reset:** The IAM admin who originally provisioned his access has left the org. Sid to find out who's currently handling DevSecOps access, or Gaurav can ask Yashwanth about deploying with his credentials in the meantime.
- **Gaurav / #26 - needs updated table schema:** Needs the new request/requests table field details before he can update his entity classes and deploy to AWS.
- **Database - "create request" broken:** Table renames broke request creation; Yashwanth fixing it now, blocking testing for others until resolved.
- **Kush / step-functionality issue:** Has a PR raised but couldn't start real work since he hasn't been able to reach Rishab; resolves once tomorrow's handoff call happens.
- **Timezone gap with Rishab:** Same IST/US sync difficulty as prior weeks; the team is working around it by scheduling a fixed Thursday slot rather than ad hoc contact.

#### **Action Items:**
- **Siddardth:** Find out who now owns DevSecOps access requests and connect Gaurav (or have Gaurav go through Yashwanth for deploy credentials in the meantime); inform Prakriti she's on the new BA-issues sub-team; book the Thursday slot with Rishab and share the link/details in the group; work with Srinivas after tomorrow's Rishab call to scope and assign step-functionality issues to Megha, Tejaswi, Shasank, Sameer, Kush, and Kabir.
- **Gaurav:** Finish local testing on BA #26 today, deploy starting tomorrow, target Friday ETA; resume #47 once #26 is deployed; get updated table/field details to update entity classes for #26; resolve AWS credential reset.
- **Yashwanth:** Fix the "create request" flow broken by the table renames and share the full list of renamed tables/new fields with the group; assign new issues to Megha and Tejaswi; lead the BA-issues sub-team with Gaurav, Prakriti, and Suja.
- **Megha N / Tejaswi / Shasank Reddy / Sameer Nagar:** Stay available for Yashwanth to assign a new issue; join the step-functionality sub-team under Srinivas.
- **Suja Prabaharan:** Continue coding on #53 per the approach aligned with Yashwanth and Rashmi; test once done and report back to Yashwanth.
- **Pranay:** Awaiting a new issue assignment from Sid.
- **Srinivas:** Take over as team lead for the step-functionality sub-team; join tomorrow's Rishab handoff call; scope remaining work into issues with Sid afterward; finish verifying notification-service edge cases.
- **Kush:** Join tomorrow's Rishab handoff call; pick up step-functionality work once scoped.
- **All step-functionality sub-team members (Megha, Tejaswi, Shasank, Sameer, Kush, Kabir):** Confirm availability for the Thursday Rishab call once Sid shares the booked time.

</details>

<details>
<summary>Meeting - 08/12/2026</summary>

### Time:
- 2:55 PM – 3:22 PM CDT

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav (Bharat Jethwani), Yashwanth Kumar Chundru (Team Lead), Kush (ahir), Pradnya (Mandale), Megha N, Prakriti, Suja Prabaharan, Sameer Nagar, Shasank Reddy, Yaswanth Mullamuri (new recruit, going by "Venkat" going forward).


#### **Progress:**
- **Gaurav** - BA #26: Pinged Pallavi; she's working on sequence generators and said the delete portion will take more time - she'll notify Gaurav once it's done before he can move further. #47: Setup complete and development started; will meet with Rashmi today or tomorrow to confirm the exact output/enum structure the frontend dropdowns need before building further. ETA: before next Wednesday. Also asked (in place of Yashwanth, who is currently swamped) to review a PR - Yashwanth will connect with him separately on what to check before approving.
- **Kush** - Request flow / state diagram work: Finished the assigned task - traced the current dev branch against the older architecture history, read through the workflow, validated the draw.io and Miro files, and all test cases pass. Not yet pushed/committed; will raise the PR by EOD today. Sid asked Gaurav to combine review of Kush's PR with Prerna's PR once both are up.
- **Pradnya** - Needed clarification on which "Yashwant" to connect with (name collision between Team Lead Yashwanth and new recruit Venkat) - confirmed it's Team Lead Yashwanth Kumar Chundru. Assigned to connect with Yashwanth to scope and join the step-functionality mini-team (with Kush, Rishabh, and new member Kabir).
- **Megha N** - Issue #37: Started starter code setup - created a new local branch, setting up the Java code and running Swagger. Will follow up once done. No blockers currently; shared her GitHub ID in chat and was assigned #37 live on the call. Will post any blockers to the WhatsApp group going forward.
- **Prakriti** - Issue #46: Reported no progress since there was no context to work from. Yashwanth clarified that Pallavi added a new field, beneficiary ID, that Prakriti can use per the requirement - she's cleared to start. Yashwanth offered to help if issues come up.
- **Suja Prabaharan** - Issue #53: Got AWS access last week and looked into the API gateway. File attachment works via Postman but not through the UI - file isn't passing from frontend to backend, and she's unsure what's needed on the backend side. Had already contacted Rashmi before starting, who confirmed file attachment isn't implemented for UI uploads, but Suja hasn't gotten a follow-up response since. Also reached out to Yashwanth, who will check with Rashmi. Sid flagged this as one of the currently critical BA issues.
- **Sameer Nagar** - Was blocked trying to locate a Lambda function (related to pushing the demo volunteer list to SQS) referenced in old GitHub comments - too many functions to identify the right one. Sid checked with the PM lead, who confirmed this work is not part of the MVP release scope; Sid will assign Sameer a new issue instead.
- **Shasank Reddy** - Had a pending item from an earlier task; made no progress last week due to an interview. Already raised a PR but has a couple of things left to look into. Will give a further update Monday; confirmed with Sid that his ETA is this Friday (moved up from a tentative next Wednesday). Will loop in Yashwanth to review the changes and the PR once the pending work is done.
- **Yashwanth Kumar Chundru (Team Lead)** - "Other user" work is done, pending testing; will update Rashmi once verified. Step functionality (issue #64 scope): implementation done, needs thorough testing; will also update Rashmi. Currently leading three threads: the "other user" work (with Prakriti), the #64 step-function piece, and coordinating context on Suja's #53 issue with Rashmi. Separately flagged incoming changes to the request table that he needs to review and pass on to the team so they can update their queries - DB changes in progress.
- **Yaswanth Mullamuri ("Venkat")** - Raised a GitHub/repo access request with no response yet; dropped his GitHub ID to Sid via WhatsApp. Sid will follow up with the DevSecOps team today to get access created.

#### **Challenges/Blockers:**
- **Gaurav / BA #26:** Blocked on Pallavi completing the sequence-generator/delete work; no ETA yet from her side.
- **Gaurav / #47:** Needs Rashmi's confirmation on the exact output/enum structure before development can proceed.
- **Suja / #53:** File attachment not passing from frontend to backend on UI upload; initial contact with Rashmi went unanswered after her first reply. Called out as a currently critical BA issue.
- **Sameer Nagar:** Was chasing work (Lambda/SQS volunteer-list push) that turned out to be out of MVP scope - needs reassignment.
- **Yaswanth Mullamuri ("Venkat"):** GitHub/repo access request pending, no response yet.
- **Step-functionality team - timezone sync:** Rishabh and Kabir are both on IST, making sync difficult for the India-based portion of this work; Sid wants to build out a US-timezone subteam instead of continuing to rely on Rishabh alone.
- **Weekly Google Sheet compliance:** Only 4 people filled in last week's sheet. Sid needs this data complete and current - it's the documentation trail he's currently having to reconstruct manually (via MoMs and team meetings) to support a departing developer's relieving-letter/HR reference request, and it isn't sufficient as-is.

#### **Action Items:**
- **Siddardth:** Follow up with DevSecOps today to provision access for Venkat; assign Sameer Nagar a new issue by today/tomorrow; push the team to fill in the weekly Google Sheet (closes every Wednesday before standup) - reiterated to the whole team on this call; work with Yashwanth to stand up a US-timezone step-functionality subteam using freed-up Shashank and available Srinivas.
- **Gaurav:** Sync with Rashmi on #47's output structure today/tomorrow; target #47 completion before next Wednesday; review Kush's and Prerna's PRs together once raised; continue BA #26 pending Pallavi.
- **Kush:** Push and raise the PR for the request-flow/state-diagram work by EOD today; connect with Pradnya, Kabir, and Rishabh to divide the step-functionality work.
- **Yashwanth:** Connect separately with Gaurav on PR review criteria; connect with Rashmi and form the step-functionality mini-team (Kush, Pradnya, Kabir, Rishabh); pull contacts from Rishabh/Kabir to help Sid build a US-based subteam; follow up with Rashmi on Suja's #53 blocker; review the incoming request-table DB changes and communicate impact to the team; report back to Sid if he can't reach Rishabh so Sid can step in directly.
- **Pradnya:** Connect with Yashwanth to scope work on the step-functionality mini-team.
- **Megha N:** Continue starter code / Java / Swagger setup on #37; post any blockers to the WhatsApp group.
- **Prakriti:** Start on #46 using the new beneficiary ID field; reach out to Yashwanth if issues come up.
- **Suja Prabaharan:** Awaiting Yashwanth's follow-up with Rashmi on the #53 UI-upload/backend fix; escalate to Sid if no response.
- **Shasank Reddy:** Wrap up the pending item and deliver by this Friday; provide a Monday interim update; loop in Yashwanth for PR review once done.
- **Yaswanth Mullamuri ("Venkat"):** Await GitHub/repo access (Sid following up with DevSecOps today).

</details>

<details>
<summary>Meeting - 08/05/2026</summary>

### Time:
- 1:00–1:30 PM PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Kush, Krishna Kishore Katta, Gaurav, Pranay, Sameer Nagar, Shashank, Prakriti (Sharma), Yashvi, Venkat Yashwanth (new recruit),Pradnya, Yashwanth.

#### **Progress:**
- **Kush** - #1 (Request Workflow / State Diagram): Missed last week's call (back-to-back interviews). Has been reviewing the dev branch and recent commits against the request/API flow to understand the current workflow built by prior contributors. Not fully blocked — continuing to analyze the code and draft an initial workflow/state-transition diagram in parallel — but is waiting on access to a draw.io file and Google Drive folder (existing user-request-handler-service and new-user-request diagrams); access request submitted, no response yet. Sent Sid the drive link via WhatsApp. Sid suggested Kush also reach out to **Rishab** directly, who was originally assigned this state-diagram work, to ask what (if anything) he completed — *(note: team roster has Rishab marked as having left the org — worth confirming he's still reachable before Kush spends time chasing him down)*.
- **Krishna Kishore Katta** - Notification services: No blockers. Sid clarified a demo can't be given yet — Krishna needs to identify and contact the BA tagged to the issue, update them on progress, and coordinate on demo scheduling. Separately, working (unassigned to a numbered issue) on a "p_data check" API for another team — has AWS/Lambda-adjacent access via Gaurav's help, code is written, but the requesting team wants it deployed and exposed as an API rather than just code; plans to deploy and share it over the weekend, referencing the original ask in the group chat rather than a formal issue.
- **Gaurav** - Reassigned off issue #10 as POC: Sid informed Gaurav that Krishna has taken over notifications work on #10 and incorporated the previously-done work from a departed dev, so Gaurav is no longer POC there. Gaurav continues on his own BA #26 work with **Pallavi**. Picked up **#47** (the enum issue previously discussed with Pradnya, who Sid had said would be reassigned) since BA #26 is currently blocked — Sid assigned it live on the call; Gaurav to sync with Pradnya, who reportedly hadn't started anything on it yet. Also asked to verify **Pranay's** PR once raised, standing in for Yashwanth (Team Lead), who is currently swamped.
- **Pranay** - Docs work (likely #5, requirement doc, per last week's assignment): Reports the documentation is done and ready for PR. Has not yet raised the PR — will do so and notify Gaurav, who Sid has asked to review and close out the issue.
- **Sameer Nagar** *("Samish" in the raw transcript)* - #16: Confirmed he was handed this issue but the ticket has no documentation and a confusing assignment history (people added/removed with no context), so he doesn't know what's actually required. Sid will get a PM or BA to provide context and add it to the ticket; Sameer to ping Sid again by Friday if nothing comes through.
- **Shashank** - #40: Reviewed the existing implementation, made changes, and raised **PR #71**, linked to issue #40. Remaining piece: needs to confirm with **Ishan Jawade** how the request ID is validated against the authenticated/logged-in user — plans to close this out over the weekend. When directly asked, Shashank confirmed he has **not** actually been coordinating with Ishan on this issue despite being paired with him for support two weeks ago — he's been working it solo. No other blockers. Also raised confusion about the Monday/Wednesday split tracker update — Sid acknowledged the split (3-day chunk on Monday, 3-day chunk on Wednesday) was causing confusion and will simplify to a single weekly update, logged on Mondays covering the full prior week.
- **Prakriti** *(Sharma)* - Already gave her update (captured before this portion of the transcript). Sid asked her to stay in touch with Yashwanth (Team Lead) about a meeting scheduled for tomorrow with Rashmi — she's welcome to join directly (get the link from Yashwanth) or get the outcome relayed afterward. Escalate to Sid if Yashwanth doesn't respond.
- **Yashvi** - Scoped the issue she's on; needs to confirm with Yashwanth (Team Lead) whether she has enough context to proceed.
- **Venkat Yashwanth** *(new recruit)* - Onboarding: Introduced himself at the end of the call once other attendees had left. Comfortable on the Java side and volunteered to help there after a prior conversation with Rahul. Sid gave a verbal overview: Backend Request Microservices is one of two Java-based teams (alongside Volunteer) plus several Python-based Gen AI teams; ~80% of current effort is on the Java side given the 1.0 MVP push (originally targeted August 15, now delayed). Directed him to the test site (test-saayam.netlify.app) to explore the product. Filled out the GitHub access request form live on the call — team: "Backend Request Microservices," app: GitHub, repo: backend-request. Access expected in 24–48 hours; will be assigned the Getting-Started issue (**#37**) once it lands, then paired with an existing developer for the following week's call before taking on a standalone issue.

#### **Challenges/Blockers:**
- **Kush — pending drive/draw.io access:** Requested access to the diagram files needed for the state-diagram work; no response yet. Sid to chase down the access owner.
- **Shashank / #40 — stalled coordination with Ishan Jawade:** Despite being paired together for support, Shashank confirmed he hasn't actually connected with Ishan; the remaining validation-logic question is still open.
- **#16 (Sameer Nagar) — ticket has no documentation:** Needs PM/BA input before Sameer can meaningfully start.
- **BA #26 (Gaurav) — currently blocked:** Reason not detailed in this portion of the call; Gaurav shifted focus to #47 in the meantime.
- **Tracker update cadence — source of confusion:** Split Monday/Wednesday update structure is being retired in favor of one weekly Monday update.
- **Yashvi — needs Yashwanth's confirmation:** Scoped her issue but isn't sure she has enough to start; waiting on Team Lead sign-off.

#### **Action Items:**
- **Siddardth:** Chase down draw.io/Google Drive access for Kush; get PM/BA context added to issue #16 for Sameer Nagar; simplify the tracker to a single weekly (Monday) update and communicate the change to the team; follow up on GitHub access for Venkat Yashwanth and assign #37 once it lands; update roster to reflect "Venkat" as the preferred name/handle for the new recruit to avoid confusion with Team Lead Yashwanth.
- **Kush:** Continue analyzing the codebase and drafting the initial state-transition diagram; contact Rishab in parallel to check on his prior state-diagram work.
- **Krishna Kishore Katta:** Identify and contact the BA for the notifications issue, update them, and coordinate demo scheduling; deploy the p_data check API over the weekend and share it via the group chat thread.
- **Gaurav:** Continue BA #26 with Pallavi; pick up #47 and sync with Pradnya; review and verify Pranay's PR once raised.
- **Pranay:** Raise the PR for the docs work; notify Gaurav once submitted.
- **Sameer Nagar:** Wait for PM/BA context on #16; ping Sid again by Friday if nothing has come through.
- **Shashank:** Actually connect with Ishan Jawade this weekend to resolve the request-ID/auth validation question on #40; move to a single Monday tracker update going forward.
- **Prakriti:** Follow up with Yashwanth on tomorrow's meeting with Rashmi; escalate to Sid if no response.
- **Yashvi:** Confirm with Yashwanth whether she has enough context to proceed on her scoped issue.
- **Venkat Yashwanth:** Wait for GitHub access (24–48 hrs); ping Sid if it hasn't landed by Friday; explore the test site in the meantime.

</details>

<details>
<summary>Meeting - 07/29/2026</summary>

### Time:
- 1 pm to 1:40 pm PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav Bharat Jethwani, Prakriti Sharma, Srinivas Vasudevan, Suja Prabaharan, Shashank, Pranay, Ishan Jawade, Prathyush.

> **Note:** Async (WhatsApp, did not attend live): **Kush** (interview at 4 PM), **Yashwanth** (personal work — sent updates via Kush... via WhatsApp directly), **Sameer Nagar** (traveling).

#### **Progress:**
- **Gaurav Bharat Jethwani** - BA #26: PR from yesterday's session should be finished today; will pick up a new issue once it lands (none currently in queue). Reassigned to continue on **#10** as POC in the interim — Sid is trying to reach Linda or Pawan (former devs) for the original API; Rashmi confirmed the API was never sent to the frontend team or to her directly, so Gaurav can also check for existing branches or ask Rashmi directly. New scope surfaced on BA #26: delete currently works but only removes the request — Rashmi wants a "reason for deletion" column added, which will need a DB change; Gaurav to loop in Pallavi (DB) or Rashmi on that. Will also update Sid once he has more info on the #10/notifications handoff.
- **Prakriti Sharma** - BA #21 (Beneficiary/Admin Dashboard): New to the issue, requested context. Sid explained: she'll work under Yashwanth (Team Lead); currently blocked on an "Other User" field that needs to be added to the DB, which Yashwanth is handling on the backend side. Yashwanth was not on the call but has been told to reach out to her directly. Still doesn't have Slack access (email already shared with Sid — he'll follow up; team communication is on WhatsApp in the meantime while Slack access is rolled out gradually). Confirmed she already has Scrumban tracker access and has logged her issue there.
- **Srinivas Vasudevan** - #14: PR pushed to the test branch; code is done. Needs a quick walkthrough from Yashwanth on how Lambda functions are deployed (Yashwanth is currently packed, so Sid redirected him to Gaurav, who knows the deployment process — Srinivas to set up a call with him directly, escalate to Sid today if he can't reach him). Confirmed as POC for **BA #39** as well, since it falls under the same notifications work as #14. Also flagged two features he's working for Rao without formal GitHub issues: (1) a volunteer-match notification confirmation flow, and (2) a personal/address-data validation check on request creation. Sid asked him to get both formalized as real issues via Yashwanth/Rashmi so they can be tracked and added to the repo — one of the two is already functionally complete, so creating the issue would let it be closed out immediately.
- **Suja Prabaharan** - #53: Reviewed the issue, had questions, and reached out to Yashwanth, who is trying to get in touch with **Suraj** (departed dev who previously worked on this) to understand what was and wasn't completed. Sid confirmed the file-upload API itself is done and PR-tested; the remaining work is integrating it with the "Create Help Request" API (Rashmi's ask, since the upload API isn't meant to go directly to the frontend). Suja is also POC for **BA #27, #63, #65** — all three are blocked on this same integration, so finishing it in #53 resolves all three at once.
- **Shashank** - #40: Confused it for a BA issue at first ("BA 40") — clarified as our own repo issue #40, newly assigned Monday (Sid confirmed he forgot to notify him at the time). Sid recapped the tangled history: originally Prashanth's, then picked up by Rishab, then back with Prashanth, who couldn't determine what Rishab had completed and left it blocked. *(Note: this account has Rishab leaving the org — worth double-checking against the earlier confirmation that he's still in the org, just hard to reach on Slack.)* Shashank has taken it up from the existing branch rather than starting over; will fall back to a rewrite if that doesn't pan out. No current point of contact on the issue — can loop in Yashwanth for technical help, or the group generally.
- **Pranay** - #5 (requirement doc): Reviewing the codebase and Rao's existing comment on the issue for context. Can reach Sid, Rashmi, or Rao directly (including joining a daily scrum) for more clarity.
- **Ishan Jawade** - #37: Done, environment fully set up, has been asking for a new assignment (missed the last 2–3 calls — relocated to Texas). **Newly assigned to #40 alongside Shashank**, in a mentoring/support role — Sid asked him to pair up and help Shashank work through it. Still no Slack access (Sid following up). Got Scrumban tracker access this call after sharing his email; had already logged some prior updates there before formal access was confirmed.
- **Prathyush** - Onboarding: Joined the WhatsApp group this morning via HR; initially looked at the frontend/web-app team but found it oversubscribed (many volunteers, few open issues) and asked to join backend instead. Sid walked through the org structure (Java-based Request + Volunteer microservices vs. Python-based teams).

#### **Async Update (WhatsApp — did not attend live):**
- **Kush** - #1: Continuing to work on Request Workflow and State Diagram; will share updates as he has them. Missed the call for a 4 PM interview.
- **Yashwanth** *(Team Lead)*: Couldn't join (personal work). Will connect with Gaurav on the BA #26 PR. Confirmed for Suja: he's reached out to Suraj about #53 and will update her once Suraj responds.
- **Sameer Nagar**: Traveling, couldn't join. Setup is complete and he's ready for a new task — still needs to be told about the **#16** handoff from Sai Krishna Vinjamuri (open action item from last update).

#### **Challenges/Blockers:**
- **#10 / BA #41** — blocked on reaching Linda or Pawan (both departed) for the original API; Rashmi confirmed it never reached the frontend team or her. Gaurav is POC in the meantime.
- **BA #26** — new DB change needed (reason-for-deletion column); Gaurav to loop in Pallavi/Rashmi.
- **#53 / BA #27, #63, #65** — pending word from Suraj (departed) via Yashwanth on what was left incomplete.
- **#40** — no current point of contact given its tangled Prashanth/Rishab history; Shashank picking up from the existing branch with Ishan now supporting him.
- **Srinivas's two feature requests** — no formal GitHub issues yet, blocking proper tracking; needs Rashmi/Yashwanth to create them.
- **Prakriti, Ishan, and the new recruit** — all still missing Slack access; Sid is working through admin-access backlog to migrate the team off WhatsApp.
- Sid flagged he hasn't updated the team roster/tracker in ~2 weeks — updating it now (this ties to today's Saayam-Issue-Tracker.xlsx rebuild).

#### **Action Items:**
- **Siddardth:** Reach out to Linda or Pawan for the #10 API; follow up on Slack access for Prakriti, Ishan, and the new recruit; confirm the new recruit's name; assign the new recruit the Getting-Started issue once GitHub access lands; tell Sameer about the #16 handoff; update the team roster/tracker.
- **Gaurav:** Finish the BA #26 PR; continue as POC on #10 and BA #41; loop in Pallavi/Rashmi on the reason-for-deletion column.
- **Srinivas:** Set up a call with Gaurav for the Lambda deployment walkthrough; get his two feature requests formalized as real issues via Yashwanth/Rashmi.
- **Suja:** Continue integration work on #53; wait on Suraj's response via Yashwanth.
- **Shashank:** Continue #40 from the existing branch; loop in Yashwanth if technical help is needed.
- **Pranay:** Review #5 requirements; reach out to Rashmi/Rao or join a scrum call if unclear.
- **Ishan:** Pair with Shashank on #40; keep tracker updated going forward.
- **Yashwanth (async):** Connect with Gaurav on BA #26 PR; update Suja once Suraj responds; reach out to Prakriti on BA #21.
- **Kush (async):** Continue #1.
- **All developers:** Keep the Scrumban tracker updated weekly.

---

</details>

<details>
<summary>Meeting - 07/15/2026</summary>

### Time:
- 1 pm to 1:40 pm PST

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Kush, Pradnya Kadam, Gaurav Bharat Jethwani, Prakriti, Pranay, Shashank Reddy Pala, Srinivas Vasudevan, Suja Prabaharan, Yashwanth (Team Lead), Linda Sunil, Sameer.

> **Note:** Sid counted ~11 attendees live, with 2–3 dropping off after giving their update (standard for this format — no news beyond an update needed to stay). **Saikrishna Vinjamuri** did not attend (out of town) and sent a WhatsApp update instead. **Prashanth has left the organization** this week — his two issues (#40, #47) were reassigned live on this call. **Linda Sunil** is also leaving the organization this week; handoff items below.

#### **Progress:**
- **Kush** - BA #29 (Healthcare & Well-being): Completed the backend implementation on his feature branch — additional-info persistence, validation, and unit tests — with build and tests passing. Blocked reaching the BA point of contact (previous contact unresponsive on Slack). Sid checked the updated BA tracker and determined BA #29 isn't actually Request-microservice scope — no active dev needed from our side on the reported bugs/label mismatch. **Kush is off BA #29**; Yashwanth to assign him a new backend issue after the call.
- **Pradnya Kadam** - #34: Reported resolved; texted Rashmi, who is doing a thorough end-to-end check. Reassigned to **#47** (Prashanth's, following his departure). Context: Prashanth was originally assigned #47 ~2–3 months ago, took a 3–4 week leave, and during that window Rishab (still in the org, just hard to reach — not on Slack) apparently did some work on it; Prashanth resumed afterward but couldn't tell what Rishab had completed. Pradnya is to contact **Rishab** (Sid sharing contact) to confirm what's actually implemented — scope, API status, frontend integration — and confirm with **Rashmi** whether the work is done or still pending, then post the update in the group. Also updated the Scrumban tracker Monday; will update again tomorrow (7/16).
- **Siddardth** - #40 (Prashanth's other issue, previously confirmed done and held in Testing for code coverage): Taking this on personally — will have the close-out conversation with Rishab directly rather than routing it through a dev, given Prashanth's departure.
- **Gaurav Bharat Jethwani** - BA #26: Completed deployment over the weekend; Rashmi confirmed frontend integration is working. Now blocked committing to his own branch / raising the PR — has support lined up for tomorrow (~10 AM). Still no Slack access (registered by email only) — Sid to follow up on access; will try reaching him on WhatsApp in the meantime.
- **Prakriti** - Getting-Started/repo setup: Done. Awaiting a new issue once Sid finishes reviewing the open-issues backlog.
- **Sameer**: Wants to contribute to Request MS alongside Volunteer MS. GitHub access confirmed live on the call (handle sounds like "samidnagar-hub" — needs spelling confirmation); assigned the Getting-Started onboarding issue.
- **Pranay** - Getting-Started: Done (completed last week per Krishna's direction in the Slack group). Awaiting a new assignment. Still has no AWS access despite submitting the access form twice — second submission only yielded GitHub access. Shashank to share his AWS-access contact with him.
- **Shashank Reddy Pala** - BA #65: Deployment blocked on a forgotten AWS passcode; Aishwarya is helping reset it. Has the deployment flow from Gaurav and expects to proceed once unblocked.
- **Srinivas Vasudevan** - #14 + Notification Service (new, spec-only, no issue filed yet): Connected with Linda, who has a branch with a working fix; will reconcile his own version of the #14 code and make sure the right/consolidated version is in the PR before Linda leaves the org this week. Working the Notification Service directly from specs Yashwanth gave him.
- **Suja Prabaharan** - #31: Earlier access issue resolved; created a new branch and is actively working it. ETA: before next week's call.
- **Yashwanth** *(Team Lead)* - BA #64 / AWS Step Function: Still blocked — the function is taking longer than expected; discussing with Rashmi. Sid offered extra developer support: Pranay, the new cross-team contributor, and Prakriti are available now; Shashank and Gaurav will be available once they clear their current work.
- **Linda Sunil** - PR #66: Confirmed it already contains both the #14 code and the Notification Service code — Srinivas's branch is based off it, so no separate PR is needed. Sid confirmed she's leaving the org this week; shared **Kirti Madhuri's** (HR) contact for the relieving letter, and will arrange two recommendation letters — one from Sid, one from Rashmi (whoever Linda has worked with more closely).

#### **Async Update (WhatsApp — did not attend live):**
- **Saikrishna Vinjamuri** - #16: Working on the Request Volunteers functionality and sending volunteer info to SQS. Still waiting on AWS access.

#### **Challenges/Blockers:**
- **Kush** — blocked reaching the BA #29 point of contact; resolved by confirming the issue isn't actually our scope.
- **Gaurav** — blocked on branch/PR mechanics for BA #26; support scheduled for tomorrow. Also still lacks Slack access.
- **Shashank** — blocked on a forgotten AWS passcode; Aishwarya assisting.
- **Yashwanth** — BA #64 Step Function still blocked; working with Rashmi, extra dev support offered.
- **Pranay** — AWS access still pending after two form submissions.
- **Prashanth departed the org this week** — #40 (Sid handling Rishab close-out) and #47 (reassigned to Pradnya) both need handoff.
- **Linda Sunil departing the org this week** — #14 handoff to Srinivas in progress; relieving letter and recommendations in motion.
- **13 issues sitting in "Requirements" status** — Sid flagged these still need scoping; to check with Rashmi whether they need PM support or are already resolved/duplicates.

#### **Action Items:**
- **Siddardth:** Loop in Yashwanth to assign Kush a new backend issue; share Rishab's contact with Pradnya; personally follow up with Rishab on #40 close-out; chase Gaurav's Slack access (try WhatsApp meanwhile); assign Prakriti a new issue after the open-issues review; confirm the new cross-team contributor's name and add both her/him and Pranay to the team roster and tracker; share Kirti Madhuri's HR contact with Linda and line up her two recommendation letters; check with Rashmi on the 13 unscoped Requirements-column issues.
- **Yashwanth:** Assign Kush's new backend issue; continue troubleshooting BA #64 with Rashmi; pull in Pranay / the new contributor / Prakriti if extra hands are needed.
- **Pradnya:** Confirm #34 closure with Rashmi; contact Rishab and Rashmi on #47 status; post findings in the group.
- **Gaurav:** Get PR/branch support tomorrow; keep pushing BA #26 toward merge.
- **Srinivas:** Get Linda's #14 branch (or push his own) before she leaves; confirm Notification Service scope against specs.
- **Shashank:** Finish the AWS passcode reset with Aishwarya; share his AWS-access contact with Pranay.
- **Suja:** Continue #31; ETA before next week's call.
- **All developers:** Submit email for Scrumban tracker access if not already done; keep the tracker and timesheets updated weekly.

---

### Process Reminder — Attendance & Timesheets
*Sid's closing announcement, covered live:*
1. Attendance is being enforced strictly going forward — **missing two consecutive team meetings without notice risks removal from the org**, with HR involvement (formal letters, etc.). Message Sid or update the tracker directly if you can't make a call.
2. **Timesheets are mandatory** — they're the primary proof of contribution for relieving letters and recommendation requests (checked against the tracker/tracker hours).
3. Scrumban tracker (Google Sheet) access: only 3 people had requested it as of this call — everyone else should drop their email in the group or request access directly.
4. **DB heads-up** (team note, speaker unclear from audio): the DB team is updating tables — avoid using the `user_notification_status` table for now.

</details>

<details>
<summary>Meeting - 07/08/2026</summary>

### Time:
- 1:00 PM – 1:50 PM PDT

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav Bharat Jethwani, Pradnya Kadam, Linda Sunil, Srinivas Vasudevan, Ishan Jawade, Shashank Reddy Pala, Krishna Katta (BA Exec Lead — joined mid-call), Bhavesh (prospective new joiner, undecided on team), Pranshu Swaroop (Volunteer Microservices — attended by mistake).

> **Note:** Yashwanth (Tech Lead) was absent — Cisco interview rounds this week; confirmed via WhatsApp that AWS Step Function work (BA #64) will be ready by Friday 7/10. Meeting ran long due to Krishna's cross-team/executive-prep discussion; the planned Scrumban process announcement was posted to WhatsApp afterward instead of covered live.

#### **Progress:**
- **Gaurav Bharat Jethwani** - BA #26: Met with Yashwanth, who walked him through the deployment process. Hit a new error after applying Yashwanth's fix; pinged Yashwanth today and is waiting on a reply. Also asked by Yashwanth to help Shashank with his deployment once unblocked. Hasn't been able to sync with Dharmik (out last week for a move) but sent him the recorded walkthrough; will loop him in when helping Shashank.
- **Pradnya Kadam** - #34 (reassigned from #58): Missed last week's meeting (interview). Posted in the group that she was working #58; Rashmi confirmed it was already resolved (by Jahnvi), so she was moved to #34 and worked it over the weekend. Now blocked raising a PR — passes local testing but fails PR checks; confirmed this is a different issue than the branching problem she hit on #17 (resolved earlier with Amandeep's help). Yashvi is also assigned to #34; Pradnya will check if Yashvi hits the same issue before escalating.
- **Linda Sunil** - #14: Hit a blocker and wasn't sure who to route it to; Srinivas fielded part of the question live, but one item (see Srinivas below) needs Yashwanth or Rashmi.
- **Srinivas Vasudevan** - #14 (supporting Linda): Raised an open question on the right way to handle the migration — pushing a build to Lambda / migrating the Postgres DB with schema changes — wants to make sure it's done correctly before proceeding, will take it to Yashwanth and Rashmi. Also flagged that fully closing #14 needs frontend (web app repo) changes the team doesn't have access to; Siddardth reconfirmed the standard handoff: backend PR → team lead review → push to test branch → Rashmi (frontend) integrates, with a designated point-of-contact per issue. Per Rao's code-coverage requirement, issues generally stay in "Testing" status rather than closing immediately after the backend PR lands.
- **Ishan Jawade** - #37: Completed the onboarding task last Saturday and posted it in the group. Ready for a new task assignment.
- **Shashank Reddy Pala**: Was waiting on Gaurav for help with his deployment issue; Gaurav is stuck on the same problem. Plan is to get on a call together regardless and troubleshoot, and wait for Yashwanth's availability if needed.

#### **Misrouted / Not Our Team:**
- **Pranshu Swaroop** - BA #19 (Tour Dashboard), Volunteer Microservices: Work is complete, but blocked raising a PR from his fork due to a repo permissions/admin issue; has been pinging Slack without response. Clarified this is a Volunteer Microservices issue, not Backend Request — redirected him to Renuka Challa (BA Lead) on Slack for the PR-access issue, and to his own team's PM/lead for status tracking, since Siddardth has no access to that repo.
- **Bhavesh** (prospective new joiner): Graduated Arizona State University, joined Saayam 7/2, background in Android app development. Found today's meeting via Slack but had only just been added to the WhatsApp group (~1 hour prior) with no message history. Siddardth explained the org structure (Java-based: Request + Volunteer Microservices; Python-based: several teams including data analytics/GenAI) and noted the Java-based teams currently need the most help. Krishna encouraged him to take a few days to decide which team fits before committing to an onboarding task, and pointed out his software background transfers regardless of language given current LLM-assisted tooling. Directed to join Rao's daily 10 AM PDT org-wide scrum call to get oriented.

#### **Cross-Team / Executive Update (Krishna Katta, BA Exec Lead):**
Krishna joined mid-call to raise the delay on Rao's 4 priority APIs (~4 weeks behind) and push for a demo this week:
1. Wants a concrete demo date (targeting Thu 7/9 or Fri 7/10) showing the 4 priority APIs' rough functionality to Rashmi and QA.
2. Requested a Postman collection wrapping the 4 APIs so he can test request creation directly, independent of frontend integration.
3. Flagged tomorrow's 9 AM executive meeting — asked Siddardth to prepare and present a status snapshot per API (status, owner, due date), in a corporate-style readout.
4. Raised a longer-term (non-action) idea to eventually merge Request and Volunteer Microservices into one team given capacity constraints — no decision made.
5. Encouraged the team, especially new volunteers, to proactively ask for short help sessions (himself, Rao, or teammates) rather than staying stuck silently.

#### **Challenges/Blockers:**
- **Gaurav — BA #26 deployment still blocked.** New error after Yashwanth's fix; awaiting reply. Yashwanth's availability limited this week (Cisco interviews).
- **Pradnya — blocked raising PR on #34.** Passes local testing, fails PR checks; escalating to Yashvi/Rashmi/Yashwanth if unresolved.
- **Shashank — blocked on the same deployment issue as Gaurav**, both waiting on Yashwanth.
- **Linda/Srinivas — open technical questions on #14** (DB migration approach, frontend/web-app repo access) need Yashwanth or Rashmi.
- **Demo readiness** — Krishna flagged the 4-priority-API demo has slipped ~4 weeks; needs a firm date and a Postman collection this week.
- **New joiner routing gap** — Bhavesh was without WhatsApp access or clear direction for nearly a week after joining 7/2.
- **Process update delivered async** — meeting ran long; Scrumban rollout was posted to WhatsApp after the call rather than covered live.

#### **Action Items:**
- **Siddardth:** Confirm a demo date with Yashwanth for Krishna (targeting Thu 7/9 or Fri 7/10); prepare the exec-meeting snapshot (status/owner/due date per API) for tomorrow's 9 AM meeting; put together the Postman collection for the 4 priority APIs; assign Ishan a new task; follow up on Gaurav's deployment blocker; redirect Pranshu to Renuka Challa + his own team PM; point Bhavesh to Rao's 10 AM scrum call.
- **Yashwanth (via WhatsApp):** Reply to Gaurav on the BA #26 deployment error; deliver the AWS Step Function workflow (BA #64) by Friday 7/10; confirm demo readiness/date.
- **Gaurav:** Continue troubleshooting BA #26 with Yashwanth; pair with Shashank on his deployment; reconnect with Dharmik.
- **Pradnya:** Check with Yashvi on the #34 PR issue; escalate to Rashmi/Yashwanth if it persists.
- **Shashank:** Pair with Gaurav on deployment; await Yashwanth's availability if still stuck.
- **Linda:** Await Yashwanth/Rashmi response on #14 blockers.
- **Srinivas:** Post the migration and frontend-access questions for #14 in the group, tagging Yashwanth and Rashmi.
- **Ishan:** Await new task assignment.

---

### Process Update — Scrumban Rollout
*Not covered live due to time; posted to the team WhatsApp group same day. Full detail: [[Scrumban Approach wiki](https://github.com/saayam-for-all/proj/wiki/Scrumban-Approach)](https://github.com/saayam-for-all/proj/wiki/Scrumban-Approach).*
1. Developers pull their own next task from To-Do rather than being assigned.
2. One task in progress per developer at a time.
3. Reporting moves to two fixed weekly touchpoints — Monday (Thu–Sat) and Wednesday (Mon–Wed) — instead of ad hoc updates.
4. Blockers and aging tasks are to be raised in the group promptly; unreachable volunteers across 2 consecutive updates may have their ticket reassigned.
5. Sprint Review every two weeks to check what shipped.

</details>

<details>
<summary>Meeting - 07/01/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PDT

### Project Manager's:
- Siddardth, Giritej (Co-PM)

### Attendees:
- Siddardth, Yashwanth Kumar Chundru (Tech Lead), Kush Jayesh Ahir, Gaurav Bharat Jethwani, Dharmik Patel, Shashank Reddy Pala, Suja Prabaharan (dropped early), Ishan Jawade (first standup — assigned #37 during call), Prakriti (new), Renuka Challa (BA Exec Lead — joined mid-call for cross-team coordination discussion).

> **Note:** Weekly progress + onboarding + BA cross-team coordination standup. Two new joiners onboarded during the call (Ishan and Prakriti); Saket also joined the WhatsApp group yesterday. Renuka Challa (BA Exec Lead) joined mid-call to discuss the recurring BA ↔ microservice coordination gap. **Critical flag: Pradnya Kadam has missed three consecutive standups (6/17, 6/24, 7/1) with no responses** — blocking Prashanth on #40 DB credentials and unresponsive on her own #58. Absent (per WhatsApp updates or no reply): Pradnya, Prashanth, Linda, Sai Krishna Vinjamuri (out of town), Srinivas Vasudevan (assessment during call), Dev Patel, Yashvi Navadia.

#### **Progress:**

- **Suja Prabaharan** *(dropped early — pre-updates)* - #37 (complete), awaiting next issue — Completed getting started. Interview rescheduled to **Friday 7/3**; then out of town Mon 7/6 through Wed 7/8. Available to resume Thursday 7/9. Sid to assign via WhatsApp; Suja will pair with an active developer once back.

- **Yashwanth (Tech Lead)** - #46 (Others Request), BA #64 (stepfunction), review backlog — Two updates: (1) Last week was busy with interview, no time on the pending PR reviews; will clear the backlog this week. Ran deployment walkthrough with Gaurav; call with Shashank pending scheduling. (2) **Sunday 6/29: connected with Rishab Muzhangathu**, who gave a brief description of step function. Yashwanth now going through the AWS Step Functions documentation and will start work on BA #64. Sid asked him to reach out to Prashanth about the #40 blocker (Pradnya database credentials) — Yashwanth to see if it's actually a deployment issue vs credentials.

- **Kush** - BA #29 (Healthcare & Wellbeing) — Reached out to Bhavna Shree Kaki; understanding scope. Started work. Target: complete by next week (7/8). Will share ETA with Bhavna; will flag any blockers in the group.

- **Dharmik Patel** - #37 done; pairing with Gaurav on BA #26 — Moved states last week (couldn't attend the 6/24 meeting). **Now has AWS credentials.** In touch with Gaurav; the branch share was delayed because of a permission issue Gaurav is resolving. Missed the AWS deployment session on Monday. Will schedule a new sync with Gaurav.

- **Gaurav** - BA #26 (deploying), #10 wrap-up — Met with Yashwanth 1-on-1, got AWS credentials and full deployment walkthrough. Recorded the session; will share with Dharmik. Ran into an issue: pushed fresh code to an old branch — Yashwanth advised switching to a new branch. Created the new branch but is currently **unable to commit into it**; will resolve with Yashwanth. **Target: deploy BA #26 tonight or by tomorrow (7/2).** Will walk Dharmik through the deployment as part of the flow; ready for new issue by Friday 7/3.

- **Shashank** - BA #65 (PR raised, awaiting deployment review) — Tried to schedule with Yashwanth for the PR review + deployment last week; no common window. Target: schedule and complete by this weekend.

- **Ishan Jawade** *(first standup)* - #37 (just assigned) — Still waiting for Slack access; had not received the getting-started assignment yet. **Sid assigned #37 in the meeting**; Ishan confirmed he received the notification. GitHub access is confirmed. Slack access still pending — Sid to follow up with the access team. Ishan to complete #37 by Friday 7/3; reach Yashwanth, Sid, or the WhatsApp group for setup help.

- **Prakriti** *(new)* - No access yet; GitHub form to resubmit — First standup. Filled the GitHub access form ~1 week ago but never got GitHub access. GitHub ID: **prakriti31**. Sid re-sent the access form link in the WhatsApp group with instructions to select "GitHub access" this time. No Slack access yet either. Blocked on both until forms resubmitted.

- **Sai Krishna Vinjamuri** *(WhatsApp update, absent — out of town)* - #37 (setup complete), awaiting next — Completed the beginner setup. Open to new task assignment. Will not be in today's call.

- **Srinivas Vasudevan** *(WhatsApp update, absent — assessment during call)* - #14 + two Rao-priority APIs — Has been working on **issue #14** and also on **two new APIs that Rao requested targeting the Volunteer Microservice**. Pushing the #14 branch today and will post fix details in the group. Sid to confirm scope of the two Rao APIs with Yashwanth (may need coordination with Volunteer Microservice team).

- **Linda Sunil** *(WhatsApp update, absent)* - #14 (paired with Srinivas) — No update this week; will share ETA soon.

- **Saket** *(WhatsApp, new — joined 6/30)* - No assignment yet — Joined Saayam yesterday and was added to the backend WhatsApp group. Wants to join the team. Sid to onboard via the standard flow (GitHub access form → #37 → pair with active dev).

- **Absent, no update this week:**
  - **Prashanth Salunkke** — still blocked on Pradnya for DB credentials on #40. Third week carry-over. Yashwanth to reach out to unblock.
  - **Pradnya Kadam** — **3rd consecutive missed standup** (6/17, 6/24, 7/1). No responses on DB credentials for Prashanth. Sid to escalate this week.
  - **Dev Patel** — no update.
  - **Yashvi Navadia** — no update; had been slotted to pair with Pradnya per 6/24 assignment.

#### **Cross-Team Coordination — BA ↔ Microservices (Renuka Challa, BA Exec Lead)**

Renuka joined mid-call to discuss a recurring issue the BA team is facing: **BAs cannot identify which microservice (Request, Volunteer, or Python-based) owns their issue**, which causes them to chase multiple team POCs looking for the right developer.

Sid's suggestions:

1. **Map BA issue numbers to Request + Volunteer microservice issue numbers.** Example: BA #21 → Request #53 → Volunteer #48 (each dashboard / API touches multiple team repos but the underlying feature is the same). A shared mapping would let BAs go straight to the right microservice.
2. **Clear stale assignees from GitHub issues.** Many backend issues still have 1-2 year old assignees (people who left the org) listed alongside the current owner, so BAs can't tell who is actually working on the issue. Keep only the current active assignee.
3. **Team lead sync.** Get the Request Microservice lead (Yashwanth), the Volunteer Microservice lead, Rashmi (Frontend / DoE), and the BA leads together for a one-time coordination + then a recurring cadence. Would unblock the "who owns this?" problem.
4. **Use GitHub as the single source of truth for status.** If assignees are current, anyone (including Rao, BA leads, Renuka) can tag the assignee in the issue directly for status — no need to hunt via Slack/WhatsApp.

Renuka to follow up with Rashmi on the developer mapping and cross-team coordination cadence. Renuka also confirmed the BA repo has ~60 issues but only a subset overlap with Backend Request (mostly the create-help-request features + dashboards).

#### **Challenges / Blockers:**

- **P0 — Pradnya Kadam: 3rd consecutive miss.** Blocks Prashanth #40 (DB credentials) and status of her own #58 unknown. **Sid to escalate directly this week** (WhatsApp DM → if no response, escalate to Jeevan).
- **P0 — Prashanth #40 still blocked.** Carry-over from 6/17. Yashwanth to reach out to Prashanth to clarify whether the blocker is DB credentials or a deployment issue.
- **P1 — Gaurav commit issue on new branch.** Fresh code pushed to old branch by mistake; created new branch but cannot commit. Will resolve with Yashwanth.
- **P1 — PR review backlog.** Still pending: #49 (Edit Request), #58 (Pradnya — Get Request Details), #17 (Pradnya — CRUD comments), #10 (Linda — merged follow-up), #33 (Kush — PR should be up), #59 (Yashwanth). Yashwanth to clear this week.
- **P2 — New joiner access.** Prakriti (no GitHub, no Slack), Ishan (Slack pending), Saket (no access yet). Sid to escalate to access team.
- **P2 — Srinivas working on two undocumented Rao-priority APIs** targeting the Volunteer Microservice. Sid to confirm scope with Yashwanth; may need Volunteer Microservice team coordination.

#### **Action Items:**

- **Siddardth:** Escalate Pradnya (3rd miss) directly this week; nudge her on Prashanth's DB credentials; onboard Saket via standard flow (form → #37); re-send GitHub access form to Prakriti; follow up with the access team on Ishan and Prakriti's Slack; assign Suja an issue via WhatsApp; confirm the two Rao-priority APIs Srinivas is working on with Yashwanth; connect Renuka Challa with Rashmi for the BA developer-mapping discussion.
- **Yashwanth Kumar Chundru:** Clear the PR review backlog (#49, #58, #17, #10, #33, #59) this week; reach out to Prashanth on the #40 blocker (verify if DB credentials or deployment issue); help Gaurav resolve the commit issue on the new BA #26 branch; schedule the deployment review call with Shashank this weekend; go through AWS Step Functions docs and start BA #64; verify Srinivas's two Rao APIs scope.
- **Kush Ahir:** Continue BA #29; share ETA with Bhavna Shree Kaki; flag blockers in the group; target completion by next week (7/8).
- **Gaurav Jethwani:** Resolve the commit issue with Yashwanth; deploy BA #26 tonight or by tomorrow (7/2); share the recorded deployment walkthrough with Dharmik; onboard Dharmik on the deployment flow; message the group when deployment is done; take next priority issue from Friday 7/3.
- **Dharmik Patel:** Reach Gaurav to schedule branch share + deployment walkthrough (with recording); complete BA #26 pairing.
- **Shashank Reddy Pala:** Schedule the deployment review call with Yashwanth for this weekend; complete BA #65 PR merge + deployment.
- **Ishan Jawade:** Complete #37 by Friday 7/3; reach out for help if blocked.
- **Prakriti:** Re-submit the GitHub access form (select "GitHub access"); flag if no response within 24 hours.
- **Saket:** Fill GitHub access form (Sid to share); once access lands, take #37.
- **Sai Krishna Vinjamuri:** Await next issue assignment from Yashwanth.
- **Srinivas Vasudevan:** Push #14 branch today; post fix details in the group; confirm the two Rao-priority APIs scope with Yashwanth.
- **Linda Sunil:** Share ETA on #14 by end of week.
- **Prashanth Salunkke:** Coordinate with Yashwanth on the #40 blocker; clarify DB creds vs deployment issue.
- **Renuka Challa (BA Exec Lead):** Follow up with Rashmi on developer mapping + cross-team coordination.

---

### Process Clarification — Mutual Interview Coverage (Sid ↔ Yashwanth)
*Communicated by Sid at the end of the meeting:*

Given the current job market ("sudden interview surprises"), Sid and Yashwanth agreed to a mutual coverage arrangement:

1. If Sid has an interview or personal conflict, Yashwanth can run the standup + assignments.
2. If Yashwanth has an interview, Sid can cover technical routing to Rashmi.
3. Notify each other in advance so the standup runs without gaps.

Extended to the full team: if anyone has an interview or personal conflict, message Sid in advance — schedule can be adjusted.

</details>

<details>
<summary>Meeting - 06/24/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PDT

### Project Manager's:
- Siddardth, Giritej (Co-PM)

### Attendees:
- Siddardth, Yashwanth Kumar Chundru (Tech Lead), Gaurav Bharat Jethwani, Kush Jayesh Ahir, Linda Sunil, Srinivas Vasudevan, Sai Krishna Vinjamuri, Saquib Baig (cross-team — Data Engineering), Rashmi Bilaskar (joined mid-call for technical guidance).

> **Note:** Weekly progress + issue assignment standup. Yashwanth's first standup as Tech Lead — drove all new issue assignments based on the priority list Sid shared in advance. Major wins: Kush completed #33 (Lambda deployment) and Gaurav completed BA #26 APIs (delete + additional details + unit tests). Rishab Muzhangathu confirmed Friday 6/26 sync with Yashwanth on stepfunction (unblocks BA #64). Saquib Baig from Data Engineering joined as cross-team contributor and was assigned #37. Pradnya, Shashank, Suja, Dharmik, Ishan, Prashanth, Dev Patel, and Yashvi Navadia were absent; assignments for absent devs will be communicated via the WhatsApp group.

#### **AWS Deployment Walkthrough (Yashwanth)**

At Rashmi's request, Yashwanth opened the meeting with a quick AWS deployment process walkthrough for the team. The steps:

1. Finish local development and testing
2. Create a JAR file
3. Raise access for three AWS services: **S3 bucket, Lambda, API Gateway**
4. Upload JAR to S3 (mandatory if >50MB; recommended even if smaller)
5. Wire up via Lambda and API Gateway

Yashwanth offered to do live demos with anyone deploying for the first time — direct DM him to set up a call.

#### **Progress:**

- **Gaurav** - BA #26 — Delete API + GET additional details API complete. Local testing done. **Wrote unit test cases today; all passing.** Ready for AWS deployment. First-time deployer — will fill AWS access form (S3 + Lambda + API Gateway) and pair with Yashwanth on the PR + deployment. Dharmik reached out over the weekend; Gaurav will share the code so Dharmik can review changes async. Plan: when Gaurav syncs with Yashwanth for deployment, Dharmik will join the call to learn the flow.

- **Kush** - #33 (resolved), BA #29 (newly assigned) — **Completed #33 yesterday (6/23).** Lambda deployment finished, integrated secure DB config via parameter store, resolved startup issues, smoke-tested the Lambda, verified DB connection, tested read-only API routes successfully. Code pushed to GitHub; PR to be raised today. **Newly assigned BA #29** (Healthcare & Wellbeing). POC: Bhavna Shree Kaki. Kush to reach out to her to clarify scope.

- **Yashwanth** - Issue #46 (Others Request flow, in progress), BA #64 (stepfunction, Friday sync) — Local testing complete on #46. Currently blocked on AWS permission issues; coordinating with Rashmi. Once permissions are resolved, will hand to Rashmi for testing and close the issue. BA #64 unblocking: Rishab Muzhangathu confirmed Friday 6/26 sync; Yashwanth to prep questions and invite anyone interested. Confirmed during discussion that **#31 is a duplicate of #46** (Yashwanth covers both via the Others Request work). Also flagged a follow-up: the all-requests API needs to expose additional fields from the request table (creator ID, beneficiary ID, possibly lead volunteer ID) for the Request Details page.

- **Sai Krishna Vinjamuri** - #37 — Working through the getting started issue. ETA: completion by EOD today. No blockers. Will text the group if anything comes up; available for new issue starting tomorrow.

- **Srinivas Vasudevan** *(no spoken update; assigned new issue)* - #14 (paired with Linda) — Picked up from Yashwanth's priority list.

- **Linda Sunil** *(no spoken update; assigned new issue)* - #14 (paired with Srinivas) — Picked up from Yashwanth's priority list. ETA by next standup.

- **Saquib Baig** *(cross-team, Data Engineering)* - #37 — Joined the team after reaching out to Yashwanth via Krishna Kishore Katta. Has bandwidth to help the Java team. Yashwanth shared the initial setup info; Saquib will complete #37 (getting started) first, then Yashwanth will assign him a priority issue from the list.

- **Pradnya Kadam** *(absent — assignment to be communicated via group)* - BA #64 OR add-fields-to-request-API (Yashwanth's call), paired with Yashvi Navadia — Yashwanth to pick between the stepfunction work and the add-fields-to-request-API and update Pradnya in the WhatsApp group. Yashvi Navadia (new joiner who completed #37) will pair with Pradnya regardless of which one Yashwanth selects.

- **Shashank Reddy Pala** *(absent — appointment; covered via WhatsApp 6/23)* - BA #65 (done, ready to merge) — Shashank reported BA #65 is complete and ready to merge. Sid asked him to connect with Yashwanth for the deployment + PR review.

- **Other absentees with prior context (WhatsApp updates 6/17 → 6/24):**
  - **Suja Prabaharan** — preparing for Friday interview; resumes Monday 6/30
  - **Dharmik Patel** — moving; pairing with Gaurav async per plan
  - **Prashanth Salunkke** — still blocked on Pradnya for DB credentials on #40; Sid to nudge Pradnya
  - **Ishan Jawade, Dev Patel** — no update

#### **Decisions / Kanban Cleanup (with Rashmi)**

During the assignment discussion, Rashmi joined and confirmed several issues that should not have been on the active priority list:

| Issue | Decision | Reason |
|---|---|---|
| #34 | Move to **Testing** | Already done; was a 2025 task — DB schema + create help request UI changes are live |
| #41 | Move to **Testing** | Already done; create method + categories + additional info covered |
| #27 | Move out of P1, into **TODO / general** | Old practice task for Lambda deployment; not a real feature issue |
| #31 | Mark as **duplicate of #46** | Both cover the "create help request for another user" flow; Yashwanth working on #46 |
| #16 | Yashwanth to verify | Possibly related to notifications; status TBC |
| #57 | Already CLOSED (confirmed last week) | — |

#### **Challenges / Blockers:**

- **Gaurav — AWS access pending.** Filling the access form for S3 + Lambda + API Gateway today. **Note for form owner:** the form is missing "API Gateway" as a checkbox option; Gaurav will write it in the "other" field. Form should be updated.
- **Yashwanth — AWS permissions for #46.** Coordinating with Rashmi to resolve.
- **Pradnya unresponsive on DB credentials.** Blocking Prashanth's #40 PR (WhatsApp 6/23). Sid to escalate today.
- **PR review backlog.** Existing PRs awaiting review: #49 (Edit Request, deployed), #58 (Pradnya — Get Request Details), #17 (Pradnya — CRUD comments), #10 (Linda — merged but follow-up), #33 (Kush — PR landing today), #59 (Yashwanth — own PR). Yashwanth to triage as Tech Lead and figure out the right review flow between QA, PR, and team lead.

#### **Action Items:**

- **Siddardth:** Update Pradnya in WhatsApp group on her new assignment (BA #64 step function OR add-fields-API per Yashwanth's pick + paired with Yashvi); nudge Pradnya on DB credentials for Prashanth #40; share Rishab Muzhangathu's Friday sync link with anyone who wants to join; coordinate Kanban cleanup with Yashwanth post-meeting; flag API Gateway gap in the AWS access form to form owner.
- **Yashwanth Kumar Chundru:** Resolve AWS permissions for #46 with Rashmi; sync with Rishab Friday 6/26 on stepfunction; review backlog of pending PRs (#49, #58, #17, #10, #33, #59) and define the QA/review flow; pair with Gaurav on BA #26 PR + deployment; help Kush close out #33 PR; decide Pradnya's assignment (BA #64 vs add-fields-API) and update group; assign Saquib his next issue after #37; verify #16 status.
- **Gaurav Jethwani:** Fill AWS access form; coordinate with Yashwanth for BA #26 PR + first deployment; loop in Dharmik to learn the deployment flow.
- **Kush Ahir:** Raise PR for #33; reach out to Bhavna Shree Kaki on BA #29 scope.
- **Sai Krishna Vinjamuri:** Complete #37 by EOD today; flag any blockers in the group; available for new issue from tomorrow.
- **Srinivas Vasudevan:** Begin #14 (paired with Linda); provide ETA by next standup.
- **Linda Sunil:** Begin #14 (paired with Srinivas); provide ETA by next standup.
- **Saquib Baig:** Complete #37 (getting started); flag any setup issues; Yashwanth will assign next issue once done.
- **Pradnya Kadam** *(comms via group):* Take assignment from Yashwanth (BA #64 OR add-fields-API); pair with Yashvi Navadia; respond to Prashanth on DB credentials today.
- **Yashvi Navadia** *(comms via group):* Pair with Pradnya on whichever issue Yashwanth assigns her.
- **Shashank Reddy Pala** *(comms via WhatsApp):* Connect with Yashwanth on BA #65 deployment + PR review.
- **Rashmi Bilaskar:** Continue supporting Yashwanth on #46 AWS permissions.

---

### Process Clarification — Tech Lead vs PM Split (Yashwanth as Tech Lead)
*Communicated by Sid at the start of the meeting:*
1. **Yashwanth (Tech Lead)** drives technical decisions: issue assignment based on priority, code reviews, deployment guidance, database / test branch / AWS questions, technical blockers.
2. **Sid (PM)** drives blockers + ETAs + cross-team escalation: removing access blockers, coordinating with other teams (DevSecOps, BA, FE), ETAs for the weekly PM report.
3. **Rashmi Bilaskar** continues as active technical advisor — reach her in the group for FE integration questions and end-to-end testing.

### Process Clarification — AWS Deployment Process
*Walked through by Yashwanth at the start:*
1. Finish local dev + testing.
2. Create the JAR file.
3. Raise AWS access for **S3 bucket + Lambda + API Gateway** (form is in the group description; if "API Gateway" is missing from the form, use the "other" field).
4. Upload JAR to S3 (required if >50MB; recommended either way).
5. Wire up the Lambda + API Gateway.
6. First-time deployers: DM Yashwanth for a live walk-through.

</details>

<details>
<summary>Meeting - 06/17/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PDT

### Project Manager's:
- Siddardth, Giritej (Co-PM)

### Attendees:
- Siddardth, Giritej, Gaurav, Pradnya, Shashank, Yashwanth, Dharmik Patel, Srinivas Vasudevan, Suja Prabaharan, Ishan Jawade, Sai Krishna Vinjamuri, Dev Patel, Krishna.

> **Note:** Weekly progress and issue tracking standup. Yashwanth is now the team lead for the Backend Request microservice; all PR review and technical escalation routes through him going forward. Krishna (BA lead) joined as an observer and requested a one-hour hands-on session for new volunteers. Four new joiners onboarded this week: Suja Prabaharan and Ishan Jawade (joined during the call), plus Sai Krishna Vinjamuri and Dev Patel (joined earlier this week). All four assigned to issue #37 (getting started). Prashanth and Kush sent updates via WhatsApp (absent). Pawan Koppula has left the org (accepted a full-time role).

#### **Progress:**

- **Gaurav** - BA #26 — Delete API working and tested locally. Identified that the test branch he was using did not have the latest code; synced with Rashmi, pulled the correct branch (`feature/create-request-58` with Jahnvi's additional details save logic). Now unblocked. Next step: build the GET API for additional details and surface them on the front end. Coordinating with Rashmi on which fields the front end needs.

- **Pradnya** - #58 — Blocked by the same two-test-branches issue Gaurav hit. The test branch she pulled did not have #17 resolved. Needs to confirm which test branch is the source of truth before raising her PR. Sid directed her to ping Yashwanth (new tech lead) in the WhatsApp group first; Rashmi as escalation path if Yashwanth cannot resolve.

- **Shashank** - BA #65 — Confirmed assignment after initial confusion with BA #64. Will work on BA #65 (create help request, housing support category). Akshil Kumar is the BA point of contact. To raise PR as soon as possible and stay in touch with Akshil. PR for prior issue #29 sits with Yashwanth (new lead) for review.

- **Yashwanth** - "Others request" flow (new, no issue yet), BA #64 (blocked) — Picked up the "create request on behalf of someone else" flow surfaced by Krishna and Rashmi: when the beneficiary is not in the system, the create-request call must also create a user (beneficiary) record before submitting. Yashwanth to create a new GitHub issue for this. BA #64 step function still blocked on Rishab. Issue #57 (additional fields info API) confirmed complete by Rashmi.

- **Srinivas Vasudevan** - #57 (closed), needs reassignment — Was working on #57 after Yashwanth flagged it had been reopened. Rashmi has since confirmed #57 is complete and the reopen was incorrect; the issue is closed again. Srinivas needs a new assignment from Sid this week. AWS access landed yesterday so he can now test code paths once assigned.

- **Dharmik Patel** - #37 complete; pairing on BA #26 — Completed the getting started issue. Sid paired him with Gaurav on BA #26 to learn the flow. Dharmik to ping Gaurav on WhatsApp (Gaurav not yet on Slack) to set up a call.

- **Suja Prabaharan** *(new)* — GitHub access granted (handle: suja1013). Assigned to #37 (getting started). To text the group with any setup blockers.

- **Ishan Jawade** *(new)* — Just joined the Backend Request microservice. Posted email for Slack access. Filled the GitHub access Google Form during the call. Expects access within 24 hours; will then be assigned #37 (getting started) and paired with an active developer once that is done.

- **Sai Krishna Vinjamuri** *(new)* — Joined earlier this week. Assigned #37 (getting started). To text the group with any setup blockers.

- **Dev Patel** *(new)* — Joined earlier this week. Assigned #37 (getting started). To text the group with any setup blockers.

- **Prashanth** *(WhatsApp update, absent)* - #40, BA #21 (next) — No new technical progress this week; was tied up with personal matters. Will raise PR for issue #40 ASAP and pick up BA #21 right after. *Sid follow-up: Prashanth still needs Rishab's final comments on his prior issue (#47) to fully close that thread — folded into the Rishab escalation below.*

- **Kush** *(WhatsApp update, absent)* - #33 — Onsite interview today (major tech company), confirmed Thursday. Still blocked on AWS IAM/VPC permissions needed to connect Lambda to RDS for testing. Contacted DevOps; they committed to granting access by EOD today. Original Friday ETA slipped due to interview prep. Available for any non-AWS-dependent issue in the meantime. *Sid to flag a fallback task if anything fits.*

- **Linda Sunil** *(offline update)* — #10 PR landed; available again and asked Sid for a new issue. To be assigned this week.

- **Krishna** *(BA lead, observer)* — Walked through a live demo of the create-request flow to highlight the "others request" gap (beneficiary not in system). Requested a one-hour hands-on session for all new volunteers and offered to coordinate with Rao to bring in senior resources. Asked Sid to send a poll for availability. Will be added to the WhatsApp group.

#### **Challenges/Blockers:**

- **Rishab unreachable (TOP PRIORITY):** Two issues backlogged because of this. Yashwanth blocked on BA #64 step function implementation. Prashanth's prior issue #47 still needs Rishab's final review comments. Rishab is the only person with context on both. Sid to escalate finding Rishab as the top action this week.
- **Kush blocked on AWS IAM/VPC permissions:** DevOps committed to EOD access today. Kush available for any non-AWS task in the meantime. Sid to identify a fallback if today's grant slips.
- **Pawan Koppula departed:** Accepted a full-time role and left the org. Any work he was on (#10 follow-up, BA #29) needs reassignment. Sid to confirm hand-off state with Linda and check BA #29 owner with Rashmi.
- **Two-test-branches confusion (recurring):** Gaurav hit it last week and resolved by syncing with Rashmi; Pradnya hit the same blocker today on #58. Needs a one-time normalization. Yashwanth (new lead) to own this fix; Rashmi as escalation.
- **Issue #57 reassignment:** Srinivas now free since #57 confirmed done. Needs a new issue from Sid.
- **No GitHub issue yet for "others request" flow:** Yashwanth to create one before starting work.
- **Slack access pipeline:** Gaurav, Ishan, Suja, Krishna, and several others still pending Slack access. Sid to escalate to PM lead this week.
- **Inactive volunteers:** Aniruddha and Shubham confirmed inactive (OPT period ended). No contributions logged. Roster needs cleanup.

#### **Action Items:**

- **Siddardth:** Find Rishab this week (top priority); reassign Srinivas to a new issue; assign Linda Sunil a new issue; identify a fallback task for Kush if AWS access slips past EOD today; reassign Pawan's open threads (#10 follow-up, BA #29); escalate Slack access batch (Gaurav, Ishan, Suja, Sai Krishna, Dev, Krishna, others) to PM lead by end of week; send poll for Krishna's hands-on session; add Krishna to WhatsApp group; remove Aniruddha and Shubham from active roster.
- **Yashwanth:** Create GitHub issue for the "others request" / create-beneficiary-on-submit flow; review pending PRs (Shashank #29 and others); own the test-branch normalization fix; continue chasing Rishab via exec channels for BA #64.
- **Gaurav:** Build GET API for BA #26 additional details; confirm field list with Rashmi; sync with Dharmik to onboard him on the flow.
- **Pradnya:** Ping Yashwanth on test branch source of truth for #58; raise PR once unblocked.
- **Shashank:** Pick up BA #65; coordinate with Akshil Kumar; follow up with Yashwanth on #29 PR review.
- **Dharmik Patel:** Reach out to Gaurav on WhatsApp; pair on BA #26.
- **Srinivas Vasudevan:** Stand by for new assignment from Sid; do not work on #57 (confirmed done).
- **Suja Prabaharan:** Start #37 (getting started); flag any setup issues in the group.
- **Ishan Jawade:** Confirm GitHub access within 24 hours; flag in group if not received.
- **Sai Krishna Vinjamuri:** Start #37 (getting started); flag setup issues in the group.
- **Dev Patel:** Start #37 (getting started); flag setup issues in the group.
- **Prashanth:** Raise PR for #40 ASAP; pick up BA #21 right after; flag if Rishab's #47 comments are still blocking closure.
- **Kush:** Follow up with DevOps on AWS access today; resume #33 testing once granted; ping Sid if a non-AWS fallback is needed.
- **Linda Sunil:** Stand by for new assignment from Sid this week.
- **Krishna:** Coordinate with Sid on hands-on session timing.

---

### Process Clarification — Test Branch Source of Truth
*Surfaced after both Gaurav and Pradnya hit the same blocker. Until Yashwanth normalizes:*
1. Confirm with Rashmi (or Yashwanth once he's up to speed) which test branch is current before raising a PR.
2. For features extending Jahnvi's previous work (e.g., #58, BA #26 additional details), the source branch is `feature/create-request-58`.
3. Post in the WhatsApp group when you hit branch confusion so others see it and don't repeat the cycle.

### Process Clarification — New Volunteer Onboarding
*Walked through for Krishna's question on team ramp-up:*
1. New volunteer fills the GitHub access Google Form (24-hour turnaround).
2. Assigned to issue #37 (getting started) — environment setup, tooling, IDE.
3. Paired with an active developer on an existing issue (learn-by-doing).
4. Solo issue assignment once the volunteer is comfortable.

</details>

<details>
<summary>Meeting - 06/10/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PDT

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Gaurav, Shubham, Yashwant, Pavan Koppula, Prashant, Linda, Kush, Shashank, Rashmi, Srinivas Vasudevan, Rupa Jampani, Suja Prabaharan, Yashvi Navadia.

> **Note:** This was the weekly progress and issue tracking standup. Three new volunteers (Rupa Jampani, Suja Prabaharan, Yashvi Navadia from web app team) onboarded today. Shubham completed his last working day. Aniruddha absent (OPT paperwork; departs June 15). Dharmik Patel absent. Rashmi joined mid-call and surfaced a P0 gap (issue #57) and recommended a team lead appointment.

#### **Progress:**

- **Gaurav** - #10, BA #26 — Reviewed Linda's code changes on issue #10; Linda raised the PR. Pavan confirmed local stack testing (SQS and Lambda triggering correctly). Gaurav remains POC for #10 frontend integration with Rashmi but is handing off the conversation to Linda and Pavan since they authored the code. Returns focus to BA #26; will coordinate with Pradnya to check whether BA #26 and issue #58 share the same API.

- **Pavan Koppula** - #10 (complete), BA #29 — Issue #10 verified working locally; PR raised by Linda. Moving to BA #29 (Healthcare & Well-being); will contact Rashmi for scope. Currently traveling in Florida for an in-person interview, limited bandwidth this week.

- **Prashant** - #40, BA #21 (next) — Implementation for issue #40 complete; full test branch refactoring done. Waiting on DB credentials from Pradnya to test locally before raising PR. After #40 PR is in, will start on BA #21 (POC: Sudisha Palle). Will route progress updates through Siddardth as the BA team liaison.

- **Linda** - #10 — Issue #10 PR raised. Available for next assignment. Asked about BA #20 (Soumya tagged her on GitHub); Siddardth investigating ownership — likely belongs to Volunteer Microservices, will confirm. Linda willing to take it if it is ours.

- **Shubham** - #14 — Final standup; today is his last day. Did initial brainstorming on issue #14 but was occupied with STEM OPT RFE paperwork. Will leave a context comment on the issue. **#14 requires reassignment.**

- **Kush** - #33 — Deployment to AWS Lambda complete. Testing currently blocked: Lambda needs VPC access to connect to RDS database, and the execution role is missing required IAM permissions. Messaged Aishwarya (DevSecOps) yesterday; awaiting response. ETA: Friday, June 12.

- **Shashank** - #29, BA #65 (next) — Issue #29 complete; PR raised. While the PR awaits review, picking up BA #65. Siddardth will communicate next step on #29 once a review path is in place.

- **Yashwant** - #59, BA #64, Edit Request, new Create-User API — Issue #59 PR raised. BA #64 still blocked on Rishab for step function implementation; Yashwant to reach out via the exec group, Siddardth to also try to contact Rishab. Took on a new API surfaced by Rashmi: when a request is created on someone else's behalf, the new user must be inserted in the users table via a Volunteer Microservice call (check user exists → create user). Yashwant to find existing issue or create new one and sync with VM team.

- **Srinivas Vasudevan** *(new)* — Completed getting started issue #37. Needs AWS and Netlify access; resubmitted forms Monday with no response. Siddardth will forward access request batch to the DevSecOps PM and share Aishwarya's contact directly with Srinivas.

- **Rupa Jampani** *(new)* — Submitted access form approximately one week ago; no response yet. Confirmed GitHub access exists (rupabunda). Assigned to issue #37 (getting started).

- **Suja Prabaharan** *(new, joined today)* — Joined via Rao's scrum call this morning. Walked through Google Form submission process for backend GitHub access during the call. Expects access within 24 hours; will be assigned to issue #37 (getting started) once access is confirmed.

- **Yashvi Navadia** *(transfer from web app team)* — Submitted backend GitHub access form yesterday. Assigned to issue #37 (getting started) to ramp up on backend environment before taking on feature work.

#### **Challenges/Blockers:**

- **Issue #57 (P0, newly resurfaced):** "Additional fields info API for GET request details" was incorrectly closed previously. Blocks Gaurav on BA #26 (additional info display) and Yashwant's Edit Request API (cannot edit fields that are not retrievable). Needs to be reopened and assigned immediately.
- **No team lead for PR reviews:** Linda's #10 PR, Yashwant's #59 PR, and Shashank's #29 PR are all sitting without a designated reviewer. Rashmi recommended appointing Yashwant (already executive) as lead. Siddardth to raise with Rao at Friday's scrum.
- **BA #64 step function blocker (ongoing):** Yashwant still waiting on Rishab for guidance on step function implementation; over two weeks with no contact.
- **Kush — IAM/VPC permissions for issue #33:** Lambda execution role missing IAM permissions; needs VPC access for RDS. Awaiting Aishwarya's response.
- **Pavan — AWS service permissions:** Base AWS access in place; Lambda/SLS service permissions still pending.
- **Test branch DB credentials:** Prashant cannot finalize issue #40 testing until Pradnya shares DB credentials.
- **Departing members:** Shubham departed today (last day); Aniruddha departs June 15 with #34 status unknown (absent today).
- **New volunteer access pipeline:** Srinivas, Suja, Rupa, and Yashvi each have access requests in various states; need batched escalation to DevSecOps PM.

#### **Action Items:**

- **Siddardth:** Reopen issue #57, assign owner (P0); raise team lead appointment with Rao at Friday scrum (recommending Yashwant, backed by Rashmi); reassign issue #14; reach out to Rishab on Yashwant's behalf for BA #64; confirm BA #20 ownership with Volunteer Microservices; forward batched new-volunteer access requests to DevSecOps PM; share Aishwarya's contact with Srinivas; confirm Aniruddha's #34 status before June 15.
- **Gaurav:** Continue BA #26; coordinate with Pradnya on potential #58 / BA #26 API overlap; share Rashmi's contact with Linda and Pavan for #10 frontend integration.
- **Pavan Koppula:** Contact Rashmi on BA #29 scope; pursue AWS service permissions.
- **Prashant:** Get DB credentials from Pradnya; raise #40 PR; start BA #21 and route progress updates through Siddardth.
- **Linda:** Stand by on next assignment; available for BA #20 if confirmed in our scope.
- **Shubham:** Leave detailed context comment on issue #14 for the next owner.
- **Kush:** Follow up with Aishwarya; complete #33 testing by Friday June 12.
- **Shashank:** Begin BA #65; awaiting reviewer assignment for #29 PR.
- **Yashwant:** Reach Rishab via exec group on BA #64 step function; scope the new Create-User API with Volunteer Microservice team (find existing issue or create one); attend Friday scrum.
- **Srinivas Vasudevan:** Send Siddardth a consolidated access request with GitHub ID; reach out to Aishwarya directly once contact is shared.
- **Rupa Jampani:** Begin issue #37; flag if access form gets no response by end of week.
- **Suja Prabaharan:** Submit Google Form for backend GitHub access immediately; flag if no email within 24 hours.
- **Yashvi Navadia:** Begin issue #37 onboarding; flag access issues if any.

</details>

<details>
<summary>Meeting - 06/03/2026</summary>

### Time:
- 1:00 PM – 1:30 PM PDT

### Project Manager's:
- Siddardth

### Attendees:
- Siddardth, Prashant, Gaurav, Pradnya, Yashwanth, Shubham, Aniruddha, Kush, Shashank, Pawan, Srinivas Vasudevan, Dharmik Patel

> **Note:** This was the weekly progress and issue tracking standup. Two new volunteers (Srinivas Vasudevan, Dharmik Patel) joined this week and were onboarded during the call. Two team members (Shubham, Aniruddha) are departing June 14–15 due to OPT timelines and have been asked to complete their assigned issues before leaving.

#### **Progress:**

- **Prashant** - #40 — Main implementation complete; currently refactoring testing layers (two layers remaining). PR to be raised by tomorrow evening (June 4). After PR: assigned to BA #21; point of contact is Sudisha Palle (another team's PM who reached out for backend request microservices support).

- **Gaurav** - BA #26, #10 — Delete and update APIs for BA #26 working and tested locally. Blocker on the additional information display in the request details section — data not found in request body; connecting with Rashmi for clarification and AWS deployment guidance (first-time deployer). Also assigned to issue #10 with Linda; has not yet connected with her. Not yet on Slack — will share email ID in the WhatsApp group.

- **Pradnya** - #17 (PR raised), new: #58 — PR for issue #17 raised. Investigated the test branch blocker: a PR was merged into the test branch approximately one month ago that conflicted with the dev branch, leaving test branch ahead of dev. Sid to get a DevSecOps point of contact via Jeevan; Kirti (volunteer microservices lead, left org but still assisting) was previously referenced but may be unavailable this week. Newly assigned to issue #58 — code is already complete (done by Gaurav and Jahnvi); task is only to raise the PR. Pradnya to coordinate with Gaurav to get the code and submit the PR.

- **Yashwanth** - BA #64, #59 — BA #64 blocked on step functionality; Rashmi directed Yashwanth to contact Trisha; awaiting Trisha's response. Issue #59 code complete; Rashmi confirmed readiness for deployment today — PR to be raised shortly. Side task: when speaking with Rishab (re: BA #64), Yashwanth will ask if he is the same Rishab who worked on backend request issue #47; if so, to have him contact Siddardth directly.

- **Shubham** - #14 — Newly assigned (last week). Could not start yet due to OPT/STEM paperwork. OPT ends June 14; STEM starts June 15. Goal: complete issue #14 by June 14. Will ask in the group if blockers arise; Rashmi and Rao available for help.

- **Aniruddha** - #34 — Completed issue #37. Newly assigned to issue #34. Also busy with OPT/STEM documentation (background check, offer signing). OPT ends June 15; will try to attend the next two standups or provide updates if unable. Goal: complete issue #34 and give a full update by next week.

- **Kush** - #33 — GitHub and AWS access issues resolved as of Monday (June 1). Currently working on issue #33; reviewing AWS services and understanding deployment. No current blockers. ETA: next Friday (June 12).

- **Shashank** - #29 — Code changes complete; all standard test cases passing; finalizing testing. PR to be raised by Friday (June 6). Will text in the group when PR is submitted; Siddardth to assign next task after that.

- **Pawan** - #10, BA #29 — Has AWS account access but not the required service-level permissions (Lambda, SLS, etc.); knows the process and will obtain access. Assigned to issue #10 with Linda and Gaurav; will get on a call with them and aim to complete #10 by next Wednesday. Also assigned BA #29 (Healthcare and Well-being); will contact Rashmi to understand what support is needed from the backend request microservices team.

- **Srinivas Vasudevan** *(new)* - Getting Started (#37) — Onboarded yesterday. GitHub access form submitted; waiting for access. Assigned issue #37 (getting started); will text in the group when complete for next assignment.

- **Dharmik Patel** *(new)* - Getting Started (#37) — Joined from the broader backend volunteer group after Rao mentioned the team needed help in an org-wide meeting. On Slack (request microservices channel); joined WhatsApp group during the call. GitHub ID: Decapital7601; confirmed org access and assigned to issue #37 (getting started). Will text in the group when complete for next assignment.

#### **Challenges/Blockers:**

- **Test branch blocker (ongoing):** Dev branch is ahead of test branch due to a prior forced merge ~1 month ago. Pradnya is leading the investigation. Sid to get a DevSecOps point of contact via Jeevan by end of week; Kirti previously helped with a similar issue but may be unavailable.
- **BA #26 — additional info missing from request body:** Gaurav cannot find the additional information data in the request payload for the request details display. Connecting with Rashmi for guidance.
- **BA #64 — step functionality blocker (Yashwanth):** Rashmi directed Yashwanth to Trisha; awaiting response.
- **Pawan — AWS service permissions pending:** Has base AWS access but not Lambda/SLS/specific policy access required for issue #10.
- **Departing members (Shubham, Aniruddha):** Both leaving June 14–15. Goals set for each to complete their assigned issues before departure.

#### **Action Items:**

- **Prashant**: Raise PR for #40 by June 4 EOD; text in the group when done; then reach out to Sudisha Palle to begin BA #21
- **Gaurav**: Contact Rashmi for BA #26 deployment guidance and additional info blocker; share Slack email ID in WhatsApp group; connect with Linda and Pawan for issue #10
- **Pradnya**: Coordinate with Gaurav to get the #58 code and raise the PR; continue working with Siddardth on the test branch fix once DevSecOps contact is provided
- **Yashwanth**: Raise PR for #59; follow up with Trisha on BA #64 step functionality; ask Rishab if he worked on backend request issue #47 and if so refer him to Siddardth
- **Shubham**: Start issue #14 immediately; ask in group for help with blockers; complete by June 14
- **Aniruddha**: Begin issue #34; provide full update at next week's standup; attend or send update before departure (June 15)
- **Kush**: Continue issue #33; update group with progress; ETA June 12
- **Shashank**: Finalize testing and raise PR for #29 by June 6; text in group when raised
- **Pawan**: Obtain required AWS service permissions; connect with Linda and Gaurav for a joint call on #10; reach out to Rashmi on BA #29; target #10 completion by next Wednesday
- **Srinivas Vasudevan**: Complete issue #37 (getting started); text group when done
- **Dharmik Patel**: Complete issue #37 (getting started); text group when done
- **Siddardth**: Get DevSecOps point of contact from Jeevan for the test branch fix; assign Pradnya to that contact once confirmed; follow up on Rishab/#47 if Yashwanth confirms identity

---

</details>
<details>
<summary>Meeting - 05/27/2026</summary>

### Time:  
- 1:00 PM – 1:30 PM PDT

### Project Manager's:  
- Siddardth, GiriTej

### Attendees:  
- Siddardth, Gaurav, Linda, Shubham, Prashant, Pradnya, Kush Ahir, Anirudh, Shashank.

> **Note:** This was the weekly progress and issue tracking standup. Wednesday standups at 1 PM PDT are now mandatory for all active team members. All members must attend at least two meetings per week: Wednesday standup and Friday scrum with Rao. If unable to join Friday scrum, Wednesday attendance is required so Siddardth can relay updates to Rao. Two team members (Shubham, Anirudh) have flagged upcoming departures due to OPT timelines.

#### **Progress:**  
- **Gaurav** - BA #26, new: #10 — BA #26 edit and delete APIs complete; additional details section in progress; will test locally with Rashmi once the build is done; ETA for full completion: June 3 (traveling with flight on Monday). Newly assigned to issue #10 (sendex synchronous notifications, high priority, collaborating with Linda)
- **Linda** - #17 (complete), new: #10 — Raised and completed PR for issue #17. Newly assigned to issue #10 (sendex synchronous notifications, collaborating with Gaurav); will contact Shashank for handoff context on prior #10 progress
- **Shubham** - new: #14 — Resolved local database connection issues; environment ready; newly assigned to issue #14. Note: OPT ending soon with no STEM extension available; expects to leave the org within 1-2 weeks
- **Prashant** - #40 — Main implementation complete; blocked on test branch refactoring per the new architecture; PR expected Friday evening (May 29) or Saturday (May 30); will coordinate with Pradnya on branch issues after PR is submitted
- **Pradnya** - #17 (complete), new: test branch coordination — PR for issue #17 raised against main branch; currently undergoing checks, not yet merged. Shifted focus to test branch refactoring; will coordinate with Prashant and share DevSecOps documentation with the team for PR creation guidance
- **Kush Ahir** - #11 — Functionality working locally on feature branch; fixed helper response issue and Maven test suites; all test cases passing. Blocked since yesterday: GitHub 403 access errors and AWS Lambda access denied. Newly assigned to issue #33 (pending access restoration); action required with DevSecOps
- **Anirudh** - new: #34 — AWS access obtained and database connection established; ready for new work; assigned to issue #34. Note: OPT ends June 15, has secured a contract job for STEM extension application. Needs HR contact for employment background verification
- **Shashank** - #29 — Issue #10 reassigned to Linda and Gaurav. Newly assigned to issue #29. Ongoing blocker: AWS SQS integration access denied; has been coordinating with Aishwarya on the access issue

#### **Challenges/Blockers:**  
- **Test branch blocker (P0, multiple devs affected):** The dev branch is ahead of the test branch due to a prior forced PR merge, preventing several developers from raising PRs. A similar issue was previously resolved by the volunteer microservices group with Kirti's help. Pradnya and Prashant are coordinating on the fix; may require escalation to DevSecOps and Kirti
- **GitHub and AWS access issues (Kush Ahir, Shashank):** Kush Ahir has GitHub 403 errors and AWS Lambda access denied since yesterday; Shashank has AWS SQS access denied; Siddardth will personally escalate to DevSecOps team leadership
- **Departing members:** Shubham departing within 1-2 weeks; Anirudh departing June 15. Both to give one week's notice before last day
- **Anirudh HR verification:** Needs a contact in HR for employment background check required for STEM contract application

#### **Action Items:**  
- **Gaurav**: Complete BA #26 by June 3; begin issue #10 in parallel
- **Linda**: Start issue #10; coordinate with Gaurav; contact Shashank for handoff details on prior #10 progress
- **Prashant**: Submit PR for issue #40 by Friday May 29; then assist Pradnya with test branch refactoring
- **Pradnya**: Lead test branch refactoring coordination with Prashant; share DevSecOps documentation link in group channel
- **Kush Ahir**: Add comment on issue #11 with current progress and move to blocked status; contact DevSecOps immediately to restore GitHub and AWS access
- **Shashank**: Write up detailed description of AWS SQS access issue and send to Siddardth for escalation
- **Anirudh**: Post in group asking for HR contact for background verification
- **Shubham**: Give at least one week's notice before last working day; confirm ETA on issue #14 progress
- **Siddardth**: Schedule call with Kirti to help resolve the test branch blocker
- **Siddardth**: Escalate GitHub and AWS access issues directly to DevSecOps team PM

---

</details>

<details>
<summary>Meeting - 05/20/2026</summary>

### Time:  
-  [1:00 PM – 2:00 PM PDT]

### Project Manager's:  
- Siddardth, GiriTej

### Attendees:  
- Siddardth, Gaurav, Linda, Yashwant, Pavan Kalyan, Prashant, Krishna.

> **Note:** This was a weekly progress and issue tracking standup. Pradnya was not on the call due to active blockers — Linda to follow up on her behalf and relay ETA to Sid. Shashank has ongoing access issues and is coordinating with Yashwant to resolve.

#### **Progress:**  
- **Gaurav** - BA #26: Took over from Janvi Ravi; had a call with Rashmi on Friday to understand frontend and backend requirements; APIs partially complete — edit functionality still needs to be implemented; local setup issues currently preventing testing; Gaurav is relocating to Seattle and will be unavailable for approximately 1 week in late May/early June; requested 1 day to confirm ETA for full issue completion
- **Linda** - #issue 59 (Complete), #issue 17 (New): Completed issue #59 (API support — Get Help Requests); now assigned to issue #17 (CRUD functionality for comments on the request page); will collaborate with Pradnya on issue #17 — Pradnya has blockers and was not on the call; Linda to follow up and relay ETA to Sid
- **Yashwant** - BA #64: Completed both dashboards (My Request Tab and Other Request Tab); implemented a sorting fix (descending order) per Rashmi's request; frontend integration pending Rashmi's sign-off on testing; will provide ETA for remaining work by end of day; Shashank has access issues and needs to connect with Yashwant to resolve
- **Pavan Kalyan** - #issue 40 (New): Completed the getting started onboarding task — repository pulled, test branch connected, Postgres working; assigned to issue #40 alongside Prashant; to connect with Prashant via group message for guidance on the issue
- **Prashant** - #issue 14 (Complete), #issue 10 (New): Implemented issue #14; code complete but needs verification due to VS Code setup issues; ETA for PR submission: Friday; reassigned from issue #40 to issue #10 (send asynchronous notifications); will coordinate with Shashank on issue #10 progress
- **Megha Narendhra** - Getting Started: New volunteer onboarded following Siddardth's GitHub access restoration; assigned to getting started task; environment setup in progress
- **Himaja Dudhal** - Getting Started: New volunteer onboarded following Siddardth's GitHub access restoration; assigned to getting started task; environment setup in progress

#### **Challenges/Blockers:**  
- Issue #58 branch blocker (P0): Janvi's completed work cannot be merged — the test branch is behind the dev branch due to a prior force-push directly to dev; Gaurav is the current point of contact but needs senior developer assistance; Krishna requested this be posted in the main Slack channel for broader visibility and help
- No senior developer on the Backend Request team: Sharik and Fatima have left the org; Kirti has moved to the volunteer team; Rashmi is currently providing senior developer support for blockers on an as-needed basis
- Gaurav unavailability: Will be unreachable for approximately 1 week during relocation (late May/early June), leaving BA #26 without a point of contact during that window
- Pradnya blocked: Was not on the call; nature of blockers not detailed; Linda to follow up and get status on issue #17 coordination
- Frontend integration pending for BA #64: Yashwant's dashboards are backend-complete; integration is waiting on Rashmi's testing confirmation

#### **Action Items:**  
- **Gaurav**: Provide ETA for BA #26 within 1 day
- **Linda**: Contact Pradnya regarding issue #17 collaboration; get blocker details and ETA to share with Sid
- **Yashwant**: Provide ETA for BA #64 completion by end of day; resolve Shashank's access issues
- **Pavan Kalyan**: Connect with Prashant via group message for issue #40 guidance
- **Prashant**: Complete issue #14 verification and submit PR by Friday; begin coordination with Shashank on issue #10
- **Siddardth**: Post the issue #58 branch blocker in the main Slack channel to get senior developer support; assign an additional volunteer to issue #10
- **Krishna**: Schedule a 1-hour session with Kirti next week; sync with Yashwant on codebase review

---

### MVP Priority Status (as of 05/20/2026)
*Noted during the meeting for team visibility:*
1. P0 tasks (2): Issue #58 (branch blocker — PR merge blocked) and Issue #59 (dashboard data display — backend complete, frontend integration in progress)
2. P1 tasks (11): 6 assigned, 5 unassigned
3. 3 new volunteers available for issue assignment — pending allocation

</details>

<details>
<summary>Meeting - 05/13/2026</summary>

### Time:  
-  [1:00 PM – 2:00 PM PDT]

### Project Manager's:  
- Siddardth, Giritej

### Attendees:  
- Siddardth, Yashwant, Linda, Gaurav, Pradnya, Prashant, Aniruddha, Shashank, SaiVarun.

> **Note:** This was a weekly progress and issue tracking standup. Notes reconstructed from post-standup summary — confirm attendee list with Sid. Sid's GitHub access was unavailable during this meeting, blocking multiple new issue assignments.

#### **Progress:**  
- **Yashwant** - #issue 49 / BA #64: Deployed the getRequest API for the My Requests tab; initial testing confirmed working — Rashmi reported: "In initial testing it is working. I'll be testing it thoroughly tomorrow."; frontend integration with Rashmi ongoing
- **Linda** - #issue 59: Recovered from sickness and back active; confirmed working on issue 59; needs a new issue assigned once Sid's GitHub access is restored
- **Gaurav** - #issue 58, BA #26: Took over from Janvi following her departure from the org; met with Rashmi to collect frontend and backend requirements for BA #26; coding in progress; ETA pending
- **Pradnya** - #issue 17: Actively working on CRUD functionality for the request comments page; ETA to be confirmed at next standup
- **Prashant** - #issue 40: In progress; ETA to be confirmed at next standup; issue #47 remains blocked — Rishabh implemented the feature before leaving the org without providing final closure comments
- **Kush** - #issue 11: Backend implementation complete per prior update; ETA was 5/7 — follow-up needed on PR status and AWS deployment
- **Aniruddha** - #issue 37: Getting started task still in progress; progress has been slow over multiple weeks; direct follow-up required
- **SaiVarun** - #issue 59: Assisting Linda; new issue assignment pending Sid's GitHub access

#### **Challenges/Blockers:**  
- Sid's GitHub access is down — blocking issue assignments for Linda, SaiVarun, Aniruddha, Pavan Kalyan, and two new GenAI team volunteers; 6 developers total waiting on assignments
- Test branch is behind the dev branch — blocking the PR merge for issue #58 (Janvi's completed work is stuck); senior developer needed to resolve
- Issue #47 cannot be formally closed — Rishabh left the org without providing final closure comments; Prashant needs to obtain his contact
- Aniruddha has had minimal progress on issue #37 for multiple weeks; needs a direct push
- Shubham has missed multiple consecutive standups with no response; escalation pending

#### **Action Items:**  
- **Siddardth**: Resolve GitHub access and assign new issues to Linda, SaiVarun, Aniruddha, Pavan Kalyan, and 2 new GenAI volunteers once access is restored
- **Siddardth**: Escalate Shubham's repeated absences to Jeevan; determine whether to reassign issue #37
- **Siddardth**: Identify a senior developer to resolve the test branch / dev branch gap blocking issue #58
- **Gaurav**: Continue requirements gathering with Rashmi for BA #26; provide ETA at next standup
- **Pradnya**: Provide ETA for issue #17 at next standup
- **Prashant**: Provide ETA for issue #40 at next standup; contact Rishabh for issue #47 closure comments
- **Kush**: Confirm PR status and AWS deployment for issue #11; provide update to Sid
- **Aniruddha**: Complete issue #37 getting started task and move to a new priority issue; provide update to Sid by EOD

---

</details>

<details>
<summary>Meeting - 04/29/2026</summary>

### Time:  
-  1:00 PM – 2:00 PM PDT

### Project Manager's:  
- Siddardth,Giritej

### Attendees:  
- Siddardth, Giritej, Prashant, Aniruddha, Kush, Janvi, Linda, Yashwant, Gaurav, SaiVarun, Keerthi, Shashank, Pradnya.

> **Note:** This was a priority task and issue tracking meeting. Multiple team members joined throughout the call to provide updates on their assigned issues.

#### **Progress:**  
- **Prashant** - #issue 47: Discovered the issue was already fully implemented by Rishabh during the 2 weeks Prashant's system was under repair; Rishabh used new architecture with more precise functions; Rishabh has since left the organization after accepting a new job — Prashant to reach out to get his contact and obtain closure comments before closing the issue; yet to select a new priority issue
- **Aniruddha** - #issue 37: Still in progress due to interview commitments; expects to complete within 1–2 days this week; blocker resolved — was unable to find "request microservice" option in Monday/Thursday work forms; Siddardth clarified to use "backend request" option instead
- **Kush** - #issue 11: Backend implementation for request detail tabs complete; PR raised with CRUD operations — get and post endpoints; assigned to #issue 17 (CRUD functionality) and will begin work immediately; note — Pradnya also assigned to #issue 17 and Kush is redoing the PR the correct way
- **Pradnya** - #issue 17: Assigned after the meeting; to coordinate with Kush who is also working on the same issue and redoing the PR correctly
- **Janvi** - #issue 26 (BA issue): Active; needs to coordinate with BA team and database team for requirements; to use prod wiki table or BA group for contact; will mentor Gaurav (new team member) on issues 58 and 26
- **Linda** - #issue 59 (dashboard APIs): Active; mentoring Saivarun (new team member) on the issue
- **Yashwant** - #issue 49: Recently received AWS access and now actively working on the issue; coordinating with HR team.
- **Shashank** - #issue 10: Working alongside Yashasvi; considering taking on additional issues
- **Gaurav** - #issue 37/58: New team member completing setup; being paired with Janvi for mentoring on issues 58 and 26
- **Saivarun** - #issue 59: New team member completing setup; being paired with Linda for mentoring

#### **Challenges/Blockers:**  
- Issue 47 cannot be formally closed — Rishabh (implementer) has left the organization; Prashant needs to obtain his contact to get final closure comments for GitHub
- Aniruddha delayed on issue 37 due to interview commitments; form options confusion resolved during the meeting
- Multiple team members still awaiting DevSecOps WhatsApp group access — requires HR lead (tejasree) to expedite approval
- Test branch is critically behind the dev branch — root cause identified as a force-push directly to dev bypassing the workflow; proposed fix is to create a new test branch from current dev (similar to volunteer microservices approach); to be discussed with Rao in Friday scrum
- Issue 17 has dual assignment (Kush + Pradnya) — Kush is redoing the PR the correct way; coordination required between both to avoid overlap
- Prashant yet to select a new priority issue

#### **Action Items:**  
- **Siddardth**: Follow up on pending AWS access requests with appropriate teams; share prod wiki table link with team for BA contact information
- **Prashant**: Contact Rishabh for issue 47 closure comments and update GitHub; select new priority issue from list (#17, #33, #14, #40, #34, #29, #41) — pending as of meeting
- **Aniruddha**: Complete issue 37 setup before Friday scrum call
- **Kush & Pradnya**: Coordinate on issue 17; Kush to redo PR correctly; align on task split to avoid overlap
- **All team members awaiting access**: Follow up with Keerthi ( Team lead) for DevSecOps WhatsApp group access
- **Janvi**: Contact BA team via prod wiki table or BA group for issue 26 requirements; guide Gaurav on issues 58 and 26 over the next week
- **Linda**: Work with Shashank on issue 59
- **Yashwant**: Coordinate with HR on issue 49 and any new issue selection
- **Shashank**: Confirm whether taking on additional issue 64; coordinate with Yashasvi
- **Janvi (ravi)**: Provide detailed analysis of branching errors to support the test branch resolution discussion with Rao
- **Team**: Discuss test branch synchronization issue with Rao in Friday scrum call; proposed solution — create new test branch from current dev, retain old test as backup
- **All available members**: Select from priority issues list (#17, #33, #14, #40, #34, #29, #41) and update Siddardth before Friday scrum

---

### Deployment Workflow Clarification (Process Reference)
*Clarified during the meeting for Kirthi's question on PR process:*
1. Deploy to AWS and test via API Gateway
2. Share with frontend team for integration testing
3. Push to test branch after frontend approval
4. Write test cases with **90% code coverage**
5. Raise PR to dev branch for review

</details>

<details>
<summary>Meeting - 04/22/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PDT

### Project Manager's:  
- Siddardth, Giritej

### Attendees:  
- Siddardth, Giritej, Janvi, Suraj, Yashwant, Shubham, Pradnya, Linda, Gaurav

> **Note:** Some team members were absent — Siddardth to request updates from absent members via group chat.

#### **Progress:**  
- **Janvi** - #issue 58: Blocked on test/dev branch permissions; working with Suraj to resolve; available for additional work in the meantime — assigned to Task #26 (Rashmi's request)
- **Shubham** - #issue 37: Completed environment setup; needs guidance on next steps — to be paired with Pradnya who completed the same issue 3 days ago
- **Pradnya** - #issue 37: Completed; assigned to #issue 47 (create enumerations) to work alongside Yashwant; also serving as collaborator and guide for Shubham on issue 37
- **Linda** - #issue 59 (API support - get help request): Resolved blockers after Friday's meeting with Rao; working with Ramya for additional support; **ETA: Saturday**
- **Suraj** - #issue 53 (File attachment): Local testing complete; APIs sent to frontend team; waiting on frontend verification; **ETA: Next week**
- **Yashwant** - #issue 50/49: Blocked on AWS DB read/write access; Suraj coordinating with AWS team; advised to complete local testing in the meantime
- **Gaurav** - #issue 37: Recently onboarded; pending assignment to a senior developer for pairing

#### **Challenges/Blockers:**  
- Janvi blocked on test/dev branch permissions — waiting on Suraj (team lead for both volunteer & backend request teams) to resolve
- Yashwant cannot proceed with full deployment until AWS DB access is granted; Suraj is coordinating with the AWS team
- Issue 53 frontend verification pending — Suraj waiting on frontend team response
- Issue 47 (create enumerations) — Pradnya and Yashwant assigned; progress tracking begins this week
- Limited senior resources available; no senior dev identified yet to pair with Gaurav
- Low meeting attendance; several volunteers absent without updates

#### **Action Items:**  
- **Siddardth**: Post meeting summary in group chat and request updates from absent members
- **Siddardth**: Identify a senior developer to pair with Gaurav on an existing task
- **Siddardth**: Confirm Pradnya–Shubham pairing for issue 37 guidance
- **Suraj**: Continue coordinating with AWS team for Yashwant's DB read/write access; attend all internal team meetings going forward
- **Yashwant & Pradnya**: Begin work on issue 47 (create enumerations); post ETA on GitHub issue
- **Yashwant**: Complete local testing while waiting for AWS DB access
- **Janvi**: Resolve test/dev branch permissions with Suraj; continue Task #26 in the meantime
- **Linda**: Continue working with Ramya to complete issue 59 by Saturday
- **All**: Use group chat for all technical questions to ensure visibility and faster response
- **All**: Inactive members to respond with a status update or be removed from the team

---
</details>
<details>
<summary>Meeting - 04/15/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PDT

### Project Manager's:  
- Siddardth, GiriTej

### Attendees:  
- Siddardth Pathipaka, GiriTej Naidu, Shubham Mendapara, Yashwanth Kumar Chundru, Aniruddha Rajnekar, Linda Sunil, Shashank Reddy

> **Note:** Jahnavi Ravi was unable to attend due to an ongoing interview process; update submitted offline.

#### **Progress:**  
- **Jahnavi Ravi** - #issue 58: Front-end integration complete and deployed on AWS Lambda; only remaining step is raising a PR for code changes; test branch is currently behind the dev branch — needs to sit down with leads to resolve before PR can be raised
- **Shubham Mendapara** - #issue 37: Had GitHub access issues due to accepting the org invite with a non-primary email; re-submitted access form with primary GitHub ID during the meeting; access resolved — assigned to issue 37 (Getting Started)
- **Yashwanth Kumar Chundru** - #issue 49: Development complete and working in local environment; facing deployment issues on AWS; front-end integration with Rashmi pending deployment resolution; to reach out to Suraj for assistance and leave an ETA comment on the GitHub issue
- **Aniruddha Rajnekar** - #issue 37: AWS access form reply had gone to spam; re-submitted form; received GitHub org access during the call (granted by Aishwarya Zadaw); to complete local environment setup — assigned to issue 37 (Getting Started)
- **Linda Sunil** - #issue 59: Blocker — was coordinating with Hema for guidance, who has since left the organization; directed to reach out to senior developers (Suraj and others mentioned by Rao) for continued support
- **Shashank Reddy** - #issue 10: Had submitted AWS access form twice (Apr 14 and Apr 15) without response; access resolved after meeting — to begin work on issue 10, coordinate with Yashasvi, and post ETA on GitHub

#### **Challenges/Blockers:**  
- Jahnavi's PR for issue 58 is blocked — test branch is behind the dev branch; requires a sync with leads to fix before PR can be raised
- Shubham's GitHub invite was accepted under a non-primary email, making his username invisible in the org — resolved by re-submitting with the correct primary ID
- Aniruddha's initial AWS access email went directly to spam; delayed onboarding by several weeks — resolved during the call
- Shashank submitted the AWS access form twice with no response prior to the meeting — access expedited and resolved post-meeting
- Yashwanth's code is working locally but failing on AWS deployment for issue 49; Suraj to assist with resolution
- Linda's issue 59 point of contact (Hema) has left the organization; needs reassignment of support contact

#### **Action Items:**  
- **Siddardth**: Schedule a sync with Jahnavi and leads to resolve test branch being behind dev so she can raise her PR for issue 58
- **Siddardth**: Coordinate with HR/Aishwarya to expedite remaining access requests; follow up with Shubham via WhatsApp once primary GitHub ID is confirmed
- **Jahnavi**: Raise PR for issue 58 once test/dev branch discrepancy is resolved with leads
- **Shubham**: Complete issue 37 (Getting Started) environment setup now that access is confirmed
- **Aniruddha**: Complete local project setup for issue 37 and notify the group when done
- **Shashank**: Begin work on issue 10 now that AWS access is confirmed; coordinate with Yashasvi and post ETA on the GitHub issue
- **Yashwanth**: Reach out to Suraj for help resolving AWS deployment issues for issue 49; comment ETA on GitHub issue once resolved; coordinate with Rashmi for front-end integration
- **Linda**: Reach out to Suraj or other senior developers (per Rao's guidance) for unblocking issue 59

---
<details>
<summary>Meeting - 04/08/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Siddardth, GiriTej

### Attendees:  
- Siddardth Pathipaka, GiriTej Naidu, Rishab Muzhangathu, Sudharshan Madhavan, Suraj Reddy, Saivarun Paruchuri (joined, could not be heard)


#### **Progress:**  
- **Sudharshan** - #issue 37: Completed getting started issue; set up project in local environment; now ready to move to feature work and assigned to assist Rishab with step functions
- **Rishab** - Step Functions: Returned after a 2-week absence; working on identifying all Lambda functions required for the step function workflow (Start → Created → Matching Volunteers); clarified that SQS/SNS integration (issue #47) is a priority for relaying request state updates to the front end; assigned Sudharshan as collaborator; to sync with Usha on current priority issues for the 1.0 MVP release
- **Suraj** - #issue 53: File attachment implementation ongoing; built on top of Janvi's completed work; no blockers; expects to complete by next week; will coordinate with Rashmi for front-end integration once done

#### **Challenges/Blockers:**  
- No meeting reminder was sent, resulting in low developer turnout
- Saivarun joined the call but was not audible and could not provide an update
- Rishab has been absent for 2 weeks and is not on Slack; needs to re-sync with Usha on updated priority issues and current state of the 1.0 MVP scope

#### **Action Items:**  
- **Siddardth**: Follow up with Usha on priority issues for 1.0 MVP release and communicate to the team
- **Rishab**: Text Usha directly to get updated priority list and current issue ownership; re-join Slack
- **Sudharshan**: Message Rishab on Slack to schedule a sync on step functions and Lambda function identification
- **Rishab & Sudharshan**: Begin working together on step function workflow — identify all Lambda functions needed up to the matching volunteer stage, starting with SQS/SNS integration (issue #47)
- **Suraj**: Complete file attachment feature (#issue 53) and coordinate with Rashmi for front-end integration

---
<details>
<summary>Meeting - 04/01/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Siddardth, Usha, GiriTej

### Attendees:  
- Siddardth Pathipaka, Ushasree Perakalapudi, GiriTej Naidu, Aniruddha, Saivarun Paruchuri, Janvi, Suraj, Yashwant, Sudharshan, Shubham, Gaurav, Shasank

#### **Progress:**  
- **Gaurav** - #issue 37: Recently joined; was traveling last week, getting started today  
- **Janvi** - #issue 58: Create help request API implemented and hosted on AWS Lambda for front-end integration; working with Rashmi on additional fields before raising PR to dev branch  
- **Suraj** - #issue 53: Started file attachment implementation building on Janvi's prior work; updates to be posted in group  
- **Yashwant** - #issue 49: Additional fields code complete and tested; pending front-end integration with Rashmi; to push code to dev branch with Janvi's assistance  
- **Yashwant** - #issue 64: BA task; required details received from BA team today, beginning to look into it  
- **Sudharshan** - #issue 37: New joiner; has both GitHub and AWS access; assigned to issue 37 to begin onboarding  
- **Shubham** - #issue 37: New joiner; GitHub invite received but needs to switch primary email before accepting; to be assigned to issue 37 once confirmed  
- **Saivarun** - #issue 37: GitHub access delayed; resubmitted access form (specifying "request" repo only, not "request backend") after coordination with Siddardth and Sharanya  
- **Aniruddha** - #issue 37: Submitted AWS access form; to be assigned to issue 37 after GitHub organization access is granted  
- **Shasank** - #issue 37: Pending AWS access; will be assigned to issue 37 upon confirmation  

#### **Challenges/Blockers:**  
- Saivarun did not receive GitHub access despite Sharanya indicating it was granted; resolved by resubmitting the access form specifying "request" repository only — Siddardth to notify Sharanya once resubmission is confirmed  
- Multiple new joiners (Aniruddha, Saivarun, Shasank) still awaiting AWS access approval  
- Yashwant unsure how to push code to dev branch; Sharik unavailable — Janvi agreed to assist; Yashwant to schedule a sync with Janvi  
- Janvi holding PR to dev branch until front-end integration with Rashmi is finalized  
- Shubham needs to switch primary email before accepting GitHub organization invite  
- GitHub repositories are public for viewing, but organization membership is required for issue assignments  

#### **Action Items:**  
- **Siddardth**: Coordinate with Sharanya to confirm Saivarun's GitHub access after form resubmission  
- **Janvi**: Assist Yashwant with dev branch deployment process for issue 49  
- **Janvi**: Continue front-end integration with Rashmi for issue 58 until demo-ready before raising PR to dev branch  
- **Yashwant**: Push code to dev branch for issue 49; coordinate with Rashmi on front-end integration; begin work on BA issue 64  
- **Suraj**: Complete file attachment feature (issue 53) and post updates in group  
- **Gaurav, Sudharshan**: Complete issue 37 environment setup  
- **Aniruddha, Shubham, Shasank**: Complete issue 37 after access confirmation  
- **Siddardth**: Post meeting minutes in project documentation  

---
<details>
<summary>Meeting - 03/25/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Usha, Giritej, Siddardth 

### Attendees: 
- Usha,Giritej Naidu, Siddardth Pathipaka, Saivarun Paruchuri, Yashwanth Kumar Chunduri, Jahnavi Ravi, Prashant Salunke, Shariq Ahmed, Kousalya, Linda Sunil, Chandrateja Kurapati, Harshawardhan TV, Sai Nikhil Reddy Kunduri        

#### **Progress:**  
- **Chandrateja Kurapati**- finished writing the code for get help req API support needs to push code to dev branch
- **Prashant Salunke**- #issue 47  Reimplementing the function in the control and service layer. Database part is resolved. Can finish the issue and close it by the end of the week.
- **Yashwanth Kumar Chunduri**- #issue49 Implemented code. Waiting on create help req with additional help req to be implemented to test code. Assigned new issue BA issue #64  
- **Linda Sunil**- Has to still start working on code implementation of issue #59
- **Saivarun Paruchuri**- Waiting on GitHub access will start working on getting started tasks #37
- **Kousalya** -Waiting on GitHub access will start working on getting started tasks #37
- **Harshawardhan TV**- New volunteer submitted GitHub access 
- **Sai Nikhil Reddy Kunduri**- New volunteer submitted GitHub access
- **Siddardth Pathipaka**- Joined as new project manager    



#### **Challenges/Blockers:**  
- Discussed in the meeting and solved by Shariq
---
<details>
<summary>Meeting - 03/11/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Usha, Giritej

### Attendees: 
- Saivarun paruchuri, Yashwanth Kumar Chunduri, Jahnavi Ravi, Prashant Salunke, Giritej Naidu    

#### **Progress:**  
- **Prashant Salunke**- #issue 47 Implemented API's. Reach out to Pallavi for database support     
- **Yashwanth Kumar Chunduri**- #issue49 Implemented code. Waiting on some support/implementation from frontend team to clarify a new things. Will push the code to test branch once that is done
- **Jahnavi Ravi**- Part of volunteer team, helping out the request team to provide API support for the Get Help request and additional fiealds issue #57, #58 
- **Saivarun Paruchuri**- New volunteer joined Saayam yesterday. Waiting on GitHub access 
- **Giritej**- Joined as a new project manager.  


#### **Challenges/Blockers:**  
- Discussed in the meeeting
-----
<details>
<summary>Meeting - 03/04/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Usha

### Attendees:  
- Usha, Linda Sunil, Yashwanth Kumar Chunduri, Hemalatha Shanmugham, Prashant Salunke   

#### **Progress:**  
- **Yashwanth**- Working on issue #47 Running the code. 
- **Hemalatha Shanmugham**- Assigned BA #issue 26 , Providing API Support for Create help request and additional fields req issue 57, 58
- **Linda Sunil**- Part of Volunteer team, doing initial setup and getting started #37
- **Prashant Salunke**- working on issue 47  

#### **Challenges/Blockers:**  
- Discussed in the meeeting
---
<details>
<summary>Meeting - 02/11/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Usha

### Attendees:  
- Usha, Suraj Alluri, Yashwanth Kumar Chunduri, Hemalatha Shanmugham, Prashant Salunke   

#### **Progress:**  
- **Yashwanth**- Working on Getting started and initial task setup. Running the code. 
- **Hemalatha Shanmugham**- Assigned BA #issue 26 
- **Suraj Alluri**-Working on issue 53. blockers and challenges cleared by Rao and exec team
- **Prashant Salunke**- issue 47 Verifying API's for req status and req type 

#### **Challenges/Blockers:**  
- Discussed in the meeting by Suraj 
---
<details>
<summary>Meeting - 02/04/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Usha

### Attendees:  
- Usha, Yashasvi Musku, Rishab Muzhangathu, Prashant Salunke, Anu, Gopi Kotadiya   

#### **Progress:**  
- **Prashant Salunke**- #issue 47 Enable e-num based entities. Verified the code base, exposing the missing gate API's.  
- **Gopi Kotadiya**- New volunteer, Joined in Jan 1st week, Part of req team/ volunteer team 
issues with project set up- getting help from Yashasvi   
- **Yashasvi Musku**- #issue 10 implementing notification service. Done with SQS integration. Working on SNS topic. Neeraj is taking a break for a month from Saayam  
- **Anu**- Part of Gen AI joining req microservices to take up task. will work on  initial task issue37 getting started 
- **Rishab** - Step function diagram, working on task assigned by Rao 

#### **Challenges/Blockers:**  
- Discussed in the meeting
--- 
<details>
<summary>Meeting - 01/21/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Usha

### Attendees:  
- Usha, Hemalatha Shanmugam, Rishab Muzhangathu, Neeraj Ghate, Prashant Salunke   

#### **Progress:**  
- **Rishab** – Working on issue 1;discussing blockers with exec team and in conversation with Rao about Step function diagram
- **Prashant** – Working on the issue 47 *Create Enumerations for Request Instance* ; assigned the task today and will start working on it 
- **Neeraj Ghate** - Working on issue 10 *Send Asynchronous Notifications to Users* SQS created by Rishab on Dec 5th. Will work on creating a payload 
- **Hemalatha Shanmugam**- New volunteer just got github and AWS access. Is working on the initial setup and task. Will get help from Rishab to get started working on the first task

#### **Challenges/Blockers:**  
- Discussed in the meeting 
---
<details>
<summary>Meeting - 01/14/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Ushasree

### Attendees:  
- Usha, No attendance from developers or leads   

#### **Progress:**  
- N/A  

#### **Challenges/Blockers:**  
- N/A   
---
<details>
<summary>Meeting - 01/07/2026</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Ushasree

### Attendees:  
- Ushasree, Rishab Muzhangathu, Suraj Alluri, Vanitha Sannaobappa 

### Topics Discussed:    

#### **Progress:**  
- **Rishab** – Working on Issue 10 and issue 1; have some blockers with step function diagram implementation, waiting to discuss with exec team and Rao 
- **Suraj Alluri** – Working on the issue 53 *Create Help Request* page ; waiting on test team to test code in the volunteer req team to implement the same code 
- **Vanitha** - New volunteer onboarding is completing initial task  

#### **Challenges/Blockers:**  
- Discussed in the team meeting   
--- 
<details>
<summary>Meeting - 12/10/2025</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Ushasree

### Attendees:  
- Rao, Ushasree,Suraj Reddy Alluri, Neeraj Ghate, Ayan Gora, Rishab Muzhangathu, Yashasvi Musku, Sri Charan Balankundhi, Prashant Salunke, Ranjitha*


### Topics Discussed:    

#### **Progress:**  
- **Suraj Alluri** – Working on the *Create Help Request* page; needs access to the `application.properties` file.  
- **Rishab Muzhangathu** – Working on Issue 10 (asynchronous notifications) and inclusion of Step Functions.  
- **Neeraj Ghate** – Working on Issue 10.  
- **Yashasvi Musku** – Working on Issue 10 and collaborating with Rishab and Neeraj.  
- **Sri Charan Balakundhi**  
- **Ayan Ghate** – Working on Issue 49 (Enable Edit Functionality for Help Request Details Page). Code completed; waiting on confirmation regarding additional help tabs. Code sent to testing.  
- **Prashant Salunke** – Not actively working on an issue yet; waiting to connect with another volunteer for support. If not possible, will self-assign a new task from the repo.
- **Ranjitha Narayana*** - Table is created by database team will verify the code changes with the latest code  

#### **Challenges/Blockers:**  
- Discussed in today’s meeting and resolved by Rao. 
---
 
<details>
<summary>Meeting - 12/03/2025</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Bhavana, Ushasree

### Attendees:  
- Rao, bhavana, ushasree, Rishab Muzhangathu, Ayan, Prashant Salunke, Ranjitha, Sahana, Yashasvi

### Topics Discussed:    

#### **Progress:**  
- **Ayan**- working on the request detail api and already created an api checking the functionality
- **Rishab & Yashasvi** – Working on Issue 10; working with Neeraj, have some challenges with volunteer team checking with volunteer team 
- **Ranjitha* - working on the issue 17, waiting on the db team to create request_comment table in database
- **Prashant** - Assigned new task by Rao. 

#### **Challenges/Blockers:**  
- Discussed in today’s meeting and resolved by Rao.  
 
---
<details>
<summary>Meeting - 11/19/2025</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Ushasree

### Attendees:  
- Rao, Fara Fatima, Rishab Muzhangathu, Vanitha Sannaobappa, Span Shah, Chandra tej, Prashant Salunke

### Topics Discussed:    

#### **Progress:**  
- **Vanitha & Sapan**- New volunteers waiting to be assigned tasks
- **Rishab** – Working on Issue 10; working with Neeraj, waiting on AWS access likely to complete by the end of the week. 
- **Issue 17**- Waiting on database team to create database to create a new table   
- **Prashant** - Assigned new task by Rao. 

#### **Challenges/Blockers:**  
- Discussed in today’s meeting and resolved by Rao.  
 
---
<details>
<summary>Meeting - 11/12/2025</summary>

### Time:  
- 1:00 PM – 2:00 PM PST

### Project Manager's:  
- Bhavana, Sriya Avirneni, Usha Sree

### Attendees:  
- Rao, Yashasvi Reddy, Neeraj Ghate, Rishab, Anurag Choubey, Kavana Manvi, Sriya Avirneni, Bhavana, Ushasree, Ranjitha Narayana, Ayan Gorai, Fara Fatima, Satish Mallikarjun, Madhuri Reddy, Manojna Angara, Siddhartha, Chandra Teja Kurapati

### Topics Discussed:    

#### **Progress:**  
- **Rishab** – Working on Issue 10 and collaborating with Yashasvi and Neeraj.  
- **Neeraj** – Working on Issue 10.  
- **Yashasvi** – Collaborating with Neeraj and Rishab (Send Notification Services).  
- **Anurag Choubey** – Trying to run a dev branch locally. Working on Issue 22. Adding unit tests and understanding the code.  
- **Kavana Manvi** – New volunteer; working in the healthcare category and adding subcategories.  
- **Ranjitha Narayana** – Working on the comments tab; reached out to the Database team to create a table for comments.  
- **Ayan Gorai** – Working on details; faced DB issues and resolved them. Created DB tables and needs to create pipelines.
- **Fara Fatima** – Issue 41; creating help request. 
- **Madhuri Reddy** – Issue 46; figured out implementation logic and will finish it by next week.  
- **Manojna Angara** – Working on Issue 48 and also supporting other security-related issues.  
- **Siddhartha** – New volunteer; will pick an issue this week and assist Ayan.  
- **Chandra Teja Kurapati** - Working on issue 41. Completed "Create Request" story.

#### **Challenges/Blockers:**  
- Discussed in today’s meeting and resolved by Rao.  

---
<details>
<summary>Meeting - 11/05/2025</summary>

### Time:  
- 1:00 PM – 2:20 PM PST

### Meeting Lead:  
- Usha, Sriya Avirneni

### Attendees:  
- Rao, Yashasvi Reddy, Neeraj Ghate, Rishab

### Topics Discussed:    
   - **Progress:**  

Rishab – Working on issue 10 and collaborating with Yashasvi and Neeraj.

Neeraj – Working on issue 10.

Yashasvi – Collaborating with Neeraj and Rishab (Send Notification Services).

   - **Challenges/Blockers:**  

Discussed in today’s meeting and resolved by Rao.

---
</details>

<details>
<summary>Meeting - 10/22/2025</summary>

### Time:  
- 1 PM - 1:30 PM (30 minutes) 


### Meeting Lead:  
- Bhavana Kuppadapu

### Attendees:  
- Shariq, Fara, Chandra, Manojna, sneha, Ranjitha, Ayan


### Topics Discussed:    
   - **Progress:** 

Chandra - working on issue 41.

Sneha - is new and have not been assigned a task yet.

Ranjitha - working on the crud operations issue 17.

Ayan - have been assigned to issue 17, but assigned newly to the edit request page details page issue 49.

Shariq and fara - worked on the issue 47,done with the request enum creation.

   - **Challenges/Blockers:** None

---

<details>
<summary>Meeting - 08/28/2025</summary>

### Time:  
- 11 AM - 11:30 AM (30 minutes) 


### Meeting Lead:  
- Bhavana Kuppadapu, Yash Bhavsar

### Attendees:  
- Ranjitha Narayana, Ayan 


### Topics Discussed:    
   - **Progress:** Ranjitha completed her setup and will connect with Team lead and will post the updates regarding her ticket. Ayan completed a project under Database team and is looking for a new ticket to work on.
   - **Challenges/Blockers:** None


---

<details>
<summary>Meeting - 09/04/2025</summary>

### Time:  
- 3:00 PM - 4:00 PM (60 minutes) 


### Meeting Lead:  
- Bhavana Kuppadapu, Yash Bhavsar, Rao 

### Attendees:  
- Shariq, Fatima, Pallavi Chitrada


### Topics Discussed:    
   - **Progress:** Shariq made changes in the new API and discussed it with Rao. Rao suggested documenting his classes in Java for future explanation about the classes. Pallavi joined from the database team since the Bkend team needed some assistance for integration. Fatima and Shariq are working on issue#42.
   - **Challenges/Blockers:** Unable to connect the database with the API. 

---

<details>
<summary>Meeting - 10/01/2025</summary>

### Time:  
- 1 PM - 1:30 PM (30 minutes) 


### Meeting Lead:  
- Sriya Avirneni, Yash Bhavsar

### Attendees:  
- Neeraj, Shariq, Fara, Chandra, Satish, Rishab, Ranjitha, Poojan, Ayan, Shams.


### Topics Discussed:    
   - **Progress:** 
Neeraj – Currently working on Issue #10.

Shariq and Fara – Collaborating with the Database team; once the database work is complete, they will move on to the API and enums.

Chandra – Assigned to Issue #41, working with Pallavi. Will begin once Pallavi provides the necessary updates.

Satish – Working on Issue #40 with Madhuri. They encountered a database setup issue and are coordinating with a senior developer to resolve it.

Rishab – Newly onboarded and currently working on the onboarding issue ticket.

Ranjitha – Self-assigned Issue #17.

Ayan – Requested GitHub access to collaborate with Ranjitha on Issue #17.
   - **Challenges/Blockers:** None


---

