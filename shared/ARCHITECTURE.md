# Architecture: hybrid (static sites plus hosted agents)

Status: **proposed**, based on decisions 7 and 8 in `DECISIONS.md`. It replaces the browser-only description in `README.md` section 3 as the target. Read `README.md` for the platform's terms.

## Why this design

Goal: three organizations' agents that **act on their own** and are **independent of each other**.

A browser-only agent cannot do either. It exists only while a tab is open, and it runs inside another site's page on that visitor's model key. So each organization gets two parts.

| Part | Purpose | Runs where |
| --- | --- | --- |
| **Static site** (as already designed) | The spec-conforming public face. Publishes the manifest, the network, the bridge. Where a person confirms actions and watches what the agent did. | Static hosting, in the visitor's browser |
| **Hosted agent** (new) | The organization's own agent. Has its own state, its own model calls, its own secret, and runs when something happens, with no tab open. | A small server function per organization |

The static sites keep the challenge's conformance check (`conformance/check_site.mjs`) passing. The hosted agents add the independence.

## The three hosted agents

| Agent | Organization | Its own state | Its own tools |
| --- | --- | --- | --- |
| `clinic-agent` | Harbor Family Clinic | orders, charts, queue of pending actions | read chart, build packet, send message to a peer |
| `payer-agent` | Tidewater Health Plan | members, rules table, issued authorizations | the rules engine (code), look up status |
| `care-agent` | Marrow Care | imaging centers, slots, bookings | list slots, compute estimate, send message to a peer |

Each is a separate deployment with a separate secret and a separate model key. None can read another's state. They exchange only messages.

## How agents talk to each other

- Each hosted agent publishes an agent card at `/.well-known/agent-card.json` (the A2A convention the spec mentions in section 3.3) and accepts messages at `/a2a`.
- A message is JSON: a short text plus a data part that must match a schema in `shared/schemas/`. The receiver rejects anything else (`additionalProperties: false`).
- Each message carries the sender's name and a signature (HMAC with a secret shared per pair of agents). A receiver ignores messages from any agent not on its own allowlist.
- Messages are asynchronous. A reply can be a later message to the sender's `/a2a`, not the answer to the same request.

### Messages

| From | To | Message | Data schema |
| --- | --- | --- | --- |
| clinic | payer | `eligibility.check` | `member_id` |
| clinic | payer | `auth.requirements` | `procedure_code`, `diagnosis_codes` |
| clinic | payer | `auth.submit` | `prior-auth-request.json` |
| payer | clinic | `auth.decided` | `prior-auth-response.json` |
| clinic | care | `referral.ready` | procedure code, `auth_number`, `member_id` |
| care | payer | `auth.status` | `auth_number`, `member_id` |
| care | payer | `eligibility.check` | `member_id` |

## What "acts on its own" means here

An event starts a run. Nobody opens a chat.

1. **Trigger.** A new order appears in the clinic's state (in the demo, a button on the clinic site creates it).
2. **Clinic agent** reads the chart, asks the payer for eligibility and requirements, fills the checklist, and sees one missing answer.
3. **It cannot answer that itself.** It creates a pending action, "Ask staff: weeks of conservative therapy?", and waits.
4. **Staff** see it on the clinic site, answer it, and open the confirmation window for the submission. That is the only human step.
5. **Clinic agent** sends `auth.submit` to the payer.
6. **Payer agent** runs its rules engine, records the result, and sends `auth.decided` back.
7. **Clinic agent** sends `referral.ready` to the care agent. The cost meter records the saving.
8. **Care agent** checks status and cost with the payer, compares centers, and queues `book_slot` for the patient to confirm on the care site.

## Where people confirm (decision 8)

Agents act on their own until an irreversible step. At that step the agent writes a **pending action** into its own state and stops. A person confirms it in a window on **that organization's own static site**. Irreversible steps are `auth.submit` (clinic staff confirm) and `book_slot` (the patient confirms).

This changes one rule from the handoff. The handoff says an irreversible action is confirmed in the **receiving** site's window. Now the person who confirms is on the **sending** side, because the payer receives a submission with nobody present. The payer's own rules engine is code, so it decides automatically. See decision 9.

## How the static site relates to the hosted agent

- The page shows a live log of what its agent did, read from the agent's state.
- The page lists pending actions and opens the confirmation window.
- The page's chat, bridge and network still work as designed, so a visitor can also ask questions directly. This keeps the entry valid under the spec.
- The hosted agent never receives a visitor's model key. The agent uses a key held by the organization on the server.

## What this adds that the browser-only design did not have

| Item | Why it matters |
| --- | --- |
| A server host, one deployment per organization | Needs an account. Candidate: Cloudflare Workers, with Durable Objects for state and alarms or queues for events. Not yet verified against the free-plan limits. |
| A server-side model key | Anyone who triggers a run spends it. Needs a spending cap, a rate limit, and a scripted replay for visitors without a key. |
| Message signing and allowlists | Without them, anyone could post to `/a2a`. |
| A way to show it in under 2 minutes | The autonomous run must fit in the video. The demo trigger must be repeatable. |

## Risks

- **Spec fit.** The challenge judges "how well it uses the spec", and the spec's core idea is browser execution. A hosted agent is allowed (section 1.1) but is not what the conformance check tests. I do not know how judges will weigh it. The static sites must still pass fully.
- **Time.** Today is December 19. Submissions close January 11. That is 23 days for three sites, three hosted agents, the cost meter, the video and the Devpost text.
- **Cost abuse.** A public site that triggers a funded model is a target.
- **Two ways to do the same task.** A browser-run flow and a hosted flow both exist. Keep the hosted flow as the demo, and keep the browser flow only as far as conformance requires.

## What I propose to build first

1. A spike: one Worker with a stored state and one model call, answering `/a2a`, to check the limits before committing.
2. The payer agent first, because it is code-driven and has no model dependency for its decisions.
3. The clinic agent and its pending-action flow.
4. The care agent.
5. The static sites and their live logs.
