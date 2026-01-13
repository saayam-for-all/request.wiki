Following diagram summarizes various states it goes through in our implementation:
![request_state_diagram](https://github.com/user-attachments/assets/400789cd-5045-437f-bc4e-8922d9c49218)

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
