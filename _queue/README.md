# Research queue

`businesses.csv` is the list of businesses to research. The first rows are the Saturday walk-in route stops in route order (zone, then stop). After them come the BACKLOG rows (zone = BACKLOG), sorted best lead score first. Grok works top to bottom so the earliest Saturday's mockups are ready first. Morgan can add rows at the bottom anytime.

Columns:
- `name`, `gbp_link`: business name and Google Maps / Business Profile link
- `zone`, `saturday`, `stop`: which walk-in route and visit order
- `city`, `niche`, `website`: from the lead scrape (`website` is blank if they had none)
- `status`: blank = not started. Grok sets `RESEARCHED`, `SKIP` (has a current, decent website), `BLOCKED` (captcha/bot check), or `FAILED` (with notes)
- `slug`: the business's folder name, filled in by Grok
- `notes`: anything Grok wants Morgan to know

Never reorder or delete rows that already have a status.
