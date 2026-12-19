# Start here

Read this file first, then `DECISIONS.md`. `contract.md` is a reference you look things up in.

## 1. What we are building

A hackathon entry for the Cognizant Open Agentic Web Challenge. Submissions close January 11, 2027.

We build **three small static websites**. Each has a chat assistant that runs in the visitor's browser. Together they show one task: getting a prior authorization for an MRI, across a clinic, an insurer and a patient, with the time and money saved shown on screen.

Prior authorization means the insurer must approve a procedure before it happens. Today, clinic staff do it by phone, fax or a payer portal. The cost model in `admin-burden-model/index.html` puts it at about 20 minutes of staff time per request, and it is the largest administrative cost in the model.

All data is synthetic. No real patient information appears anywhere.

## 2. The three sites

| Site | Pretend organization | Who is using it | What its assistant does |
| --- | --- | --- | --- |
| `sites/payer` | Tidewater Health Plan (insurer) | Nobody directly. Other sites call it. | Explains coverage decisions. Code makes the decisions. |
| `sites/clinic` | Harbor Family Clinic | Clinic staff | Reads the patient's chart, asks the payer what is needed, fills in the paperwork, submits. |
| `sites/care` | Marrow Care | The patient | Compares imaging centers, checks the approval and cost with the payer, books a slot. |

Each site is its own web address (origin). The names are placeholders.

## 3. How the platform works (this is what the rest depends on)

> **Target design changed.** This section describes the browser-run flow, which stays as the conformance surface. The main demo now uses hosted agents that act on their own. See `ARCHITECTURE.md`.

The platform is the Open Agentic Web spec and the skill in `agentic-web/skills/agentify-website`. These facts come from `references/linking.md` in that skill.

1. **Everything runs in the visitor's browser.** There is no server of ours. A site publishes static files: a page, a network file (the agents and their instructions), and a manifest. The visitor's browser runs the agents using the visitor's own language-model key.
2. **A site can run another site's agents.** When the clinic's assistant needs the payer, the clinic's page downloads the payer's network file and runs the payer's agents **inside the clinic's page**, on the clinic visitor's key. The payer's server is not involved, because there is none.
3. **Before that, the visitor must approve.** A consent card shows the payer's address and the first 140 characters of the request. Nothing is sent until the visitor clicks Allow.
4. **The payer's agents can act, but only through the payer's bridge.** The bridge is a hidden page on the payer's origin. It exposes a short list of functions. A **read** function runs in the hidden page and returns data. An **irreversible** function opens a **window on the payer's origin**, shows what will happen, and runs only after a person clicks confirm there.
5. **The payer decides who may call each function** with `callerOrigins`, a list of exact origins. The check is against the page the visitor is on. So `callerOrigins` lists the clinic and the care site, and nothing else.
6. **The payer's agents receive only the request text.** They get no chat history and no private data from the clinic. (The spec calls private data `sly_data`.)

### One call, step by step

Staff at the clinic ask: "Do we need auth for a lumbar MRI for this patient?"

1. The clinic's `auth_coordinator` agent calls its `chart_reader` agent. That agent calls the clinic's own function `get_patient_chart`. This stays on the clinic's origin.
2. `auth_coordinator` decides to ask the payer. The consent card appears with the payer's address and the start of the request. Staff click Allow.
3. The browser downloads the payer's manifest and network file and loads the payer's bridge in a hidden frame.
4. The payer's `coverage_agent` runs in the clinic's browser. It calls the bridge functions `check_eligibility` and `get_auth_requirements`. Each runs in the hidden frame on the payer's origin. The results are the payer's real rules, not model guesses.
5. The clinic's agents fill in the checklist from the chart and ask staff for anything missing. Staff answer.
6. In a later message, the payer's `coverage_agent` calls `submit_prior_auth`. A window opens on the payer's origin and shows the whole packet. Staff click confirm there.
7. The payer's rules engine, which is ordinary code, returns approved, pended or more-info-needed, with a reason code and an auth number. The model only explains the result.
8. Clinic page code, not an agent, records the time saved in the cost meter.

### Limits that shape the design

- **One call to the payer per staff message.** The runtime allows 1 call per partner network per message, 4 partner calls in total, 24 agent calls and 90 seconds. So eligibility and requirements go in one request to the payer. Submission happens in a later message.
- **A request is text, written by a model.** The model turns it into the function arguments on the payer side. So the payer must validate every argument strictly, and the window must show the full packet.
- **The consent card shows 140 characters.** The payer receives all of the request. The window is the only place the person sees everything before anything happens.

## 4. Data that crosses from the clinic to the payer

Only these: `member_id`, `procedure_code`, `diagnosis_codes`, `requested_date`, `answers` (short checklist values), `idempotency_key`.

Never: name, date of birth, address, phone, chart text, `patient_ref`, `order_id`, provider NPI.

The payer's schemas set `additionalProperties: false`, so any other field is rejected.

## 5. Words you will meet

| Word | Meaning here |
| --- | --- |
| Origin | A site's web address: scheme, host and port. Browser security is enforced per origin. |
| Network | The set of agents a site publishes, in one file, written in HOCON/JSON. |
| Front agent | The agent visitors, or other sites, talk to first. Other agents in the network support it. |
| Bridge | The hidden page on a site that exposes functions to other sites. |
| `callerOrigins` | Per function, the exact origins allowed to call it. `"*"` would allow every site. We do not use it. |
| Read / write / irreversible | Effect of a function. Irreversible functions need a person to confirm in a window. |
| Consent card | The box that asks the visitor to approve contacting another site. |
| `sly_data` | The spec's name for private data kept apart from chat text. Our cross-site calls carry none. |
| Idempotency key | A value that makes a repeated submit return the first result instead of creating a second authorization. |
| Rules engine | Plain code on the payer site that decides coverage from a rules table. |

## 6. Where things are

| Path | What |
| --- | --- |
| `shared/README.md` | This file |
| `shared/contract.md` | Every function: inputs, outputs, effect, who may call |
| `shared/DECISIONS.md` | Open choices that need an owner |
| `shared/schemas/` | JSON Schemas for the data in `contract.md` |
| `shared/rates.json` | Cost figures copied from the cost model |
| `shared/origins.json` | Local web addresses for the three sites |
