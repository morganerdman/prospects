# Prospect mockup pipeline

This repo turns researched local businesses into live home page mockups for sales pitches.
Every folder at the root that doesn't start with `_` is one business. GitHub Pages serves the repo at
https://morganerdman.github.io/prospects/ so `<slug>/index.html` is that business's live mockup.

Two agents share this repo and hand off through the `Status:` line at the top of each `<slug>/pack.md`:
- **Grok (research + QA)** writes Part 1 of the pack, the photos, and `qa.md`.
- **Claude (you)** builds the mockups.

## Status flow
```
RESEARCHED -> DESIGNING -> BUILT -> QA IN PROGRESS -> READY FOR REVIEW -> (Morgan approves in _review/approvals.md) -> FINAL -> SENT
                                                  \-> QA FAILED -> (Claude fixes) -> BUILT
                         after 2 failed fixes -> NEEDS MORGAN
```
Grok sets: RESEARCHED, BLOCKED, SKIP, QA IN PROGRESS, READY FOR REVIEW, QA FAILED.
Claude sets: DESIGNING, BUILT, NEEDS MORGAN, FINAL.
Morgan sets: SENT. He approves styles by adding lines to `_review/approvals.md`.
Never change a status that isn't yours to pick up.

## A pipeline run
1. `git pull --rebase`.
2. Pick up, in this order, at most 10 businesses per run. Build them in parallel with subagents when you can, one business per subagent; each subagent follows "Building a mockup" and pushes only its own business folder:
   - Approvals: every line in `_review/approvals.md` without `# applied` whose business is READY FOR REVIEW or FINAL -> apply it (see "Applying an approval"), set `FINAL`, and append `# applied YYYY-MM-DD` to the line.
   - `QA FAILED` -> if `QA attempts` is already 2, set `NEEDS MORGAN` and stop on it. Otherwise read `qa.md`, fix every listed problem (in `index.html`, and in the pack if a fact was wrong there), add 1 to `QA attempts`, set `BUILT`.
   - `RESEARCHED` -> build (see below), set `BUILT`.
3. Rebuild `_review/index.html` (see below).
4. Commit each business separately with a clear message, `git pull --rebase`, push. Retry once on a push conflict.
5. If nothing needed doing, change nothing and don't commit.

**Claiming:** claim each business right before you start building it: set `DESIGNING`, commit, push, then build. Never claim a batch up front; if a run dies, only the business it was actually working on is left claimed.

**Stale claims:** a business stuck at `DESIGNING` counts as `RESEARCHED` again when the commit that set `DESIGNING` is more than 2 hours old (`git log -1 --format=%ct -S"Status: DESIGNING" -- <slug>/pack.md`) and `<slug>/index.html` doesn't exist or wasn't changed since. Pick it up like any other RESEARCHED business and mention it in the run summary.

## Building a mockup
Inputs: `_template/template.html`, `_template/TOKENS.md`, `_template/DESIGN-RULES.md`, and the business's `pack.md`.

Skills:
- Use the `frontend-design` skill (in `.claude/skills/`) for steps 11 and 12: hero treatment, fonts, palettes, and accent details. Apply it inside `DESIGN-RULES.md`: it shapes the free items, never the locked ones.
- Don't use the `local-service-website` skill here. The template already has its structure, and its fill-in rules (sample testimonials, "Licensed & Insured", years in business, stock FAQ answers, industry default colors) would break the facts rule.

1. **Facts.** Google first. (A pack line like "Not listed on Google" under Website means the website isn't listed on Google, not the business. Check the Identity and Reputation sections for the Google listing itself.) Facebook and Yelp only fill fields Google is missing. **Conflicts:** when Research notes list a conflict between sources, use the Google value; leave a fact off only if it has no Google value. **Likely errors:** anything Research notes call a likely error (e.g. "Open 24 hours" on one day) stays off the page. If Research notes say FB MATCH UNSURE or YELP MATCH UNSURE, use nothing from that source. Never invent stats, years, licenses, reviews or FAQ answers.
2. **Name.** Use the business name in proper title case if the listing is all lowercase. If Google and Yelp/Facebook names differ, add it to "Questions to ask in person".
3. **Services.** Use the pack's Services list in its stated source order: Google profile, then Yelp Services Offered, then Google review tags, then the business's Google categories (e.g. "Pet boarding service" becomes a Boarding card). Max 4. Fill up to 4 cards from these sources combined, in that order.
4. **Trust stats.** Stat 1 is the Google rating. If the business truly has no Google listing (Identity GBP link MISSING), Stat 1 is the Yelp rating if it's 4.5 or higher, otherwise blank, and Facebook/Yelp become the primary sources for the facts rule. Stats 2-3 can be Yelp "Established in" ("Since 2019") or a Yelp rating, only if it is 4.5 or higher. Leave blank otherwise.
5. **Service areas.** Up to 4 cities. Use Yelp's service area (convert ZIP codes to their city names) if listed; otherwise the business's own city plus the nearest neighboring cities. That's fine to show; add "Confirm service areas" to Questions to ask in person.
6. **About and FAQ.** About uses Part 1 facts, including Yelp specialties, history and owner. FAQ only where the answer is known (hours, services, Yelp amenities).
7. **Testimonials.** 1-2 from Google or Yelp 5-star reviews, prefer Google, quoted exactly. Record the platform in the pack.
8. **Photos.** Choose from `photos/` (Google), `fb-photos/`, `fb-cover`, `yelp-photos/`, and `manual/` (Morgan's picks win). Yelp photos max out at 1000px: service cards and gallery only, not the hero, unless nothing else is 1200px+ wide (flag in pitch notes). Never edit or delete the source photos.
9. **Web images.** Save resized copies into `<slug>/web/` and point the image tokens there: hero max 1920px wide, everything else max 1200px. Use JPEG quality ~80 by default; use WebP (or PNG) only when the image needs transparency, such as a cut-out. Keep each image under ~400KB. Owners open these on phones, so keep the page light.
10. **Logo.** If `manual/` has a file named `logo` (SVG or PNG), use it and pull brand colors from it. Otherwise use a clean wordmark in the header font. Never put `fb-logo-source` on the page; it's a low-res reference only.
11. **Design.** Follow `DESIGN-RULES.md`: locked sections stay locked, brand/type/radius/hero treatment are your call for this business. Section heading wording (like the gallery's "Our Work") is free: write what fits the business. Never use Inter. Every token in `TOKENS.md` gets filled or blanked; no `{{` may remain.
12. **Style options.** Choose 3 header fonts (H1-H3), 3 body fonts (B1-B3), and 3 color palettes (C1-C3) that fit this business. Each palette fills every `--color-*` value and `--hero-overlay` and passes the contrast pairs in `DESIGN-RULES.md`. If the hero text doesn't sit on the photo, `--hero-overlay` can be `transparent`; check hero text contrast against whatever it actually sits on. Make them genuinely different directions, not three shades of one idea. If `manual/` has a logo at build time, C1-C3 are all derived from it. Never Inter. Build the page with H1 + B1 + C1 as the default (your top pick).
    **Variety across businesses:** before choosing, read the Brand and Style options sections of every other business's `pack.md`. Your default header font (H1) and default body font (B1) must not be the default of any other business. Across all six font options, prefer fonts no other business uses at all. Owners talk to each other; mockups shouldn't look like one template.
    **Fonts must exist:** every font must be a real Google Font. This environment can't reach fonts.google.com, so verify each one with `npm view @fontsource/<font-name-in-kebab-case> name` (npm works here). If it isn't on npm under `@fontsource/`, pick another font.
    In `index.html`, add a `<script type="application/json" id="style-options">` holding all 9 options in this shape, and a small script that, only when the URL has `?h=`, `&b=`, `&c=` params, loads those Google Fonts and applies every variable in the chosen options. With no params, the page loads only the default fonts and behaves exactly as built.
    ```json
    {
      "h": [{"family": "Font Name", "weights": [500, 700], "vars": {"--font-heading": "\"Font Name\", serif", "--weight-heading": "700", "--tracking-heading": "-0.02em"}}, ...3],
      "b": [{"family": "Font Name", "weights": [400, 600], "vars": {"--font-body": "\"Font Name\", sans-serif"}}, ...3],
      "c": [{"name": "Short name", "vars": {"--color-primary": "#...", "--hero-overlay": "...", ...every --color-*}}, ...3]
    }
    ```
    Any CSS variable a font or palette needs goes in its `vars`; the switcher just applies them, so no option ever needs a custom script.
13. **Fill Part 2 of `pack.md`** (including the Style options section), write `<slug>/index.html`, and write `<slug>/brand-card.html`: every header font and body font set in the business name, every palette as swatches with hex, a sample button and card at the chosen radius, and one line on why for each option.
14. **Pitch notes.** Fill "What their web presence is missing", a one-line hook, and questions to ask in person. Use Yelp search appearances ("you showed up in 2,910 Yelp searches with no website to send people to"), the owner's name if known, and any listing errors from Research notes. These never go on the page.

## Judgment calls
These rules can't cover every business. When something doesn't fit, make the call a careful designer would make, keep it inside the facts rule and the locked items, and list it in one line under "Judgment calls" in the run summary. Don't stop, don't skip the business, and don't ask. Only set `NEEDS MORGAN` for something you truly can't resolve, like a pack whose facts contradict each other on the basics (name, phone, address).

Pitch concerns (a corporate-looking business, a fresh bad review, a tracking phone number) go in the pack's pitch notes, not the run summary.

## Applying an approval
`_review/approvals.md` lines look like `<slug>: h=<n> b=<n> c=<n>`, where each number is 1, 2 or 3. Read the numbers from each line; they differ per business. For that business:
1. Make option H<h> the header font and option B<b> the body font in the BRAND BLOCK, and update the `@import`.
2. Colors: if `manual/` has a file named `logo` (SVG or PNG), swap the wordmark for the logo and derive the colors from it. Otherwise use palette C<c>. Check the contrast pairs in `DESIGN-RULES.md` either way.
3. Keep the `style-options` script so the review page still works, but make the approved choice the default.
4. Update Part 2 Brand in the pack (record the approved choice) and brand-card.html. Change nothing else on the page.
5. Set `FINAL`, append `# applied YYYY-MM-DD` to the approval line.
Morgan may also ask for this directly in chat; same steps.

## Review page
Rebuild `_review/index.html` on every run that changed anything. Three groups, newest first:
1. **Ready for review** (READY FOR REVIEW)
2. **Needs Morgan** (NEEDS MORGAN), with the last qa.md problems listed
3. **Final** (FINAL)

One row per business: name, city, live mockup link (`https://morganerdman.github.io/prospects/<slug>/`), the pack's pitch notes, and a link to its folder on GitHub.

For each READY FOR REVIEW business, add a style picker: three rows of buttons (H1-H3 showing each font's name set in that font, B1-B3 the same, C1-C3 as swatch strips) next to an iframe of the live mockup. Clicking a button reloads the iframe with `?h=&b=&c=` so Morgan sees the real page in that combo. Under it, show the approval line for the current selection (`<slug>: h=2 b=1 c=3`) with a Copy button, plus a "Copy all selections" button at the top of the page that copies one line per business. Link to `_review/approvals.md` on GitHub (https://github.com/morganerdman/prospects/edit/main/_review/approvals.md) so Morgan can paste and commit.

No build step, plain HTML. Never use Inter. Mobile friendly.

## Never
- Touch `_template/` unless Morgan asks.
- Touch `_queue/`. That's Grok's research list.
- Delete anything in `manual/`, `photos/`, `fb-photos/`, `yelp-photos/`.
- Remove the `noindex` tag.
