# Function contract (reference)

Read `README.md` first. This file lists every function each site exposes. The schema for each input and output is in `schemas/`. Origins are in `origins.json`.

| Site | Local origin |
| --- | --- |
| Payer | `http://127.0.0.1:8080` |
| Clinic | `http://localhost:8081` |
| Care | `http://[::1]:8082` |

Each site needs its own host name. If two sites share one, the runtime's saved-key cookie is visible to both.

## Payer functions

Location: `sites/payer/bridge/bridge-actions.js`. Network name: `tidewater_coverage`. Front agent: `coverage_agent`.

Every function below has `callerOrigins` set to the clinic origin and the care origin only.

| Function | Effect | Input | Output | Notes |
| --- | --- | --- | --- | --- |
| `check_eligibility` | read | `member_id`, optional `date_of_service` | `schemas/coverage.json` | Returns plan and benefit figures. No name or date of birth. |
| `get_auth_requirements` | read | `procedure_code`, optional `diagnosis_codes` | `schemas/auth-requirements.json` | Says whether auth is needed and lists the checklist the rules engine will evaluate. |
| `submit_prior_auth` | **irreversible** | `schemas/prior-auth-request.json` | `schemas/prior-auth-response.json` | Opens a window on the payer origin showing the whole packet. After confirm, the rules engine decides. |
| `get_auth_status` | read | `auth_number`, `member_id` | `schemas/prior-auth-response.json` with `status` | Both fields are required, so a guessed auth number alone returns `not_found`. |

### How the payer decides

The rules table is `rules.json`. Fixed code reads it in this order:

1. Is the member eligible? If not, `NOT_ELIGIBLE`.
2. Does this procedure need auth? If not, `AUTH_NOT_REQUIRED`.
3. Are all required checklist items present? If not, `more_info_needed` with `missing_items` and `DOCUMENTATION_MISSING`.
4. Are the criteria met? If so, `approved` with an auth number and `CRITERIA_MET`. If a red-flag symptom is present, `approved` with `RED_FLAG_EXEMPT`. Otherwise `pended` with the reason.

First rule, procedure 72148 (MRI lumbar spine without contrast): at least 6 weeks of conservative therapy (`conservative_therapy_weeks`) and no red-flag symptoms (`red_flag_symptoms`), or a red-flag symptom that exempts the 6-week requirement.

The model never sets the decision, reason code or auth number. It only explains them.

## Clinic functions

Location: `sites/clinic/site-actions.js`. Front agent: `auth_coordinator`, with `chart_reader` and `packet_builder` behind it.

| Function | Effect | Callable by an agent? | Output | Notes |
| --- | --- | --- | --- | --- |
| `get_patient_chart` | read | yes, `chart_reader` only | chart facts for the selected synthetic patient | Never leaves the clinic origin. |
| `get_order` | read | yes | `schemas/service-request.json` | |
| `record_saving` | write | **no** | none | Called by page code after a verified outcome. See `DECISIONS.md`, decision 2. |

The clinic calls the payer network and nothing else. Its `allowed_peers` is the payer origin, plus CMS Rate Oracle if we add it.

## Care functions

Location: `sites/care/site-actions.js`. Front agent: `care_finder`.

| Function | Effect | Callable by an agent? | Input | Output | Notes |
| --- | --- | --- | --- | --- | --- |
| `get_slots` | read | yes | procedure code | list of `schemas/appointment-slot.json` | Two or three imaging centers. |
| `book_slot` | **irreversible** | yes | `slot_id` only | booking reference | Confirmed in the care site's own dialog showing center, time and estimated cost. Page code first checks the auth status and that the center is in network, and refuses with a reason if not. |

The estimated cost (`patient_estimate`) is computed by page code from the payer's benefit figures and the center's price. A model does not calculate it.

## Cost meter

Location: `shared/cost-meter.js`. Written after the contract is agreed.

- Input: `schemas/cost-event.json`.
- Saving per event: manual cost minus agent cost, priced from `rates.json`. Minutes are priced at the staff rate of $45 per hour. Dollar workflows use the dollar figures.
- Only page code adds events. The page shows a running total and links to `admin-burden-model/`.

## Strictness rules every site follows

- Inputs are validated against the schema before any function runs. A bad input returns `{ok: false, reason}` and changes nothing.
- A thrown error is reported to the agent as an unknown outcome. Use it only for real failures.
- Every irreversible function has a read-only check that runs first.
- No function takes or returns a name, email, phone number or address.
