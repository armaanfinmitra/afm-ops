# Apps Script

Paste the deployed script code here, one file per script.

- `lead-endpoint.gs` — receives the website lead form and appends a row to the Lead Sheet
- `followup-digest.gs` — daily 08:00 follow-up digest and Monday 09:00 scorecard

Rules:
- Replace the real Sheet ID and any token with `{{SHEET_ID}}` / `{{TOKEN}}`.
- Keep the form question names exactly as they are — the sheet columns depend on them.
