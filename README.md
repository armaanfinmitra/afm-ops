# afm-ops (private)

Internal working repo: code, workflows and SOP for the Armaan FinMitra lead system.

## Folders
- `apps-script/` — the lead endpoint and the follow-up digest script (placeholders only, no secrets)
- `n8n/` — workflow JSON exports
- `sheets/` — column lists for the Lead Sheet
- `sop/` — the written process

## Secrets
Never commit a token, key or webhook secret. Use `{{PLACEHOLDER}}` and keep the real value in
the Apps Script properties or n8n credentials.
