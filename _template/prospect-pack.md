# Prospect: {{BUSINESS_NAME}}

Status: {{RESEARCHED / BLOCKED / SKIP / DESIGNING / BUILT / QA IN PROGRESS / QA FAILED / READY FOR REVIEW / NEEDS MORGAN / FINAL / SENT}}
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/{{slug}}/

Home page mockup for a pitch. Public sources only, pulled {{YYYY-MM-DD}}.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: {{display name}}
- Google category: {{category}}
- Phone: {{(XXX) XXX-XXXX}}
- City, State: {{city, ST}}
- Address: {{street address / "service area business"}}
- GBP link: {{url}}

## Hours (Google)
{{Mon-Fri X-X, Sat X-X, Sun closed}} or MISSING

## Reputation (Google)
- Rating: {{rating}} from {{count}} Google reviews

## Reviews (Google, up to 10, 5-star with text only)
1. "{{excerpt}}" - {{First L.}} {{(MILD COMPLAINT) if applicable}}
2. ...

## Services
- Source: {{Google profile / Yelp Services Offered / Google review tags / Google categories}}
- Google categories: {{list from the Google profile}}
- List: {{Service 1}}, {{Service 2}}, {{Service 3}}, {{Service 4}}
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags, then Google categories.

## Website
{{none / URL}} {{"HAS SITE - SKIP" if current and decent}}

## Facebook page (from page scraper)
- Page link: {{url / none found}}
- Page name: {{name as shown on Facebook}}
- Category: {{category / MISSING}}
- Description: {{about text / MISSING}}
- Phone: {{phone / MISSING}}
- Address: {{address / MISSING}}
- Rating text: {{e.g. "90% recommend (50 reviews)" / MISSING}}
- Logo source: fb-logo-source.{{ext}} ({{width}}px) / none
- Cover photo: fb-cover.{{ext}} ({{width}}px) / none

## Yelp business (from Yelp scrapers)
- Page link: {{url / none found}}
- Rating: {{rating}} from {{count}} Yelp reviews / MISSING
- Categories: {{list / MISSING}}
- Phone: {{phone / MISSING}}
- Hours: {{hours / MISSING}}
- Services Offered: {{list / MISSING}}
- Specialties: {{text / MISSING}}
- History: {{text / MISSING}}
- Established in: {{year / MISSING}}
- Owner: {{name + bio / MISSING}} (a name from an owner's review reply counts; say so)
- Service area: {{ZIP codes or cities Yelp lists / MISSING}}
- Search appearances: {{number / MISSING}} (pitch notes only, never on the page)
- Related search tags: {{list / MISSING}} (pitch notes only)
- Amenities / attributes: {{list / MISSING}}
- Menu / pricing: {{text / MISSING}}

## Reviews (Yelp, up to 10, 5-star with text only)
1. "{{excerpt}}" - {{First L.}} {{(MILD COMPLAINT) if applicable}}
2. ...

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- {{filename}} - {{width}}px wide

Facebook (fb-photos/, up to 20):
- {{filename}} - {{width}}px wide

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- {{filename}} - {{width}}px wide

## Research notes
{{What's missing. Source conflicts. Anything that looks like an error. Whether Facebook/Yelp page names match the business and why. FB MATCH UNSURE / YELP MATCH UNSURE / FB SCRAPE FAILED / YELP SCRAPE FAILED if applicable.}}

---

# PART 2: DESIGN (filled by designer, leave blank during research)

## Brand
- Status of brand: {{default (H1 B1 C1) / approved: h=_ b=_ c=_ on YYYY-MM-DD}}
- Header font in use: {{Google Font + weight}}
- Body font in use: {{Google Font + weights}}
- Colors in use: {{primary #HEX}}, {{secondary #HEX}}. Source: {{palette C_ / logo in manual/}}
- Corner radius: {{px}}
- Logo: {{manual/logo file / none, use wordmark}}

## Style options (Morgan picks one of each on the review page)
- H1: {{font}} | {{why}}   H2: {{font}} | {{why}}   H3: {{font}} | {{why}}
- B1: {{font}} | {{why}}   B2: {{font}} | {{why}}   B3: {{font}} | {{why}}
- C1: {{primary, secondary, accent, ink, surface hexes}} | {{why}}
- C2: {{hexes}} | {{why}}
- C3: {{hexes}} | {{why}}

## Hero
- Headline: {{headline with trade + city}}
- Subhead: {{one line}}
- Hero image: {{path}}. Not from yelp-photos/ unless nothing else is 1200px+ wide (flag it in pitch notes).

## Page content
- Service areas: {{City}}, {{City}}, {{City}}, {{City}}
- Testimonials on page (1 to 2): {{quote}} - {{name}} (Google / Yelp). Prefer Google.

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: {{legal name, or repeat the display name}}
- License line: {{license type + number / MISSING}}
- Email: {{email / MISSING}}
- Thumbtack: {{url / none found}}
- Trust stat 2: {{value}} | {{label}}  (e.g. Yelp "Established in" as "Since 2019", or a Yelp rating of 4.5+)
- Trust stat 3: {{value}} | {{label}}

Written by designer:
- Page title: {{trade in city | business name}}
- Page description: {{one sentence, under 155 characters}}
- Services heading: {{first part}} | {{second part}}
- Service blurbs: 1. {{one line}} 2. {{one line}} 3. {{one line}} 4. {{one line}}
- About heading: {{short heading}}
- About body: {{2 to 3 sentences, facts from Part 1 only (Yelp specialties, history and owner are fair game)}}
- Footer tagline: {{one line}}
- FAQ 1 to 4 (only if the answer is known, e.g. from hours, services or Yelp amenities): {{question}} | {{answer}}

Photo picks (path + short description; a photo can be reused):
- Services: 1. {{path}} | {{alt}} 2. {{path}} | {{alt}} 3. {{path}} | {{alt}} 4. {{path}} | {{alt}}
- About: {{path}} | {{alt}}
- Gallery, up to 6: {{path}}, {{path}}, {{path}}, {{path}}, {{path}}, {{path}} | {{one alt for all}}
- Hero image description: {{alt}}

## Pitch notes (not on the page)
- What their web presence is missing: {{no site / outdated site / no booking}}
- Hook to open with: {{one line}}
- Questions to ask in person: {{e.g. exact business name, a listing error you spotted}}
