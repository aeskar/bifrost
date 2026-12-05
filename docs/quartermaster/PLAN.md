# Fork maintenance

Route service API requests and offer coding work to eligible team members.

| ID | Outcome | Acceptance |
| --- | --- | --- |
| F-001 | Track the upstream source and maintain a reviewable fork. | Record the upstream commit, preserve fork changes and pass the affected checks on each update. |

The integration branch is `dev`. Update it through pull requests. Inspect changes to workflows, permissions and distribution separately before releasing any binaries.

## F-001 Upstream synchronization

[PR #1](https://github.com/aeskar/bifrost/pull/1) proposes the fork baseline for `dev`. Until it lands, methodology changes target its adopting branch, `codex/fork-foundation`. The [checkpoint](upstream.json) identifies the last import. The [upstream-advance scenario](../../openspec/specs/upstream-sync/spec.md#scenario-upstream-advances) describes the next update.

- [x] Record the upstream repository, branch and imported revision. The checkpoint matches the fork's reviewed `dev` revision, [b448db4f](https://github.com/aeskar/bifrost/commit/b448db4f07ec24a8cc7cc8ebc15973afb4583335).
- [ ] At the next authorized sync, compare the pinned import with the chosen upstream revision. Review the delta alongside the downstream changes, show conflict resolutions and update the checkpoint in the same PR.
- [ ] Attach the affected checks from an approved worker to that update before integration. The [baseline checks](https://github.com/aeskar/bifrost/pull/1/checks) were cancelled or skipped. The [upstream comparison on 2026-12-05](https://github.com/maximhq/bifrost/compare/b448db4f07ec24a8cc7cc8ebc15973afb4583335...7cb678c4189c9818b733baa545cb3d5d8e9006ba) spans 283 commits. Import and conflict handling still need a reviewed update as evidence.

## F-002 Single-seat coding handoff

The [backlog row on PR #2](https://github.com/aeskar/bifrost/blob/84f53571b8116dca751b4c2d0910a237b8a99d51/docs/quartermaster/TRIAGE.md) belongs to that open change. Its [proposed scenarios](../../openspec/changes/team-overflow/specs/team-overflow/spec.md) describe the behavior documented or observed there. A human chooses a client and handles the issue. Service API fallback uses the existing [request contract](../features/retries-and-fallbacks.mdx) and [gateway implementation](../../core/bifrost.go#L5889).

The [candidate checklist](../../openspec/changes/team-overflow/tasks.md) identifies source coverage and the remaining acceptance checks.

## F-003 Quartermaster application

Use the existing project plan, triage and OpenSpec artifacts with the installed Quartermaster skill. The [application record](skill-application.md) indexes the review. For later applications, retain these IDs and distinguish evidence on an open PR from evidence on `dev`.

- [x] Reconcile the backlog, scenarios, code, tests and revision-specific evidence across the two downstream PRs.
- [ ] On admission of the public fork to an isolated Workload Pool route, validate the OpenSpec artifacts and run the installed application helper with `--require-applied` on the methodology PR head. Attach the job result before integration.
