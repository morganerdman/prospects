# Research queue

`businesses.csv` is the active list: the Saturday walk-in route stops in route order (zone, then stop). Grok works only from this file.

`backlog.csv` holds 1,479 more leads, best score first. Not active. Grok never touches it; Morgan moves rows into `businesses.csv` when he's ready. Grok works top to bottom so the earliest Saturday's mockups are ready first. Morgan can add rows at the bottom anytime.

Columns:
- `name`, `gbp_link`: business name and Google Maps / Business Profile link
- `zone`, `saturday`, `stop`: which walk-in route and visit order
- `city`, `niche`, `website`: from the lead scrape (`website` is blank if they had none)
- `status`: blank = not started. Grok sets `RESEARCHED`, `SKIP` (has a current, decent website), `BLOCKED` (captcha/bot check), or `FAILED` (with notes)
- `slug`: the business's folder name, filled in by Grok
- `notes`: anything Grok wants Morgan to know

Never reorder or delete rows that already have a status.
