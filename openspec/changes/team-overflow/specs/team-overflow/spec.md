## ADDED Requirements

### Requirement: Explicit single-seat handoff

The candidate connector SHALL scope issue references, quota snapshots and queue transitions to the seat bound to its stdio process. This retrospective proposal describes [PR #2 at 84f53571](https://github.com/aeskar/bifrost/tree/84f53571b8116dca751b4c2d0910a237b8a99d51/examples/mcps/team-overflow). Product acceptance remains open in [F-002](../../../../../docs/quartermaster/PLAN.md#f-002-single-seat-coding-handoff).

#### Scenario: An operator offers an issue

- **WHEN** the operator offers the same reference for the same provider twice on one seat
- **THEN** the queue contains one entry for that seat
- **AND** another seat sees only its own entries and usage.

#### Scenario: A claim needs current capacity

- **WHEN** the seat claims an offered issue
- **THEN** the provider snapshot must be less than 15 minutes old and contain at least one unexpired window
- **AND** every unexpired window must report less than 100 percent used
- **AND** a refused claim leaves the issue available for a later attempt.

#### Scenario: A human controls the issue lifecycle

- **WHEN** an eligible seat claims an offered issue and retries the claim
- **THEN** the issue stays claimed by that seat
- **AND** releasing it makes it available again, finishing it marks it done, and withdrawing an offered issue removes it from the active queue.
