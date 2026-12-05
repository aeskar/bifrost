# F-002 Single-seat coding handoff

## Why

The fork plan calls for offering coding work to eligible team members. [PR #2](https://github.com/aeskar/bifrost/pull/2) proposes an operator-controlled handoff using a native coding client.

## What Changes

This retrospective proposal records the [candidate scenarios](specs/team-overflow/spec.md) for a seat-scoped stdio connector. A human offers and completes the work. The candidate stores issue references and quota observations in SQLite.

## Impact

The implementation under review lives in [examples/mcps/team-overflow at 84f53571](https://github.com/aeskar/bifrost/tree/84f53571b8116dca751b4c2d0910a237b8a99d51/examples/mcps/team-overflow). The [fork plan](../../../docs/quartermaster/PLAN.md#f-002-single-seat-coding-handoff) records the approach. The [checklist](tasks.md) tracks acceptance on the candidate branch.
