# Prospect: The Grooming House

Status: RESEARCHED
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/the-grooming-house/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: The Grooming House
- Google category: Pet groomer
- Phone: (940) 215-1880
- City, State: Celina, TX
- Address: 1601 Barnwood Rd, Celina, TX 75009
- GBP link: https://www.google.com/maps/search/?api=1&query=The%20Grooming%20House&query_place_id=ChIJJ784q_FBTIYReOqZB7TB3gM

## Hours (Google)
Mon-Fri 7 AM-7 PM, Sat 8 AM-4 PM, Sun 8 AM-12 PM

## Reputation (Google)
- Rating: MISSING from 0 Google reviews

## Reviews (Google, up to 10, 5-star with text only)
none (0 Google reviews found on GBP)

## Services
- Source: MISSING (no Google profile Services list, no Yelp page, and no Google review tags)
- List: MISSING (Google owner description states "full service grooms and baths" for all dog breeds/sizes and cats; Wix site lists Full-Service Groom, Mini Groom, Full Service Bath, Ear Cleaning, Nail Trimming, and Anal Gland Expression)

## Website
https://thegroomhouse.wixsite.com/home-dog-grooming (GBP lists http://thegroomhouse.wixsite.com/home-dog-grooming)
Weaknesses: Free `.wixsite.com` subdomain with Wix footer branding; unconfigured Wix template social icons pointing to `facebook.com/wix`, `instagram.com/wix`, and `tiktok.com/@wix`; conflicting starting prices across its own pages (homepage says $75/$55/$40, `/pricing-memberships` says $80/$65/$45, `/book-online` starts at $75 for 5 lbs & under); contradictory template copy on `/about` and meta description claiming mobile "right at your doorstep" grooming despite advertising a fixed residential home-salon address (`1601 Barnwood Rd`); generic template-style testimonials on homepage while GBP has 0 reviews; lowercase run-together page titles (`Home | thegroominghouse`); unformatted header phone `(9402151880)`; no business hours or email listed on site; heavy ~875 KB HTML payload; "Request to Book" only (no instant online booking).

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
none (no Yelp listing found)

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- google-01.jpg - 956px wide
- google-02.jpg - 810px wide
- google-03.jpg - 839px wide
- google-04.jpg - 1080px wide
- google-05.jpg - 1080px wide
- google-06.jpg - 1080px wide
- google-07.jpg - 1080px wide
- google-08.jpg - 1080px wide

Facebook (fb-photos/, up to 20):
- none (no Facebook page found)

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- none (no Yelp page found)

## Research notes
- **Google Business Profile owner description:** "The Grooming House provides a 1 on 1 personalized spa experience for each dog, tailored to their needs. We service all breeds and sizes along with cats as well. Providing full service grooms and baths."
- **0 Google reviews:** Both `compass/crawler-google-places` and `compass/google-maps-reviews-scraper` returned 0 reviews and null rating for place ID `ChIJJ784q_FBTIYReOqZB7TB3gM`.
- **Google photos:** GBP had 29 total images (25 URLs returned by Apify), many of which were exact duplicates or Pic-Collage "Before/After" text collages. Selected the 8 cleanest single/duo groomed dog work portraits without text overlays; note that `google-04.jpg` through `google-08.jpg` have white square letterbox margins from the original Pic-Collage uploads on GBP.
- **Website audit (`https://thegroomhouse.wixsite.com/home-dog-grooming`):**
  - Free `.wixsite.com` subdomain (no custom domain), Wix branding in footer ("Powered and secured by Wix"), and GBP points to unsecured `http://`.
  - Social icons in the Wix template were never updated and still link to `https://www.facebook.com/wix`, `https://www.instagram.com/wix`, and `https://www.tiktok.com/@wix`.
  - Internal pricing conflict: homepage lists Full-Service Groom from $75 / Mini Groom from $55 / Full Service Bath from $40, while `/pricing-memberships` lists $80 / $65 / $45 (plus 1-, 3-, and 6-month membership packages at $165 / $250 / $510 for dogs under 20 lbs), and `/book-online` lists weight-tiered Full Service Dog Grooming starting at $75 (5 lbs & under) and $80 (6-12 lbs).
  - Copy conflict: header/GBP describe a residential home grooming salon at `1601 Barnwood Rd, Celina, TX 75009` (confirmed residential property), whereas the meta description and `/about` page say "in the comfort of your home... right at your doorstep" (leftover Wix/AI template copy for a mobile groomer).
  - Homepage claims "12 years of grooming experience" and shows 3 generic testimonials ("Clarissa Gatrice", "Sarah Johnston", "Carlos Rodriguez") that do not appear on Google; unverified claims/testimonials should be treated cautiously.
  - Missing hours and email on the website; header shows unformatted phone `(9402151880)`; page title is lowercase `Home | thegroominghouse`.
- **Facebook:** No matching Facebook page found via web searches on name, city, phone (`940-215-1880`), address (`1601 Barnwood Rd`), or Wix site links (the site's Facebook icon points to `facebook.com/wix`).
- **Yelp:** No matching Yelp business found via web search or `pro100chok/yelp-scraper` search for `"The Grooming House"` in `"Celina, TX"` (20 results inspected). Do **not** confuse with the unrelated "The Grooming House" / "Grooming House" in Mesquite, TX (`2207 Gus Thomasson Rd, Mesquite, TX 75150`, phone `(972) 279-1193`).
- **Missing fields:** Google rating/reviews (0 on GBP), Google Services list, owner name, email address, Facebook page, and Yelp listing.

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
