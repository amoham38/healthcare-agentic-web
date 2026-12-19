# Decisions needed

Each item says what the question is, what we know, the options, and a recommendation. Read `README.md` section 3 first. Nothing below is built until you decide.

Status key: **open** means nobody has decided.

## 1. What number does the demo show for prior authorization? (open)

**Facts.** The demo script says "20 minutes to 2 minutes, $13.50 saved". The cost model (`admin-burden-model/index.html`) sets agent time for prior authorization at 8 minutes. At the model's $45 per hour, 20 minus 8 is 12 minutes, which is $9.00. 20 minus 2 is 18 minutes, which is $13.50.

**Options.**

| Option | Result | Cost |
| --- | --- | --- |
| A. Keep 8 minutes in the model | Demo says $9.00 | Matches the model. The demo number is smaller. |
| B. Change the model to 2 minutes and label it "staff touch time: one question and one confirmation" | Demo says $13.50 and the model agrees | The model's total saving rises. Judges may question a 2-minute figure, so the label must say it is an assumption. |
| C. Keep both numbers | Demo and model disagree | A judge who opens both will see it. Do not choose this. |

**Recommendation.** B. The demo itself involves about 2 minutes of staff time, and you can time it. Update the label and the "Source for today" column in the model so the assumption is visible.

## 2. Can an agent record savings? (open)

**Facts.** `record_saving` adds an amount to the on-screen counter. The skill says `write` functions run without a confirmation dialog. If an agent can call it, a model can add a saving that did not happen.

**Options.**

| Option | Result |
| --- | --- |
| A. Agent can call it | Simple. The counter can be wrong if the model errs. |
| B. Only page code calls it, after a verified outcome (for example `approved` with an auth number) | The counter reflects real results. Slightly more code. |

**Recommendation.** B. A savings figure we show judges should come from outcomes, not from model output.

## 3. How do we describe "runs in the browser" against the cost model's "hosted agent"? (open)

**Facts.** The cost model marks prior authorization as "Hosted agent", because real health data needs a server-side agent on a model covered by a business associate agreement. Our demo runs in the browser on synthetic data.

**Options.**

| Option | Result |
| --- | --- |
| A. Say it plainly in the README and Devpost text: the demo shows the protocol, production would be hosted | Honest and consistent with the model. |
| B. Say nothing | A reader may think browser-run agents are fit for real patient data. They are not. |

**Recommendation.** A.

## 4. How does `get_auth_status` find an authorization made in a different frame? (open, needs a test first)

**Facts.**
- `submit_prior_auth` runs in a **window** on the payer origin.
- `get_auth_status` runs in a **hidden frame embedded in the clinic or care page**.
- Browsers may keep separate storage for a frame embedded in another site. If so, the frame cannot read what the window stored. I have not tested this.

**Options.**

| Option | How | Cost |
| --- | --- | --- |
| A. Derive auth numbers from the request and pre-seed the payer's synthetic members | No stored state. Status is recomputed. | Works only for fixed demo data and numbers the code can recompute. |
| B. Store state in browser storage on the payer origin | Simple | May fail if storage is partitioned. |
| C. Add a server function | Real persistence | Breaks "static hosting only". Avoid. |

**Recommendation.** First run a 10-line test in Chrome that writes from the window and reads from the frame. If it works, use B. If not, use A.

## 5. Is the confirmation window enough, given the 140-character consent card? (open)

**Facts.** The consent card shows 140 characters of the request. The packet will be longer. The payer window shows the whole packet before anything is submitted.

**Options.**

| Option | Result |
| --- | --- |
| A. Accept it: the window is the control | Matches the skill's design. |
| B. Also keep the request short, with the key facts first | Both controls exist. A little more prompt work. |

**Recommendation.** A and B together. B costs little and makes the card more useful.

## 6. How is the no-key demo mode built? (open, not yet investigated)

**Facts.** Judges may not have a model key. The skill forbids a `demo_mode` flag inside the network file. I have not yet read how the runtime lets a page replace the model. A scripted replay would have to live in the page code, not in the network.

**Next step.** Read `runtime/model.js` and `runtime/llm.js` to see whether a scripted model can be plugged in without editing `runtime/`, which the skill forbids. Then choose.

## Decided already

| Decision | Result |
| --- | --- |
| Git host | GitHub, `amoham38/healthcare-agentic-web` (private for now). GitLab, `am252296/healthcare-agentic-web`, holds an older copy. |
| `callerOrigins` | Exact clinic and care origins on every payer function. Never `"*"`. |
| Irreversible functions | `submit_prior_auth` and `book_slot`. Both need a person to confirm. |

## 7. Architecture (decided 2026-12-19)

Hybrid: each organization has a spec-conforming static site and its own hosted agent. Hosted agents message each other directly and act on events. See `ARCHITECTURE.md`. This replaces the browser-only design in `README.md` section 3 as the target. Reason: you asked for agents that act on their own and are independent of each other, which browser-only agents cannot do.

## 8. Where a person confirms (decided 2026-12-19)

Agents act autonomously until an irreversible step. They then queue a pending action and stop. A person confirms it on the organization's own static site. Keeps the rule that irreversible actions need a person.

## 9. Which side confirms a submission? (open)

**Facts.** The handoff says irreversible actions are confirmed in the **receiving** site's window. With hosted agents the payer receives `auth.submit` with nobody present. The payer's decision is made by its rules engine.

**Options.**

| Option | Result |
| --- | --- |
| A. The sender's person confirms (clinic staff), then the payer's code decides automatically | Fits an autonomous flow. Moves the confirmation from the handoff's rule. |
| B. A person at the payer also confirms every submission | Matches the handoff, but the payer has no person in this demo, so it blocks the flow. |

**Recommendation.** A.

## 10. Hosting and key custody (open)

**Facts.** The hosted agents need a server host, a server-side model key and a spending cap. You need to create the accounts. A leaked or abused key costs money.

**Options.**

| Option | Result |
| --- | --- |
| A. Cloudflare Workers, three Workers, one per organization | Static sites can be on Cloudflare Pages in the same account. I have not checked the free-plan limits. |
| B. Another host, such as Netlify functions or a small VM | Possible. More setup. |

**Recommendation.** A, after a spike confirms the limits (see `ARCHITECTURE.md`, "What I propose to build first").

## Effect of decision 7 on earlier decisions

- Decision 4 (`get_auth_status` state) is probably settled: the payer agent keeps real state on the server, so no workaround is needed.
- Decision 6 (no-key demo mode) matters more: visitors who trigger a run spend the server's key.

## 11. Who counts as "a person" in the public demo? (open)

**Facts.** A public demo has no real clinic staff or patient, but irreversible steps need a person to confirm. See `ARCHITECTURE.md` section 8.4.

**Options.**

| Option | Result |
| --- | --- |
| A. A "Sign in as demo staff" button gives a session with no password, rate-limited | Judges can try it. Anyone can confirm. Acceptable because the data is synthetic. |
| B. A passcode given on the Devpost page | Slightly harder for the public. More friction for judges. |

**Recommendation.** A.

## 12. Does the clinic site show a combined savings meter? (open)

**Facts.** Each agent keeps its own cost totals. The clinic site could fetch the other two and show the sum.

**Options.**

| Option | Result |
| --- | --- |
| A. Show the sum, with a fallback to its own total if a fetch fails | One headline number for the video. Needs public read access to each agent's totals. |
| B. Each site shows only its own | Simpler. The video has to add them up. |

**Recommendation.** A.
