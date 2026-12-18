# Prospect: Doggy Style Salon

Status: READY FOR REVIEW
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
- Status of brand: default (H1 B1 C1)
- Header font in use: Caprasimo 400 (single weight; headline, headings and wordmark, tracking -0.01em)
- Body font in use: Albert Sans 400, 500, 600
- Colors in use: primary #23412F, accent #F2B632 (heading #1B3324, text #2F3B33, tint #EEF3EA). Source: palette C1
- Corner radius: 16px
- Logo: none, use wordmark (manual/ is empty; no Facebook logo, FB MATCH UNSURE)

## Style options (Morgan picks one of each on the review page)
- H1: Caprasimo 400 | Plump, soft-cornered 70s serif with a homey warmth, like a hand-painted sign outside a home business; cheeky enough for the name.   H2: Gluten 700/600 | Bouncy, hand-drawn rounded letters: the most playful direction.   H3: Instrument Serif 400 | Slim, elegant serif for a calm, spa-like take on the holistic, plant-based side.
- B1: Albert Sans 400/500/600 | Clean geometric sans with a friendly warmth; quiet next to a characterful heading and easy to read on a phone.   B2: Red Hat Text 400/500/600 | Open, rounded shapes built for small text; relaxed and personal.   B3: Alegreya 400/500/600 | Calligraphic, organic book serif for a natural-products feel; best with Instrument Serif or Caprasimo.
- C1 Herb garden: primary #23412F, accent #F2B632 (text on it #1C2A1F), heading #1B3324, text #2F3B33, muted #56645A, page #FFFFFF, tint #EEF3EA, line #D3DECD, on-hero #FFFFFF, overlay rgb(18 38 26 / 0.62) | Basil green and marigold for the plant-based, non-toxic products.
- C2 Tie-dye: primary #3A1434, accent #C8285F (text on it #FFFFFF), heading #2E0F2A, text #3A2B37, muted #6A5666, page #FFFFFF, tint #FBEEF3, line #F0D3DF, on-hero #FFFFFF, overlay rgb(46 14 40 / 0.62) | Plum and hot pink from the tie-dye bandana in their Shih Tzu photo; bold and cheeky like the name.
- C3 Plaid and tangerine: primary #1B4A5A, accent #F08A2C (text on it #22160B), heading #143A47, text #2C3A40, muted #52646B, page #FFFFFF, tint #EAF2F5, line #CFE0E6, on-hero #FFFFFF, overlay rgb(16 50 62 / 0.68) | Teal-blue from the plaid bandanas (Yorkie, corgi) with the tangerine of the French bulldog's bandana.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md (min ratios: C1 5.54, C2 5.35, C3 5.46). Hero copy sits on the primary panel; the overlay alone also passes over pure white (4.60 / 4.98 / 4.95).

## Hero
- Headline: Holistic dog grooming in Carrollton, TX
- Subhead: A full-service salon in a Carrollton home, using only plant-based, non-toxic products and putting your dog’s safety and health first.
- Hero image: web/g-03-tan-pomeranian-bandana.jpg (from photos/03-tan-pomeranian-bandana.jpg, 1108px; no source is 1200px+ except the corgi at 1256px, so the photo is framed beside the copy, never full-bleed). Composition: copy on the solid primary panel, photo in a rounded 4:5 frame on the right (a band above the copy on phones) "wearing" a gingham bandana triangle in the accent color.

## Page content
- Service areas: Carrollton, Farmers Branch, Coppell, Lewisville (Yelp lists no service area, so cities bordering the 75007 address)
- Testimonials on page (1 to 2): "Jill is AMAZING! My pup loved her she looked  soooo AWESOME  when I picked her up. She was super easy to get an appointment with. Communicated exceptionally well regarding my pups needs." - Greatful Paws (Google). The only review on Google or Yelp, so one card.

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: Doggy Style Salon
- License line: MISSING
- Email: MISSING
- Thumbtack: none found
- Trust stat 2: MISSING (no Yelp rating, 0 reviews; no Yelp "Established in")
- Trust stat 3: MISSING
- Trust stat 1: 5.0 | from 1 Google review

Written by designer:
- Page title: Holistic Dog Grooming in Carrollton, TX | Doggy Style Salon
- Page description: Holistic dog grooming from a full-service home salon in Carrollton, TX, using plant-based, non-toxic products. Call (214) 777-3157.
- Services heading: MISSING (Services section hidden: no Google Services list, no Yelp Services Offered, no Google review tags)
- Service blurbs: MISSING
- About heading: A vet-clinic groomer with a salon at home
- About body: Doggy Style Salon is a full-service grooming salon in a Carrollton home, run by a holistic professional dog groomer who also grooms at a veterinary clinic. Every grooming product used is plant-based and non-toxic, and your pet’s safety and health come first. On days off from the clinic, the home salon is open for grooming at an affordable price. (Source: owner-written Google profile description. "Jill" is not named because the owner is unconfirmed.)
- Footer tagline: Holistic dog grooming with plant-based products, from a home salon in Carrollton, TX.
- FAQ 1: When are you open? | Every day, Monday through Sunday, from 8 AM to 3 PM. (Google hours, updated by the business; Yelp's conflicting hours not used)
- FAQ 2: What products do you use? | Only plant-based grooming products made with non-toxic ingredients. (Google description)
- FAQ 3: Where is the salon? | It’s a full-service grooming salon in a home at 1629 Cemetery Hill Rd, Carrollton, TX 75007. (Google address + description)
- FAQ 4: Do you take cards? | Yes. Credit and debit cards are accepted. (Google attributes)
- Links on page: Google profile (footer icon and "Leave Us A Review"). Yelp left off: it shows the Little Elm address and 0 reviews. No Facebook (FB MATCH UNSURE).
- Hours on page: Sun-Sat 8 AM–3 PM (Google)

Photo picks (path + short description; a photo can be reused):
- Services: none (section hidden)
- About: web/g-07-goldendoodle-bow-tie.jpg (photos/07-goldendoodle-bow-tie.jpg) | A goldendoodle with a full, fluffy groom and a blue bow tie
- Gallery, up to 6: web/g-01-white-bichon-green-bandana.jpg (photos/01), web/g-02-yorkie-plaid-bandana.jpg (photos/02), web/g-08-black-doodle.jpg (photos/08), web/g-05-corgi-bandana.jpg (photos/05), web/g-04-black-shih-tzu-pink-bandana.jpg (photos/04), web/g-06-french-bulldog-orange-bandana.jpg (photos/06-german-shepherd-bandana.jpg; the dog is a French bulldog, so the web copy is named for what it shows) | A freshly groomed dog at Doggy Style Salon
- Hero image description: A smiling Pomeranian with a short trim and a plaid bandana on the grooming table
- web/ total: about 0.6 MB, 8 images (all Google photos; corgi resized to 1200px, others at source size, JPEG q80 progressive)

## Pitch notes (not on the page)
- What their web presence is missing: No website anywhere, and no Facebook page of their own (the only "Doggy Style Salon" page on Facebook is a Singapore business, so searchers land on the wrong one). Google has one review, no Services list and no prices; Yelp has 0 reviews, no photos, and the wrong city and hours. Nothing online explains the holistic, plant-based, vet-clinic-groomer angle beyond one paragraph on Google.
- Hook to open with: "You showed up in 1,844 Yelp searches, and the listing sends people to Little Elm with no photos and no website. Your Google profile says you're a vet-clinic groomer using only plant-based products; here's a page that actually tells people that."
- Questions to ask in person:
  - Are you Jill? The one Google review names Jill and the owner replied, but the reply isn't signed. Happy to put the groomer's name and story on the page.
  - Yelp lists you at 1150 E Eldorado, Ste 400, Little Elm, with hours Mon-Fri 9-3 and Sat-Sun 10-3. Is that an old location? Google says 1629 Cemetery Hill Rd, Carrollton, open 8-3 every day. Which is right, and should we fix Yelp?
  - Your Google description says you groom on your days off from the vet clinic, but Google shows 8-3 every day. Are those hours real, or by appointment?
  - Do you want the home address on the site, or just "Carrollton" with directions after booking?
  - What services and prices should we list (full groom, bath, nail trim, de-shedding, puppy cuts)? There's no services list anywhere online, so the services section is empty for now.
  - Which plant-based product brand do you use? Naming it would make the holistic angle concrete.
  - Do you have a logo, and a photo of the home salon itself? All current photos are of dogs on the table.
  - Do you also groom cats or only dogs? Google says "Pet groomer"; your description says dog groomer.
  - Google lists a wheelchair-accessible entrance and parking lot. Is that accurate for a home salon?
  - An email for quote requests?
