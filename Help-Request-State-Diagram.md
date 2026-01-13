Following diagram summarizes various states it goes through in our implementation:
![request_state_diagram](https://github.com/user-attachments/assets/332366ec-b78e-454a-8fcc-f09c256ad7c4)

## States

- **Created**: Initial state when a new matching request is created
- **MatchingVolunteer**: System actively searching for suitable volunteers
- **InProgress**: Volunteer has accepted and the assignment is active
- **ReassignmentRequested**: A change in assignment has been requested
- **Resolved**: Assignment successfully completed
- **RatedByBeneficiary**: Beneficiary has rated the volunteer
- **RatedByVolunteer**: Volunteer has rated the beneficiary
- **Cancelled**: Request has been cancelled
- **Deleted**: Record has been removed from the system
- **End**: Terminal state (indicated by the bullseye symbol)
