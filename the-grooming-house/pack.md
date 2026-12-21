# Prospect: The Grooming House

Status: READY FOR REVIEW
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
- Status of brand: default (H1 B1 C1)
- Header font in use: Averia Serif Libre 700
- Body font in use: Rosario 400, 500, 600 (lining figures switched on so phone numbers and hours are easy to read)
- Colors in use: primary #2D3565, accent #F2A154 (text on it #2A1A0C), hero panel #CBD8F6, heading #232A54, text #363B55, tint #EEF2FC. Source: palette C1
- Corner radius: 6px
- Logo: none, use wordmark (manual/ is empty; no Facebook logo found)

## Style options (Morgan picks one of each on the review page)
- H1: Averia Serif Libre 700 | A serif with every edge gently softened, like a coat after a blow-dry; homey and calm.   H2: Sansita 800/700 | Bouncy, brush-lettered shapes; the playful option, close in mood to the printed bandanas.   H3: Philosopher 700 | Flared, unhurried day-spa letters; leans on the spa experience in their Google description.
- B1: Rosario 400/500/600 | Quiet humanist sans with slightly tapered strokes that carries on the softness of the heading.   B2: Nunito Sans 400/500/600 | Round, open and casual; a natural partner for Sansita.   B3: Overpass 400/500/600 | Based on road-sign lettering: the crispest and clearest at small sizes.
- C1 Blue wall, apricot coat: primary #2D3565, accent #F2A154 (text on it #2A1A0C), heading #232A54, text #363B55, muted #5A607C, page #FFFFFF, tint #EEF2FC, line #CFD7EE, hero panel #CBD8F6, overlay rgb(203 216 246 / 0.85) | The cool, pale light on their grooming-room wall with a button the color of the apricot coat in front of it.
- C2 Rain-cloud bandana: primary #24485A, accent #74304C (text on it #FFFFFF), heading #1B3744, text #30434C, muted #546871, page #FFFFFF, tint #FBF0F2, line #E8D3D8, hero panel #F6D3D8, overlay rgb(246 211 216 / 0.85) | The rain-cloud bandana in their photos: slate blue cloth, dark plum clouds, tiny pink hearts.
- C3 Cabin in the pines: primary #47291D, accent #F4C542 (text on it #2B1A10), heading #3A2117, text #46382F, muted #6A5B51, page #FFFFFF, tint #EDF4EE, line #CFDDD2, hero panel #C5DCCB, overlay rgb(197 220 203 / 0.85) | The log cabins on the bandana in the main photo: brown logs, pale pine green, lit yellow windows.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md (lowest pair: C1 5.51, C2 5.24, C3 5.82; hero text on its panel: C1 9.6, C2 9.1, C3 10.3). Each palette also sets --color-hero (the pale hero panel), and each header option sets --h-scale (evens out the font sizes).

## Hero
- Headline: One-on-one dog grooming in Celina, TX
- Subhead: Full-service grooms and baths for dogs of all breeds and sizes. Cats are welcome too.
- Hero image: web/hero-apricot-dog-cabin-bandana.jpg (from photos/google-01.jpg, cropped to 884px wide). No photo is 1200px+ wide, so it is framed instead of full width. Composition: dark copy on a pale panel with the photo cut to the shape of a little house with a roof (from the business name), standing on the bottom edge of the hero. Below the copy on phones, beside it from 810px up. The dog's bandana happens to have little log cabins on it.

## Page content
- Service areas: Celina, Prosper, Gunter, Aubrey (no service area listed anywhere; cities around the 75009 address)
- Testimonials on page (1 to 2): MISSING (0 Google reviews, no Yelp; the 3 on their Wix site can't be verified). Reviews section hides.

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: MISSING (business name is used in the footer)
- License line: MISSING
- Email: MISSING
- Thumbtack: none found
- Trust stat 1: MISSING (no Google rating yet)
- Trust stat 2: MISSING
- Trust stat 3: MISSING

Written by designer:
- Page title: Dog Grooming in Celina, TX | The Grooming House
- Page description: One-on-one dog grooming in Celina, TX. Full-service grooms and baths for all breeds and sizes, and cats too. Call (940) 215-1880.
- Services heading: MISSING (no Services list on Google, no Yelp, no review tags, so the section hides)
- Service blurbs: MISSING
- About heading: A spa visit that’s all about your dog
- About body: The Grooming House gives each dog a one-on-one spa experience, tailored to what that dog needs. You can book a full-service groom or a bath, for any breed and any size, and cats can come in as well. You’ll find us at 1601 Barnwood Rd in Celina, open every day of the week. (Sources: Google owner description, address and hours.)
- Footer tagline: One-on-one grooms and baths in Celina, TX.
- FAQ 1: When are you open? | Monday through Friday 7 AM to 7 PM, Saturday 8 AM to 4 PM, and Sunday 8 AM to 12 PM. (Google hours)
- FAQ 2: What can I book? | Full-service grooms and baths. Each dog’s visit is one-on-one and tailored to what that dog needs. (Google owner description)
- FAQ 3: Do you groom big dogs? | Yes. All breeds and sizes are welcome. (Google owner description)
- FAQ 4: Do you take cats? | Yes, we see cats as well as dogs. (Google owner description)

Photo picks (path + short description; a photo can be reused):
- Services: none (section hidden)
- About: web/about-golden-retriever.jpg (photos/google-06.jpg) | A golden retriever lying on the grooming table with its head tilted
- Gallery, up to 6 (each photo has its own alt text):
  1. web/g-1-cream-dog-cloud-bandana.jpg (google-07) | A cream-colored dog smiling with its tongue out, wearing a blue bandana with rain clouds
  2. web/g-2-white-dog-star-bandana.jpg (google-03) | A fluffy white dog with round, brushed-out ears and a star-print bandana
  3. web/g-3-apricot-dog-trim.jpg (google-05) | A small apricot dog with a short body trim and long, brushed ears
  4. web/g-4-topknot.jpg (google-04) | A brown and white dog with its hair tied up in a topknot
  5. web/g-5-two-dogs-bandanas.jpg (google-02) | Two groomed dogs in bandanas side by side on the grooming table
  6. web/g-6-white-long-ears.jpg (google-08) | A white dog with a rounded head trim and long, fluffy ears
- Hero image description: A freshly groomed, curly apricot dog sitting on the grooming table in a bandana printed with little log cabins
- The white margins and the "PIC-COLLAGE" watermark on google-04 to google-08 are cropped out of the web copies. Source photos are untouched.

## Pitch notes (not on the page)
- What their web presence is missing: The site is on a free Wix address (thegroomhouse.wixsite.com) with Wix's own banner in the footer. Its Facebook, Instagram and TikTok icons go to Wix's accounts, not theirs. Prices don't match from page to page (a full groom is $75 on the home page and $80 on the pricing page), some of the text says they come to your door while the header gives a fixed address, and there are no hours or email. Google has no reviews and no Services list yet, and no Facebook page or Yelp listing turned up.
- Hook to open with: "You groom one dog at a time, and your photos are great, but tap the Facebook icon on your site and it opens Wix's page, not yours. Here's a page that's just about you, with your hours and your number one tap away."
- Photo flag: no photo is 1200px or wider (the biggest are 1080px, and most of those are white border), so the hero photo is framed small. New full-size phone photos, not run through a collage app, would let us go bigger.
- Questions to ask in person:
  - Do people bring their dog to 1601 Barnwood Rd, do you go to them, or both? Google gives the address, but the website's About page says "right at your doorstep." The page shows the address and says nothing about mobile or a home salon.
  - Are you happy with the street address and a map being on the site? It looks like a house.
  - Which prices are right: $75 / $55 / $40 (home page) or $80 / $65 / $45 (pricing page)? The page shows none.
  - Your site lists Mini Groom, Ear Cleaning, Nail Trimming and Anal Gland Expression. Do you still offer all of them? Adding them to Google would help, and they'd fill the Services section here.
  - Your site says 12 years of grooming experience. Is that right? If so, it belongs near the top of the page.
  - Are the three reviews on your site (Clarissa, Sarah, Carlos) from real clients? Would they post them on Google? You have no reviews there yet.
  - Are the Google hours current (Mon-Fri 7-7, Sat 8-4, Sun 8-12)?
  - Which towns do your clients come from? The page guesses Celina, Prosper, Gunter and Aubrey.
  - What's your name, and would you like it on the page? Do you have a logo, an email for the site, or any social pages?
  - There's another Grooming House in Mesquite. Do people ever mix you up?
