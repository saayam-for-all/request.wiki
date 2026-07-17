Following diagram summarizes various states it goes through in our implementation:
![request_state_diagram_vertical](https://github.com/user-attachments/assets/19df270a-4b17-4d75-940b-b4f93dadd66e)




## States

- **Created**: Initial state when a new matching request is created
- **Matching Volunteer**: System actively searching for suitable volunteers
- **In Progress**: Lead volunteer has accepted and request is being handled by the lead volunteer
- **Reassignment Requested**: A change in assignment has been requested
- **Resolved**: Assignment successfully completed
- **Rated by Beneficiary**: Beneficiary has rated the volunteer
- **Rated By Volunteer**: Volunteer has rated the beneficiary
- **Cancelled**: Request has been cancelled
- **Deleted**: Request has been removed from the system
- **End**: Terminal state (indicated by the bullseye symbol)


## Request Flow Diagrams

The request lifecycle is broken down into four detailed flow diagrams that illustrate the complete journey from submission to completion, including all decision points, microservice interactions, and state transitions.

### Part 1: Request Submission to Created State

![FDrequestPart1](https://github.com/user-attachments/assets/bdd3ed6e-b36b-4570-83a1-8d61a694f0fc)

This flow covers the initial request submission process, including voice transcription, category suggestions via Gen AI, sentiment analysis for content validation, and registration in the database.

### Part 2: Created to MatchingVolunteer

![FDrequestPart2](https://github.com/user-attachments/assets/a51eab80-2459-45b5-a10b-a28c40648aac)

This flow handles the volunteer matching process, including lead volunteer assignment, request type routing (in-person vs remote), calamity handling with geospatial exclusion zones, and notification delivery to matched volunteers.

### Part 3: MatchingVolunteer to InProgress (OTP Verification)

![FDrequestPart3](https://github.com/user-attachments/assets/9582efba-e280-4c9d-a4d5-fe37f2e9ecd8)

This flow manages the OTP verification process where both the lead volunteer and beneficiary cross-check OTPs to confirm identity, including retry mechanisms and reassignment handling for failed verifications.

### Part 4: InProgress to Resolved and Rating States

![FDrequestPart4](https://github.com/user-attachments/assets/e7888b11-a523-4424-bc4b-f5cce9a71928)

This flow details the work completion process, including options for adding more volunteers or delegating to organizations, followed by the rating workflows where beneficiaries and volunteers can rate each other.
