# Research queue

`businesses.csv` is the list of businesses to research. Morgan adds rows; Grok works through them.

Columns:
- `name`: business name
- `gbp_link`: Google Business Profile link
- `status`: blank = not started. Grok sets `RESEARCHED`, `SKIP` (has a decent website), `BLOCKED` (captcha/bot check), or `FAILED` (with notes)
- `slug`: the business's folder name, filled in by Grok
- `notes`: anything Grok wants Morgan to know

Add new rows at the bottom with `status` blank. Never reorder or delete rows that already have a status.
