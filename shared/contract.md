# Shared function contract

Three static sites, three origins, synthetic data only. This file is the contract every site is built against.
Schemas are in `schemas/`; origins in `origins.json`; cost rates in `rates.json`.

## How a cross-site call really works (from the skill's `references/linking.md`)

This differs from the picture "the clinic's agent calls the payer's agent":

1. The clinic page's agent hands a **short text request** to the payer's network (a consent card shows the payer's host and the **first 140 characters**).
2. The payer's published network is loaded and run **in the clinic visitor's browser**, on the visitor's model and key. It gets only the request text: no chat history, no `sly_data`.
3. The payer's agents call the payer's **bridge actions** (`bridge/bridge-actions.js`). Reads run in a hidden frame on the payer's origin. Irreversible actions open a **window on the payer's origin** where the person confirms.
4. `callerOrigins` is checked against the **page the visitor is on** (clinic or care), so exact origins work.

Consequences for the design:

- `sly_data` never crosses, because the runtime sends none. The real privacy boundary is (a) the payer's strict input schemas (`additionalProperties: false`) and (b) the request text the clinic agent writes. The clinic's instructions must say: put only member ID, codes and checklist answers in a request, and put the key facts in the first 140 characters.
- A model turns the request text into the bridge action's arguments, so schemas must be strict and the payer window must display the **full packet** for confirmation.
- Write-class actions called through a bridge run in the owner's window, so confirmation always happens on the receiving origin.

## Origins (local)

| Site | Origin | Visitor |
| --- | --- | --- |
| Payer: Tidewater Health Plan | `http://127.0.0.1:8080` | none; its page is a plan portal and rules viewer |
| Clinic: Harbor Family Clinic | `http://localhost:8081` | clinic staff |
| Patient: Marrow Care | `http://[::1]:8082` | patient |

Payer `callerOrigins` for every function: exactly the clinic and care origins. Never `"*"`.

## Payer: `sites/payer/bridge/bridge-actions.js`

All four run on the payer origin. Network `tidewater_coverage`, front agent `coverage_agent`. Code decides; the agent only explains.

| Name | Effect | Input | Output | Notes |
| --- | --- | --- | --- | --- |
| `check_eligibility` | read | `{member_id, date_of_service?}` | `coverage.json` | Synthetic members only. No name or DOB returned. |
| `get_auth_requirements` | read | `{procedure_code, diagnosis_codes?}` | `auth-requirements.json` | Public policy from the rules table. |
| `submit_prior_auth` | **irreversible** | `prior-auth-request.json` | `prior-auth-response.json` | Opens payer window; shows the whole packet; person confirms; the rules engine decides. Idempotent on `idempotency_key`. |
| `get_auth_status` | read | `{auth_number, member_id}` | `prior-auth-response.json` (with `status`) | Needs both, so a guessed number alone returns `not_found`. |

Rules engine (`rules.json` + fixed code), first rule: **72148 lumbar MRI** needs ≥6 weeks conservative therapy (`conservative_therapy_weeks`) and no red-flag symptoms (`red_flag_symptoms`), or a red-flag code that exempts it (`RED_FLAG_EXEMPT`). Decision order: eligibility → auth required? → required checklist items present → criteria. Missing items give `more_info_needed` with `missing_items`; criteria not met gives `pended` with `THERAPY_DURATION_NOT_MET`; all met gives `approved` with an auth number.

## Clinic: page actions in `sites/clinic/site-actions.js`

| Name | Effect | Agent tool? | Notes |
| --- | --- | --- | --- |
| `get_patient_chart` | read | yes (`chart_reader` only) | Returns chart facts for the selected synthetic patient. Stays on the clinic origin. |
| `get_order` | read | yes | `service-request.json` |
| `record_saving` | write | **no** | Called by page code after a verified outcome (for example an `approved` response). See open question 2. |

Agents: `auth_coordinator` (front), `chart_reader` (holds `website_get_patient_chart`), `packet_builder` (builds the structured answers; has no tools that leave the site). Only `auth_coordinator` calls the payer network, and the clinic manifest's `allowed_peers` is exactly the payer origin (plus the optional CMS Rate Oracle origin).

## Patient: page actions in `sites/care/site-actions.js`

| Name | Effect | Agent tool? | Notes |
| --- | --- | --- | --- |
| `get_slots` | read | yes | `appointment-slot.json[]`, filtered to the procedure. |
| `book_slot` | **irreversible** | yes | Input `{slot_id}` only. Confirmed in the care site's own dialog with `reviewDetails` (center, time, estimate). Page code checks auth status and in-network first and refuses with a reason. |

Agent `care_finder` compares two or three centers. The estimate (`patient_estimate`) is computed by page code from `coverage.benefits` and `allowed_amount`. `allowed_peers` is exactly the payer origin (plus optional CMS Rate Oracle).

## Cost meter: `shared/cost-meter.js`

Input `cost-event.json`; cost per event is `(manual - agent)` priced with `rates.json` (minutes at $45 per hour, dollars as given). Events are appended by page code only. The model cannot add or edit one. The counter links to `admin-burden-model/`.

## Data that may cross to the payer (and nothing else)

`member_id`, `procedure_code`, `diagnosis_codes`, `requested_date`, `answers` (checklist item ids with boolean/integer/short code values), `idempotency_key`. Never: name, date of birth, address, phone, chart text, `patient_ref`, `order_id`, provider NPI.

## Open questions for you

1. **Demo claim vs. model.** The handoff says "20 min → 2 min, $13.50 saved". The cost model's prior-auth agent time is **8 minutes**, which gives $9.00 saved at $45/hour. Either (a) the meter uses the model's 8 min and the demo says "$9.00", or (b) I change the model's agent minutes to 2 and label it as "staff touch time: one confirmation and one question", so the two always agree. I recommend (b), since 2 minutes is what the demo shows, but it makes the headline saving larger, so it should be labeled as an assumption.
2. **`record_saving` as an agent tool.** The handoff lists it as a page action. If the agent can call it, a model can claim a saving that didn't happen, and the skill notes that `write` actions run without a dialog. I propose page code calls it only on a verified outcome. OK?
3. **Hosted vs. browser.** The cost model says prior authorization needs a *hosted* agent because of PHI. The demo runs in the browser with synthetic data. The docs should say so plainly: the demo shows the protocol, and production would use a hosted runtime on a model covered by a BAA.
4. **Status lookup without a server.** `submit_prior_auth` runs in a payer *window* and `get_auth_status` runs in a payer *hidden frame inside another site*. Browsers partition storage for third-party frames, so the frame will probably not see what the window stored. My plan is a stateless design: auth numbers are derived deterministically from the request, and the payer pre-seeds its synthetic members. I'll verify the storage behavior with a small test in Chrome before building on it.
5. **140-character card.** A full packet won't fit in the visible part of the consent card. The packet window on the payer origin shows everything before anything is submitted, which is the real control. Accepting that?
