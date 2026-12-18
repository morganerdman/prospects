# Prospect mockup pipeline

This repo turns researched local businesses into live home page mockups for sales pitches.
Every folder at the root that doesn't start with `_` is one business. GitHub Pages serves the repo at
https://morganerdman.github.io/prospects/ so `<slug>/index.html` is that business's live mockup.

Two agents share this repo and hand off through the `Status:` line at the top of each `<slug>/pack.md`:
- **Grok (research + QA)** writes Part 1 of the pack, the photos, and `qa.md`.
- **Claude (you)** builds the mockups.

## Status flow
```
RESEARCHED -> DESIGNING -> BUILT -> QA IN PROGRESS -> READY FOR REVIEW -> (Morgan) LOGO ADDED -> FINAL -> SENT
                                                  \-> QA FAILED -> (Claude fixes) -> BUILT
                         after 2 failed fixes -> NEEDS MORGAN
```
Grok sets: RESEARCHED, BLOCKED, SKIP, QA IN PROGRESS, READY FOR REVIEW, QA FAILED.
Claude sets: DESIGNING, BUILT, NEEDS MORGAN, FINAL.
Morgan sets: LOGO ADDED, SENT.
Never change a status that isn't yours to pick up.

## A pipeline run
1. `git pull --rebase`.
2. Pick up, in this order, at most 10 businesses per run. Build them in parallel with subagents when you can, one business per subagent; each subagent follows "Building a mockup" and pushes only its own business folder:
   - `LOGO ADDED` -> re-skin (see below), set `FINAL`.
   - `QA FAILED` -> if `QA attempts` is already 2, set `NEEDS MORGAN` and stop on it. Otherwise read `qa.md`, fix every listed problem (in `index.html`, and in the pack if a fact was wrong there), add 1 to `QA attempts`, set `BUILT`.
   - `RESEARCHED` -> build (see below), set `BUILT`.
3. Rebuild `_review/index.html` (see below).
4. Commit each business separately with a clear message, `git pull --rebase`, push. Retry once on a push conflict.
5. If nothing needed doing, change nothing and don't commit.

Set `DESIGNING` and push it before you start a build, so no other run grabs the same business.

## Building a mockup
Inputs: `_template/template.html`, `_template/TOKENS.md`, `_template/DESIGN-RULES.md`, and the business's `pack.md`.

1. **Facts.** Google first. Facebook and Yelp only fill fields Google is missing. Skip anything Research notes list as a conflict or a likely error. If Research notes say FB MATCH UNSURE or YELP MATCH UNSURE, use nothing from that source. Never invent stats, years, licenses, reviews or FAQ answers.
2. **Name.** Use the business name in proper title case if the listing is all lowercase. If Google and Yelp/Facebook names differ, add it to "Questions to ask in person".
3. **Services.** Use the pack's Services list in its stated source order: Google profile, then Yelp Services Offered, then Google review tags. Max 4.
4. **Trust stats.** Stat 1 is always the Google rating. Stats 2-3 can be Yelp "Established in" ("Since 2019") or a Yelp rating, only if it is 4.5 or higher. Leave blank otherwise.
5. **Service areas.** Up to 4 cities. Use Yelp's service area (convert ZIP codes to their city names) if listed; otherwise nearby cities around the address.
6. **About and FAQ.** About uses Part 1 facts, including Yelp specialties, history and owner. FAQ only where the answer is known (hours, services, Yelp amenities).
7. **Testimonials.** 1-2 from Google or Yelp 5-star reviews, prefer Google, quoted exactly. Record the platform in the pack.
8. **Photos.** Choose from `photos/` (Google), `fb-photos/`, `fb-cover`, `yelp-photos/`, and `manual/` (Morgan's picks win). Yelp photos max out at 1000px: service cards and gallery only, not the hero, unless nothing else is 1200px+ wide (flag in pitch notes). Never edit or delete the source photos.
9. **Web images.** Save resized copies into `<slug>/web/` and point the image tokens there: hero max 1920px wide, everything else max 1200px, JPEG quality ~80. Owners open these on phones, so keep the page light.
10. **Logo.** If `manual/` has a file named `logo` (SVG or PNG), use it and pull brand colors from it. Otherwise use a clean wordmark in the header font. Never put `fb-logo-source` on the page; it's a low-res reference only.
11. **Design.** Follow `DESIGN-RULES.md`: locked sections stay locked, brand/type/radius/hero treatment are your call for this business. Never use Inter. Every token in `TOKENS.md` gets filled or blanked; no `{{` may remain.
12. **Fill Part 2 of `pack.md`**, write `<slug>/index.html`, and write `<slug>/brand-card.html`: color swatches with hex, both fonts set in the business name, a sample button and card at the chosen radius, one line on why.
13. **Pitch notes.** Fill "What their web presence is missing", a one-line hook, and questions to ask in person. Use Yelp search appearances ("you showed up in 2,910 Yelp searches with no website to send people to"), the owner's name if known, and any listing errors from Research notes. These never go on the page.

## Re-skin (LOGO ADDED)
Morgan has dropped `logo` into `manual/`. Swap the wordmark for the logo, re-derive brand colors from it, check contrast pairs in `DESIGN-RULES.md`, update brand-card.html and Part 2 Brand. Change nothing else. Set `FINAL`. Morgan may also ask for this directly in chat; same steps.

## Review page
Rebuild `_review/index.html` on every run that changed anything. Three groups, newest first:
1. **Ready for review** (READY FOR REVIEW)
2. **Needs Morgan** (NEEDS MORGAN), with the last qa.md problems listed
3. **Final** (FINAL)

One row per business: name, city, live mockup link (`https://morganerdman.github.io/prospects/<slug>/`), the brand card embedded or linked, the pack's pitch notes, and a link to its folder on GitHub. No build step, plain HTML. Never use Inter.

## Never
- Touch `_template/` unless Morgan asks.
- Touch `_queue/`. That's Grok's research list.
- Delete anything in `manual/`, `photos/`, `fb-photos/`, `yelp-photos/`.
- Remove the `noindex` tag.
