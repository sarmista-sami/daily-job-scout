## ADDED Requirements

### Requirement: Schedule Trigger fires on Amsterdam weekday mornings
The workflow SHALL use an n8n Schedule Trigger node configured to fire at 07:00 Europe/Amsterdam on Monday–Friday (cron: `0 7 * * 1-5`).

#### Scenario: Trigger fires on a weekday
- **WHEN** the system clock reaches 07:00 Amsterdam time on a weekday
- **THEN** the Schedule Trigger node activates and passes execution to the next node

#### Scenario: Trigger does not fire on weekends
- **WHEN** the system clock reaches 07:00 Amsterdam time on Saturday or Sunday
- **THEN** the Schedule Trigger node does NOT fire and no workflow execution starts
