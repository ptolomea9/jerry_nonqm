# Jerry Non-QM Outreach App — Project Context

## Stack
- Flask app, SQLite (`data/jerry_outreach.db`), Tailwind CDN
- Run: `python app.py` (port 5000)
- Seed: `python import_csv.py`
- Deploy: Railway, auto on push to `main`
- Remote: https://github.com/ptolomea9/jerry_nonqm.git

## Data
- 500 TX Non-QM leads, 480 with websites, 268 FB, 216 LinkedIn, 160 IG
- 7 tables: leads, lists, list_leads, flyers, message_templates, outreach_sessions, outreach_logs
- 7 blueprints: dashboard, leads, lists, flyers, templates, outreach, api
- 40 prefab message templates: 8 each for Instagram, LinkedIn, Facebook, TikTok, Email

## Features
- Template seed is idempotent (checks name+platform before inserting)
- Template UI: click-to-expand modal with Copy button + Escape to close
- Enrichment pipeline: none → enriching_urls → enriching_socials → enriching_emails → complete
- Re-enrichment supported (error lists retry, complete lists re-enrich)
- Pre-enriched CSVs auto-set to 'complete' on upload
- Outreach session: AJAX loop with keyboard shortcuts (S/X/O/M/C/B), lead_queue as JSON array
- Full UI redesign complete: indigo gradient heroes, white cards with ring-1, branded platform badges
