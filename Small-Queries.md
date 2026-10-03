These are questions or problems to which we need to return, but that may not merit a full discussion at a meeting.

- **producer.cpp**:100 — why do we check for input <= 0?
- **producer.cpp**:145-146 — we seem to delete draft_plan if it’s null. Is this right?
- **Firm::check_and_reorder**: if send_order fails, why is it OK for demand to decay? (Worth a discussion?)