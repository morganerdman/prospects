# Prospect: The Bully Stop DTX

Status: RESEARCHED
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/the-bully-stop-dtx/

Home page mockup for a pitch. Public sources only, pulled 2026-12-17.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: The Bully Stop DTX
- Google category: Pet store
- Phone: (469) 845-5775
- City, State: Dallas, TX
- Address: 11441 I-35 Service Rd, Dallas, TX 75229
- GBP link: https://www.google.com/maps/search/?api=1&query=The%20Bully%20Stop%20DTX&query_place_id=ChIJT1TloBMnTIYRLPF48AixL04

## Hours (Google)
Mon 10 AM-6 PM, Tue-Wed 9 AM-6:30 PM, Thu-Sat 9 AM-6 PM, Sun 11 AM-5:30 PM

## Reputation (Google)
- Rating: 4.4 from 7 Google reviews

## Reviews (Google, up to 10, 5-star with text only)
1. "From the moment I walked in, the staff was friendly and helpful!" - Estephany H.
2. "The Bully Stop is my One Stop Shop for all my Pets Raw Food Needs, 5 + Customer Service." - Anthony M.
3. "My favorite place to self wash my dogs they also have good quality food and treats they raw food is the best one my pups love it" - Oscar M.
4. "own my experience its a nice and friendly shop they have any food for you dogs n beef 100% come to know this shop for a new experiencie" - Edgar D.

## Services
- Source: Google review tags
- List: Raw pet food, Dog food (Google review tags; Google reviews also highlight self-wash dog wash, pet treats, and beef/raw food)
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
none

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/TheBullyStopLLC (canonical ID URL: https://www.facebook.com/100341238561438)
- Page name: The Bully Stop, LLC
- Category: Pet Service
- Description: We are small dog-feed store in Northside of Fort Worth, TX specializing in all bull breeds
- Phone: (817) 386-9731
- Address: 11441 n Stemmons Fwy , Dallas, TX, United States, 75229
- Rating text: Not yet rated (4 reviews)
- Logo source: fb-logo-source.jpg (200px)
- Cover photo: fb-cover.jpg (960px)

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
none found

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- storefront-dallas.jpg - 810px wide
- shop-interior-supplies.jpg - 1440px wide
- raw-food-freezer.jpg - 810px wide
- dog-food-shelves-1.jpg - 810px wide
- supplements-treats-display.jpg - 810px wide
- inukshuk-dog-food-shelves.jpg - 810px wide
- dog-food-shelves-2.jpg - 810px wide

Facebook (fb-photos/, up to 20):
- raw-bar-aisle.jpg - 1536px wide
- chains-collars-case.jpg - 2000px wide
- four-bullies-outside-shop.jpg - 2000px wide
- self-wash-station-room.jpg - 2000px wide
- bully-on-xl44-food-bags.jpg - 1616px wide
- xl44-food-shelves.jpg - 1536px wide
- grooming-shampoos-shelf.jpg - 2000px wide
- origins-supplements-lineup.jpg - 1616px wide
- raw-food-chubs-pack.jpg - 2000px wide
- dallas-storefront-suite-119.jpg - 1827px wide

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- none (no Yelp page found)

## Research notes
- Website: None listed on Google Business Profile or Facebook, and no official website found via web search.
- Yelp: No Yelp business listing found for The Bully Stop DTX (verified via web search and Apify `pro100chok/yelp-scraper` searches for "The Bully Stop" in Dallas, TX and "Bully Stop" in 75229). All Yelp fields marked MISSING.
- Facebook match & multi-location conflicts: `The Bully Stop, LLC` (`https://www.facebook.com/TheBullyStopLLC`, Page ID `100341238561438`) is confirmed as the same business's shared brand page — its Facebook address is `11441 n Stemmons Fwy, Dallas, TX 75229` (N Stemmons Fwy is I-35E Service Rd, matching Google's `11441 I-35 Service Rd, Dallas, TX 75229`), and recent posts explicitly promote "The Bully Stop DTX" at `11441 N Stemmons Fwy, Dallas, TX 75229 Suite 119`. However, the page was originally created for their Fort Worth location(s) (2201 Jacksboro Hwy, Fort Worth, TX 76114 and 1715 W Berry St, Fort Worth, TX 76110), causing several conflicts:
  - Description conflict: Facebook About text still says "Northside of Fort Worth, TX" even though the listed street address was updated to Dallas.
  - Phone conflict: Google (primary) lists `(469) 845-5775`; Facebook header lists `(817) 386-9731` (Fort Worth number); an April 2025 Facebook post for The Bully Stop DTX listed `(214) 377-7205`. Use Google's `(469) 845-5775` as primary and confirm in person.
  - Address / map pin conflict: Google lists `11441 I-35 Service Rd, Dallas, TX 75229`; Facebook posts add `Suite 119` (`11441 N Stemmons Fwy, Dallas, TX 75229 Suite 119`). Facebook's stored lat/lng pin (`32.78298, -97.37873`) still points to Fort Worth (likely listing error on Facebook).
  - Hours conflict: Google (primary) lists Mon 10 AM-6 PM, Tue-Wed 9 AM-6:30 PM, Thu-Sat 9 AM-6 PM, Sun 11 AM-5:30 PM. Older 2025 Facebook posts for DTX listed Mon-Fri 11 AM-8 PM, Sat 11 AM-6 PM, Sun 12 PM-6 PM.
  - Cover photo note: `fb-cover.jpg` shows the Fort Worth Jacksboro Hwy storefront, not the Dallas Suite 119 storefront — keep off the Dallas mockup page.
  - Facebook photo filtering: Of 20 photos scraped via `memo23/facebook-photos-scraper`, 10 clean shop/product/dog/self-wash/Dallas-storefront photos were saved to `fb-photos/` and 10 were skipped (Fort Worth pricing flyer, Christmas meme graphic, window poster, and Fort Worth storefront exteriors).
- Google profile extras: Owner description reads "Small pet store, we are here to help you with all your pet needs." Attributes: Onsite services, wheelchair accessible entrance and parking lot, quick visit, accepts credit and debit cards.
- Google reviews: 7 total (6 five-star, 1 one-star). Two 5-star reviews had no text and the 1-star review was excluded per rules, leaving 4 verbatim 5-star reviews with text.
- Services: Google Business Profile has no structured Services list and there is no Yelp listing, so Services falls back to Google review tags (`raw pet food`, `dog food`, `helpful staff`), supplemented by review mentions of self-wash dog wash and pet treats.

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
