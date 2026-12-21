# Prospect: Groomed by Kyra

Status: SKIP (unclaimed stub GBP inside Woof Gang Bakery & Grooming Prosper franchise; 0 reviews, 0 photos, 0 hours)
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/groomed-by-kyra/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Groomed by Kyra
- Google category: Pet groomer
- Phone: (945) 800-2400
- City, State: Prosper, TX
- Address: 900 S Preston Rd #10, Prosper, TX 75078
- GBP link: https://www.google.com/maps/search/?api=1&query=Groomed%20by%20Kyra&query_place_id=ChIJf6Zdbww_TIYRO9jtvD-L2SU

## Hours (Google)
MISSING

## Reputation (Google)
- Rating: MISSING (0 Google reviews)

## Reviews (Google, up to 10, 5-star with text only)
None (0 Google reviews).

## Services
- Source: MISSING
- List: MISSING
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
none

## Facebook page (from page scraper)
- Page link: none found
- Page name: MISSING
- Category: MISSING
- Description: MISSING
- Phone: MISSING
- Address: MISSING
- Rating text: MISSING
- Logo source: none
- Cover photo: none

## Yelp business (from Yelp scrapers)
- Page link: none found
- Rating: MISSING
- Categories: MISSING
- Phone: MISSING
- Hours: MISSING
- Services Offered: MISSING
- Specialties: MISSING
- History: MISSING
- Established in: MISSING
- Owner: MISSING
- Service area: MISSING
- Search appearances: MISSING
- Related search tags: MISSING
- Amenities / attributes: MISSING
- Menu / pricing: MISSING

## Reviews (Yelp, up to 10, 5-star with text only)
None (no Yelp listing found).

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- none (0 photos on Google Business Profile)

Facebook (fb-photos/, up to 20):
- none (no matching Facebook page found)

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- none (no matching Yelp listing found)

## Research notes
- **MAJOR FLAG — Likely stub/employee listing at a franchise location (recommend verifying or skipping before mockup/walk-in):** Both the exact street address (`900 S Preston Rd #10, Prosper, TX 75078`) and the exact phone number (`(945) 800-2400`) listed on Groomed by Kyra's Google Business Profile belong to **Woof Gang Bakery & Grooming Prosper** (`https://woofgangbakery.com/pages/locations/prosper`, a national franchise location with 370 Google reviews and a 4.8 rating). Groomed by Kyra's GBP (`ChIJf6Zdbww_TIYRO9jtvD-L2SU`, kgmid `/g/11p2_5pjsx`) is unclaimed (`claimThisBusiness: true`) and has 0 reviews, no rating, 0 photos, no hours, no services, and no website. It appears to be a personal/stub listing for an individual groomer at Woof Gang Bakery & Grooming Prosper (or an erroneous duplicate listing) rather than an independent storefront business.
- **Google:** Scraped twice via `compass/crawler-google-places` (once by GBP URL, once by `placeIds` with `scrapePlaceDetailPage: true`). Both runs returned identical sparse data: title, category ("Pet groomer"), phone `(945) 800-2400`, address `900 S Preston Rd #10, Prosper, TX 75078`, 0 reviews, 0 photos, empty hours, no website, no services or review tags.
- **Website:** None listed on Google; `groomedbykyra.com` does not resolve; no standalone website found via web search.
- **Facebook:** No matching Facebook page found for "Groomed by Kyra" in Prosper, TX. Unrelated pages with similar names (e.g., "Glammed by Kyra" in Orlando, FL; "Kyra's Grooming Studio" in Uniontown, OH; "Simply Grooming - Grooms By Keira" in Rustburg, VA) were ruled out. Facebook scrapers skipped.
- **Yelp:** No matching Yelp listing found. Searched Yelp directly via `pro100chok/yelp-scraper` (`searchTerms: ["Groomed by Kyra"]`, `locations: ["Prosper, TX"]`) and web search. The only "Kyra" pet groomer returned in Texas was "Express Pet Services by Kyra" in Sherman, TX (`(833) 746-3083`, ~40 miles north), which is a different business. Yelp detail/review scrapers skipped.
- **Missing:** Hours, rating/reviews, Services list/tags, website, Facebook page, Yelp page, and all photos (0 photos available from any source).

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
