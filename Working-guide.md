## Keep one simple flow

**Backlog → Ready → In progress → Review → Done.** Use `blocked` or `decision-needed` only when helpful; they are flags, not extra stages.

1. **Capture:** reconcile a finding against code, evidence and existing issues. Reuse the issue when the work already exists; do not reopen completed history as new work.
2. **Choose:** give the issue a clear outcome, scope and completion checks. Put it in an initiative only when selected. Record an owner and any real dependency before starting.
3. **Deliver:** implement within the repository guardrails, attach relevant evidence and move to Review when the outcome is ready to assess.
4. **Close:** after acceptance checks pass, mark Done, close the issue and update any changed product decision or operating guidance.

A **Project represents one focused initiative/epic**. Its short description names the outcome; its linked Wiki section records scope, included issues and completion conditions. The current example is [AI authoring Phase 3](AI-authoring-Phase-3). Other backlog issues do not need speculative projects or duplicate epic tickets.

## What to update where

- **Wiki:** shared product knowledge, decisions and working guidance.
- **Issue:** scope, acceptance, owner, evidence and live progress. Maintain one `status:*` label; a Project column should agree with that label, not introduce a different workflow.
- **Project:** a view of existing issues for an initiative. Use the same five states; do not copy tickets or maintain progress percentages in the Wiki.
- **Repository:** executable [agent guardrails](https://github.com/scothinks/project-ve/blob/main/docs/codex/skills/project-ve-guardrails/SKILL.md), tests, migrations, code-coupled instructions and evidence.

Whoever changes a capability, decision or workflow updates its short Wiki section and the relevant technical record in the same handover. An initiative start/finish, accepted decision or release is the trigger; no recurring reporting ceremony is needed. Preserve historical evidence and label superseded instructions clearly instead of maintaining competing current narratives.

## Validate and hand over

Follow the canonical guardrails' testing cadence: focused checks as meaningful changes land, broader checks after related changes are integrated, and affected checks after fixes. Security, CI and release gates remain mandatory. Keep exact commands and results with the implementation evidence, including checks not run.

A local pass proves only the tested local revision and environment. Hosted readiness needs the deployed revision, migration ledger and target-environment evidence. The [package scripts](https://github.com/scothinks/project-ve/blob/main/package.json) and [CI workflow](https://github.com/scothinks/project-ve/blob/main/.github/workflows/ci.yml) define executable commands. CI/release policy reconciliation is separately tracked in [#64](https://github.com/scothinks/project-ve/issues/64); documentation does not change that policy or authorise deployment.

A handover needs only: **outcome and issue links; changed files/revision; checks and gaps; next action or blocker; local versus hosted state.** Link evidence rather than copying long logs. Publish only sanitised summaries in the public Wiki and issues; keep credentials, private diagnostics and operational inventories out.
