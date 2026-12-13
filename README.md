# SME Incident Triage

Incident triage prototype for small and medium-sized businesses (SMEs), built by **HACK-BLACKSITE**.

SMEs receive incident reports with no clear priority. This prototype turns each report into a scored, de-duplicated entry in a prioritized queue, suggests which team should own it, and leaves the final decision to a person.

## Links

- **Live demo:** https://hack-blacksite.github.io/sme-incident-triage/
- **Devfolio project:** https://devfolio.co/projects/sme-ain-cident-rtriage-4d19
- **Video walkthrough:** [demo-sme-incident-triage.mp4](demo-sme-incident-triage.mp4) (recorded with the original prototype; the current interface may differ)
- **Source:** [index.html](index.html) — the whole app is this single file

## What this version actually does

- Scores every incident with a transparent, published formula (below) and ranks the queue instantly: open incidents first, highest score first.
- De-duplicates reports: a new report with the same normalized title, branch/zone and category as an **open** incident is merged into it instead of creating a second entry. The report count goes up, `people affected` keeps the highest value, and urgency keeps the highest level. A match against a resolved incident creates a new entry, so recurrences stay visible.
- Suggests a category from keywords in the title (for example, "water", "leak" or "flood" suggest `water`) and suggests an owner team per category. Both are suggestions; the user can change the category before submitting.
- Shows a summary (open, resolved, people affected by open incidents, top priority) and a per-incident score breakdown.
- Lets the user resolve, reopen and delete incidents, and reset the 3 sample incidents.
- Saves incidents in the browser's `localStorage` (key `sme-triage-v2`; data saved by the original version under `sme-triage` is migrated and de-duplicated on first load). Saved data is validated on load, and user text is rendered with `textContent`, never as HTML.
- Works offline as a single file: no build step, no dependencies, no network calls.

## What this version does not do

- There is **no server, account system, database or AI API call** in this version. Scoring, duplicate detection and suggestions are deterministic rules that run on the device, so results are explainable and testable.
- Data lives in one browser on one device. It is not shared between teammates, and clearing browser storage deletes it.
- There are no notifications, attachments, comments or audit history yet.

AI-assisted classification (for example with a Gemini model called from a backend, so no API key is exposed in the browser) is a planned next step, not part of the current demo.

## Scoring formula

```text
score = urgencyWeight x 10 + categoryWeight x 5 + min(peopleAffected, 100)
```

| Urgency  | Weight | | Category  | Weight | Suggested owner      |
|----------|--------|-|-----------|--------|----------------------|
| low      | 1      | | safety    | 5      | Security & facilities |
| medium   | 3      | | health    | 5      | People & safety       |
| high     | 6      | | water     | 4      | Facilities            |
| critical | 10     | | power     | 3      | IT & facilities       |
|          |        | | transport | 2      | Operations            |
|          |        | | other     | 1      | Operations triage     |

Priority bands: **P1 Critical** score >= 150, **P2 High** >= 90, **P3 Medium** >= 50, **P4 Low** < 50.

Sample data check: "No water since morning" (critical, water, 120 people) scores 100 + 20 + 100 = **220 (P1)**; "Street light out near market" (high, safety, 40) scores 60 + 25 + 40 = **125 (P2)**; "Bus stop sign damaged" (low, transport, 10) scores 10 + 10 + 10 = **30 (P4)**.

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser. That is all: there is nothing to install or build.

Or use the [live demo](https://hack-blacksite.github.io/sme-incident-triage/) hosted with GitHub Pages from the `main` branch.

## Privacy and security

- Reports never leave the device in this version; they are stored only in `localStorage`.
- Incident titles and zones are inserted into the page as text, so HTML typed into a report cannot execute or alter the page.
- Corrupted or hand-edited saved data is sanitized on load (unknown categories/urgencies fall back to safe defaults, counts are clamped), so a bad stored value cannot break the queue.

## Manual test checklist

1. Open the demo: the 3 sample incidents appear ranked 220, 125, 30, with top priority "220 · No water since morning".
2. Submit the pre-filled "POS terminals offline" (Tocumen, power, high, 25 people): it is added with score 60 + 15 + 25 = **100 (P2)**, suggested owner "IT & facilities".
3. Submit the exact same report again: no new entry appears; the existing one shows **2 reports** and a "Duplicate detected" message.
4. Add a report titled `<b>test</b>`: it is displayed literally as text, not rendered as bold HTML.
5. Resolve an incident, reload the page: it stays resolved at the bottom of the queue and can be reopened.
6. Try to submit with an empty title: the form refuses and asks for the missing field.
7. Click "Reset sample data", then "Click again to confirm reset": the queue returns to the 3 sample incidents.

## Project structure

```text
index.html                      The complete app (HTML, CSS and JavaScript in one file)
README.md                       This document
demo-sme-incident-triage.mp4     Video walkthrough of the original prototype
```

## Roadmap

- Shared multi-user queue with a backend, accounts and role-based routing.
- AI-assisted classification and duplicate detection on the server, with human review before anything is dispatched.
- Notifications to the suggested owner team and an audit trail of status changes.
- Export (CSV) and reporting by branch, category and response time.

## License

No license file has been added yet, so default copyright applies. Contact HACK-BLACKSITE before reusing this code.
