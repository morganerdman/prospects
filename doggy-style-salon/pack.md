# Prospect: Doggy Style Salon

Status: RESEARCHED
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/doggy-style-salon/

Home page mockup for a pitch. Public sources only, pulled 2026-12-17.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Doggy Style Salon
- Google category: Pet groomer
- Phone: (214) 777-3157
- City, State: Carrollton, TX
- Address: 1629 Cemetery Hill Rd, Carrollton, TX 75007
- GBP link: https://www.google.com/maps/search/?api=1&query=Doggy%20Style%20Salon&query_place_id=ChIJaT0UjsQlTIYRlw3uyf7-gpA

## Hours (Google)
Mon-Sun 8 AM-3 PM (open 7 days; "Updated by this business 2 weeks ago")

## Reputation (Google)
- Rating: 5.0 from 1 Google review

## Reviews (Google, up to 10, 5-star with text only)
1. "Jill is AMAZING! My pup loved her she looked  soooo AWESOME  when I picked her up. She was super easy to get an appointment with. Communicated exceptionally well regarding my pups needs." - Greatful Paws

## Services
- Source: MISSING (no Google profile Services list, no Yelp Services Offered, and no Google review service tags were returned)
- List: MISSING
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
none (Google lists no website; no website found elsewhere)

## Facebook page (from page scraper)
- Page link: none found (the only "Doggy Style Salon" Facebook page found is a different, Singapore-based business; see Research notes)
- Page name: MISSING
- Category: MISSING
- Description: MISSING
- Phone: MISSING
- Address: MISSING
- Rating text: MISSING
- Logo source: none
- Cover photo: none

## Yelp business (from Yelp scrapers)
- Page link: https://www.yelp.com/biz/doggy-style-salon-little-elm (the carrollton alias redirects here)
- Rating: MISSING (Yelp shows 0 reviews, so no rating)
- Categories: Pet Groomers, Pets, Pet Services (parent categories: Pets, Pet Services)
- Phone: (214) 777-3157
- Hours: Mon-Fri 9:00 AM-3:00 PM, Sat-Sun 10:00 AM-3:00 PM
- Services Offered: MISSING
- Specialties: MISSING
- History: MISSING
- Established in: MISSING
- Owner: MISSING (no owner name or owner review replies in the scraped data)
- Service area: MISSING
- Search appearances: 1844 (pitch notes only, never on the page)
- Related search tags: MISSING (none returned)
- Amenities / attributes: MISSING
- Menu / pricing: MISSING

## Reviews (Yelp, up to 10, 5-star with text only)
none (Yelp lists 0 reviews)

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- 01-white-bichon-green-bandana.jpg - 934px wide
- 02-yorkie-plaid-bandana.jpg - 832px wide
- 03-tan-pomeranian-bandana.jpg - 1108px wide
- 04-black-shih-tzu-pink-bandana.jpg - 641px wide
- 05-corgi-bandana.jpg - 1256px wide
- 06-german-shepherd-bandana.jpg - 856px wide
- 07-goldendoodle-bow-tie.jpg - 621px wide
- 08-black-doodle.jpg - 526px wide

Facebook (fb-photos/, up to 20):
- none (no matching Facebook page; FB MATCH UNSURE)

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- none (Yelp listing returned no photos)

## Research notes
- Website: Google lists no website, and no website for this business turned up in web searches or directories (Carrollton Shoutouts, USA Dog Grooming). They have no site, so they are a pitch candidate (not SKIP).
- Google profile description (owner-written): "I am a Holistic Professional Dog Groomer. I am also, a groomer at a veterinarian clinic. I make sure your pets safely and health comes first. I have a full service salon at my home. All my grooming products have non- toxic chemicals in them. They're all plant-based. On my off days from the vet clinic. I groom from my home at a very affordable price." So this is a home-based, holistic/plant-based groomer; useful for the pitch and About copy.
- Google address 1629 Cemetery Hill Rd is a residential street, which fits the home-salon description.
- Groomer name: the single Google review names the groomer "Jill", and the owner replied to it ("It was a pleasure working on your sweet boy! ..."). The reply is not signed, so Jill is likely but not confirmed as the owner.
- Reviewer name: the one Google review is posted under the display name "Greatful Paws" (sic), not a person's name.
- Google hours: Mon-Sun 8 AM-3 PM, marked "Updated by this business 2 weeks ago". A third-party directory (usadoggrooming.com, "details from Google as of Sep 2026") shows older hours (Mon-Fri 8 AM-6 PM, Sat-Sun 8 AM-5 PM), which are out of date. Google is primary.
- Facebook: FB MATCH UNSURE. The only Facebook page named "Doggy Style Salon" found (https://www.facebook.com/p/Doggy-Style-Salon-100063664654324/) lists phone +65 8889 7416 (Singapore), mentions Carousell (a Singapore marketplace), and its photos show a different grooming setup (pink/red tables, tiled high-rise balcony). It is almost certainly a different business, so no Facebook data, logo, cover, or photos were used. The Instagram @doggy_style_salon found in search could not be tied to the Carrollton business either.
- Yelp match: likely the same business, but the address differs. The Yelp URL yelp.com/biz/doggy-style-salon-carrollton resolves to "Doggy Style Salon" at yelp.com/biz/doggy-style-salon-little-elm, with the same phone as Google, (214) 777-3157, and the same name. The Yelp address is 1150 E Eldorado, Ste 400, Little Elm, TX 75068, not 1629 Cemetery Hill Rd, Carrollton. This may be an old or new location; Google is primary, so keep the Little Elm address off the page and ask the owner.
- Yelp hours conflict: Yelp lists Mon-Fri 9 AM-3 PM and Sat-Sun 10 AM-3 PM, while Google lists 8 AM-3 PM every day.
- Yelp data: pro100chok/yelp-scraper returned the business with 0 reviews and no photos, no rating, and no related search tags ("peopleAlsoSearched" absent). nice_dev/yelp-reviews-scraper was run once with business details ON, photos uncapped, reviews ON, starRatings ["5"]; it succeeded but saved 0 items ("No reviews found"), so it returned no business details, owner info, or photos. Direct fetches of the Yelp page from the box returned HTTP 403. Not a scrape failure.
- Services: MISSING. Google has no Services section and no review tags, and Yelp returned no Services Offered.
- Missing: website, Facebook page, services list, Yelp rating/reviews/photos, Yelp Services Offered, Specialties, History, Established in, Owner, Service area, Related search tags, Amenities, Menu/pricing.
- Photos: Google returned 25 images. 8 work photos were saved. Skipped: a business card / flyer image (06), a Street View shot (24), and the rest were similar or lower-quality dog shots. Google photos are modest resolution (526-1256px wide).
- Google attributes: wheelchair accessible entrance and parking lot; accepts credit and debit cards.

---

# PART 2: DESIGN (filled by designer, leave blank during research)

## Brand
- Colors:
- Header font:
- Body font:
- Corner radius:
- Logo:

## Hero
- Headline:
- Subhead:
- Hero image:

## Page content
- Service areas:
- Testimonials on page (1 to 2):

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name:
- License line:
- Email:
- Thumbtack:
- Trust stat 2:
- Trust stat 3:

Written by designer:
- Page title:
- Page description:
- Services heading:
- Service blurbs:
- About heading:
- About body:
- Footer tagline:
- FAQ 1 to 4 (only if the answer is known, e.g. from hours, services or Yelp amenities):

Photo picks (path + short description; a photo can be reused):
- Services:
- About:
- Gallery, up to 6:
- Hero image description:

## Pitch notes (not on the page)
- What their web presence is missing:
- Hook to open with:
- Questions to ask in person:
