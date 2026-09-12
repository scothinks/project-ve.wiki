# Identity and entry experience

Project VE serves individual learners and organisations equally. The entry direction gives **Try a lesson** and **Create an organisation** equal prominence; organisation creation is self-service after authentication. [Identity & Entry](https://github.com/users/scothinks/projects/3) is the single initiative Project. Its issues hold live execution and evidence.

## Frozen creative identity

The user froze the creative direction on 7 September 2026:

**Aperture A.2; Open `project v/e`; aubergine; Source Sans 3 + Source Serif 4; Aperture product grammar; tenant-owned identity with the neutral “Learning on project v/e” endorsement.** Canonical text/accessibility name: **Project VE**. Conceptual relationships remain brand rationale, not brand decoding.

The Open signature uses Source Sans 3 letters at 600 and its native U+002F slash at 500, with .035em slash side spacing, .22em word gap and −.018em tracking. Preserve existing horizontal/compact arrangements and the A.2 relationship. No hidden-letter puzzle, separate slash symbol, new mark, palette or typography exploration is required.

The relationship between values and education is underlying rationale recognised after the original exploration. It resonates with platform/organisation and individual development/institutional objective; these are related perspectives, not a literal equation or hierarchy. An organisation may use the infrastructure for narrower training objectives without adopting the platform’s broader values framing. The signature need not explain any of this, and the endorsement must not imply tenant agreement with a brand philosophy.

The original exploration [#90](https://github.com/scothinks/project-ve/issues/90) and refinement [#95](https://github.com/scothinks/project-ve/issues/95) preserve accepted creative history. Their older pending-selection language is historical, superseded by the freeze. Creative acceptance does not establish production, physical reproduction or hosted validation.

## Adoption contract

The approved read-only audit and implementation plan define B0/G0 through B6/G6, including exact areas, semantic changes, exclusions, evidence and rollback boundaries. The existing Project groups the seven execution issues; do not maintain a second status list here.

[Approved audit](https://github.com/scothinks/project-ve/blob/2560bb69503307ad49b0858c34849e95d9b6d37d/docs/evidence/identity-adoption/2026-09-07/theme-adoption-audit-2026-09-07.md) · [implementation plan and migration gates](https://github.com/scothinks/project-ve/blob/2560bb69503307ad49b0858c34849e95d9b6d37d/docs/evidence/identity-adoption/2026-09-07/theme-adoption-migration-2026-09-07.md) · [token ledger](https://github.com/scothinks/project-ve/blob/2560bb69503307ad49b0858c34849e95d9b6d37d/docs/evidence/identity-adoption/2026-09-07/theme-adoption-migration-2026-09-07-tokens.md) · [CSV](https://github.com/scothinks/project-ve/blob/2560bb69503307ad49b0858c34849e95d9b6d37d/docs/evidence/identity-adoption/2026-09-07/theme-adoption-migration-2026-09-07-tokens.csv) · [consumer manifest](https://github.com/scothinks/project-ve/blob/2560bb69503307ad49b0858c34849e95d9b6d37d/docs/evidence/identity-adoption/2026-09-07/theme-adoption-migration-2026-09-07-tokens.json)

The terminal product token namespace is `--ui-*`. Twelve verified unused legacy tokens are removed first; 72 colour/role tokens are rewritten and retired atomically with the foundation; two font tokens retire with typography; at most 22 neutral one-hop adapters survive temporarily, and all disappear by G5. Mixed hue tokens never become brand aliases. Follow the published ledger rather than adding an indirection layer.

Tenant identity uses existing authorised name/short-name/logo data and a subordinate neutral endorsement. Do not reinterpret persisted accent enums, introduce arbitrary tenant colours/fonts, expose new tenant metadata, or change progress/delivery, XP, auth, publication or other product semantics through theming. Canonical engineering/P1.5 guardrails continue to apply; this is not P2 work.

Local gate completion and hosted rollout are different facts. B6 holds explicit local qualification and hosted approval/evidence conditions. A local build or G6 pass does not authorise deployment. The published plan/ledger are supporting specifications and baseline evidence, not a live competing task system.

## Approved entry journey

The final direction and revised copy were accepted on 12 September 2026 under
[#91](https://github.com/scothinks/project-ve/issues/91). The welcome opens with
**Live what you learn.** Individuals can try a short lesson before answering its
question and earning XP. Guests choose **Save my progress** to sign in or create
an account; signed-in learners receive eligible sample XP automatically.
Organisation entry stays equally prominent and carries its destination through
authentication. Welcome remains available on every visit; there is no seen-once
redirect and no mandatory marketing tour before signing in.

The compact account experience switches between login and signup with the
reference's horizontal circle sweep on desktop and vertical sweep on mobile.
Reduced motion presents the settled states directly. The welcome retains its
expanding/compacting shared-learning cards and separate mobile composition.
Credentials use the existing authentication system; confirmation, recovery,
consent, CAPTCHA, invitations and organisation access remain real product flows.

Each of the three fixed sample lessons earns 10 XP once per confirmed account,
including existing accounts (30 XP maximum across the samples). A guest retains
sample progress for 30 days in the same browser. Signing in or signing up carries
that progress into the account automatically; registration itself grants no XP.

Authentication continues to its normal destination. New-user welcome and
assessment, password recovery and organisation entry are not interrupted by a
saving screen. Server-verified sample progress is awarded through a separate
background request. Temporary failures retry without blocking learning; pending
progress can be retried when the learner returns in the same browser. Repeated
answers, requests or browsers do not award a sample twice.

New sample awards update the existing XP balance and are recorded in notifications,
subject to notification preferences. They do not open a toast, saving screen or
push-permission prompt during welcome/assessment. Rewards retain their existing
eligibility and redemption rules.

The reward card leads with **You’ve put a new idea to the test.**, then a smaller
**+10 XP earned** chip, the sentence **Lessons and missions earn XP you can use
for rewards.**, the save action for guests and the existing 30-day fine print.
Do not repeat the XP amount or place account-creation explanation beneath the CTA.

The static scroll-craft proposal is retained as design evidence. It remains an
isolated prototype; the connected implementation is in the React application.
The approved source copy inventory keeps its 251 stable IDs for future edits.
[Implementation and qualification](https://github.com/scothinks/project-ve/blob/codex/identity-adoption-b0/docs/evidence/theme-adoption/entry-integration.md)
records technical evidence and release limits. Live status stays in #91, #102
and the existing Project. Local qualification does not authorise hosted rollout.
