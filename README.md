# Nevada Brain & Spine Care — Retell AI backend

**Status: review/staging scaffold only. Not automatically connected to Retell, Render, NextGen or live patient message intake. Not approved for patient calls.**

This branch improves the October 19 Retell evaluation's **public-information behavior** without collecting or transmitting patient data. The Python endpoints are stateless, require a separate function bearer token and do not deliver messages or connect calls.

## Public endpoints and capabilities

| Endpoint | Result | Does it perform the action? |
| --- | --- | --- |
| GET `/health` | Returns service status | Health check only |
| POST `/retell/webhook` | Verifies Retell signature, discards event | No storage or call actions |
| POST `/retell/functions/office-routing` | Phone-hours boundary and routing labels | No call transfer |
| POST `/retell/functions/appointment-info` | Canonical YourHealthFile link and type-specific fallback | No live availability/booking |
| POST `/retell/functions/request-guidance` | Routine 3-business-day policy for an administrative category | No patient intake or fax |
| POST `/retell/functions/submit-message` | `success: false`, `message_submitted: false` | **Disabled** until approved secure intake exists |

All `/retell/functions/*` endpoints require `Authorization: Bearer <FUNCTION_BEARER_TOKEN>`. Public-info endpoints reject any unexpected arguments rather than accepting patient details. The `submit-message` endpoint intentionally fails closed. Do not use these endpoints for names, phone numbers, dates of birth, prescriptions, symptoms, records or PHI.

### Retell custom function setup (manual)

- `office_routing` → POST `https://YOUR-HOST/retell/functions/office-routing`, empty JSON `{}`.
- `appointment_info` → POST `https://YOUR-HOST/retell/functions/appointment-info`. Optional JSON: `{"request_type":"new"}`. Allowed types: `new`, `availability`, `reschedule`, `cancel`.
- In Retell custom functions, **turn on Payload: Args Only** so Retell sends only function arguments. The default full payload contains a `call` object with transcripts, which this public-information backend intentionally rejects. Do not send caller metadata or PHI.
- `request_guidance` → POST `https://YOUR-HOST/retell/functions/request-guidance`. Example `{"request_type":"medical_records"}`. Other categories: `fax`, `referral`, `outgoing_referral`, `forms`, `billing`, `refill`, `dose_change`, `other`. Routine outgoing referrals have a separate two-business-day target; routine records, faxes, and forms have a three-business-day target.
- Avoid adding `submit-message` to a live agent until a real compliant intake destination is configured and approved.
- For the already-existing MCP `get_appointment_guidance` tool, the fixed YourHealthFile URL is also available; **select and connect the correct tool in Retell**. See `mcp/README.md`.
- **Actual** `transfer_live_staff` and `transfer_urgent_postop` must be configured as Retell transfer nodes/actions with verified destinations; this code cannot perform a phone transfer.
- Paste and review `agent-instructions.md` inside the Retell agent. GitHub edits do not update the agent prompt on their own.

### Prompt and backend alignment (action needed)

The current Retell receptionist prompt (v2, December 30, 2026) collects caller name, date of birth and callback number and calls `send_office_message`. This backend's `submit-message` endpoint is disabled and must not receive that data. Before going live, either:

1. change the prompt to public-information only (no personal details collected; give phone, fax and hours), or
2. build and approve a secure message intake with BAAs in place, then connect `send_office_message` to it.

Until one of these is done, every message the agent tries to send will fail.

### Practice information (updated December 30, 2026)

This supersedes the October 20, 2026 schedule (live receptionist Wednesday and Thursday, 10:00 AM to before 2:00 PM; Friday clinic 10:00 AM-2:00 PM).

- **Live phone staff:** Wednesdays and Fridays, 8:00 AM to before 12:00 PM Pacific. Exactly 8:00 AM is inside the window; exactly 12:00 PM is outside it.
- **Office closed:** Mondays and Tuesdays.
- **Holiday closures:** Thursday, December 31, 2026 (New Year's Eve) and Friday, January 1, 2027 (New Year's Day). No patients seen and no live phone staff.
- **Clinic days:** Thursdays, 8:00 AM-5:00 PM, at the Sahara Avenue office, effective December 31, 2026. In January 2027, patients are also seen on Fridays at the Flamingo Road location.
- **Main office address (effective December 29, 2026):** 7475 West Sahara Avenue, Suite 104, Las Vegas, NV 89117.
- **January 2027 Friday visits:** 9488 West Flamingo Road, Suite 100, Las Vegas, NV 89147 (office space shared with Family Forte).
- **Main office phone:** 702-901-4233.
- **Surgery scheduling phone:** 702-350-2336.
- **Fax:** 702-946-0864.

**`office_policy.py` and its tests still implement the October 20 schedule.** Update them to match the schedule above before deploying. These GitHub instructions are not the live Retell agent.

The new-patient URL recorded in the existing MCP documentation is (the office-provided short link `https://tinyurl.com/Dr-Nagy` has not been independently redirect-verified):

https://www.yourhealthfile.com/providers/1289988/las-vegas-neurological-surgery-doctor.html

## Testing
```bash
pip install -r requirements.txt
python -m unittest discover -s tests -v
```

Tests use only synthetic input and mocked Retell signature verification. GitHub Actions runs the same checks for pull requests.

## Security and deployment gates

1. The repository is **public**. Never commit API keys, access tokens, transcripts, phone numbers, patient identifiers, clinical data or message payloads. (The practice's published business phone and fax numbers above are the only exception.)
2. The practice must authorize all vendors, hosting, access controls, BAAs, recording/transcript rules, audit logs, and retention before real calls or PHI are processed.
3. Store `RETELL_API_KEY` and `FUNCTION_BEARER_TOKEN` in an approved host secret manager, never in the repository.
4. Deploy to approved HTTPS hosting only after review. Do not attach a real patient phone line to this scaffold.
5. Separately implement and verify a secure request queue, message delivery acknowledgment, urgent-postop transfer, address, and scheduling/availability if desired. Do not claim any of these exist until verified.

Existing Twilio or Google Voice call forwarding is unchanged.
