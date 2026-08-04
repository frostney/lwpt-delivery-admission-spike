# LWPT delivery-admission spike

Temporary, synthetic GitHub Actions spike for comparing a custom pending
`delivery-admission` check with LWPT's failed-first-run CI admission protocol.

The controller never checks out or executes pull-request code. A draft PR stays
pending until it has both `delivery:managed` and `ci:ready`. An ordinary
non-draft PR is admitted automatically. The synthetic matrix uses three
five-second Ubuntu jobs named after the Linux, Darwin, and Windows lanes so the
test measures orchestration rather than product CI.

Additional spike-only labels:

- `spike:matrix-fail` makes the synthetic Windows lane fail.
- `spike:slow` extends every lane to 45 seconds so cancellation and watchdog
  recovery can be exercised.

No workflow in this repository checks out pull-request code with a write-capable
token.

Lifecycle probe: app-bound required-check identity recovered.
Temporary spike for measuring label-gated custom check admission
