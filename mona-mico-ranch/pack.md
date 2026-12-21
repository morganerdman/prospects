# Prospect: Mona Mico Ranch

Status: RESEARCHED
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/mona-mico-ranch/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Mona Mico Ranch
- Google category: Pet boarding service (additional categories: Gift shop, Pet groomer, Pet sitter, Pet store)
- Phone: (972) 800-0800
- City, State: McKinney, TX
- Address: 3526 E University Dr, McKinney, TX 75069
- GBP link: https://www.google.com/maps/search/?api=1&query=Mona%20Mico%20Ranch&query_place_id=ChIJl_JjIk4NTIYRcgLlU3PPJzw

## Hours (Google)
Mon-Sun 10 AM-5 PM (open every day)

## Reputation (Google)
- Rating: 5.0 from 6 Google reviews

## Reviews (Google, up to 10, 5-star with text only)
1. "María is amazing at what she does she has take care of or dogs for years Great services I will definitly use her services again." - Marlon R.
2. "Maria was fantastic with our goldendoodle girl Rockie! Not only was the grooming exactly what I asked for, but more importantly our girl was not stressed like she has been at other places we’ve taken her. This is the first time she’s been interested in the other person and not trying to climb on me to save her and take her away! This was before and after her haircut. Pricing is great and I feel like Maria really loves what she does and cares about each of our babies we leave in her care. Definitely a return customer!" - Heather J.
3. "Thank you for taking great care of our pets!" - Personalized Touch
4. "We had a last minute change in plans and needed a place for Max. He loved the farm and all the animals and was super happy while he was there. I will definitely be using Mona Mico Ranch in the future for our fur baby!" - chindy500
5. "all i've had are good experiences here! the only people i trust and know will do an amazing job at grooming my fur baby! the staff is so friendly and you will definitely want to come back." - Valentina
6. "Beautifull people take care my dog for a week .thank you ..." - Martha F.

## Services
- Source: Yelp Services Offered (Google profile has no Services list). Note: the Yelp Services Offered value "Pet sitting" comes from a search-engine snapshot of the Yelp page; the Yelp scrapers do not return a Services Offered field.
- List: Pet sitting
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
https://www.monamicoranch.com/ (listed on Google as http://www.monamicoranch.com/)
Weaknesses of current site:
- The website is DOWN: https://www.monamicoranch.com/ returns HTTP 404 with a Wix "ConnectYourDomain Error" page (the domain points to Wix but is not connected to a published Wix site). The apex https://monamicoranch.com/ and both http:// versions (which redirect to https) return the same 404. /robots.txt and /sitemap.xml also return 404. Checked 2026-12-21.
- Anyone who clicks the website link on Google, or types the web address printed on the business's own cards/flyers (www.monamicoranch.com, seen in Yelp photos), lands on a Wix error page instead of the business.
- Because there is no working site, there is no online presence for services, pricing, photos, reviews, hours or contact form, and no online booking or booking-request option; the Google description says "Just call us for more info", so everything is phone-only.
- HTTPS itself works (valid certificate via Cloudflare, HSTS header), so the problem is the missing/disconnected site, not SSL.
- Strong pitch: a simple new site (services, photos, reviews, click-to-call, booking request) would replace a dead link on their Google profile.

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/817996115016639
- Page name: Mona & Mico Ranch
- Category: Pet Service
- Description: Mona and Mico Ranch is a beautiful place to board your dogs. Name after 2 of our first pugs. 🐶 🐶
- Phone: (972) 800-0800
- Address: MISSING (no street address on the page; a third-party mirror of the page lists "Dallas, TX")
- Rating text: Not yet rated (0 reviews)
- Logo source: fb-logo-source.jpg (1536px)
- Cover photo: fb-cover.jpg (540px)

## Yelp business (from Yelp scrapers)
- Page link: https://www.yelp.com/biz/mona-mico-ranch-mckinney
- Rating: MISSING (0 recommended Yelp reviews, so no star rating; Yelp hides 3 "not recommended" reviews)
- Categories: Pet Sitting, Pets, Pet Services
- Phone: (972) 800-0800
- Hours: MISSING (Yelp lists no hours)
- Services Offered: Pet sitting (from a search-engine snapshot of the Yelp page; not returned by the scrapers)
- Specialties: MISSING
- History: MISSING
- Established in: MISSING
- Owner: MISSING (no owner name/bio on Yelp; Google owner description names family members "Lexi and Keith" guided by "Mami Maria and Mama Phemy", and Google reviews name "Maria" as the groomer/caregiver, but none is confirmed as the owner)
- Service area: MISSING
- Search appearances: 198 (within 15 mi for Pet Sitting; "People also searched: Dog Daycare") (pitch notes only, never on the page)
- Related search tags: MISSING (not returned by the Yelp scrapers) (pitch notes only)
- Amenities / attributes: MISSING
- Menu / pricing: MISSING

## Reviews (Yelp, up to 10, 5-star with text only)
None available: Yelp shows 0 recommended reviews. (Yelp's "not recommended" page lists 3 older positive reviews from 2012 under the name "Mona & Mico"; they are not counted in the rating and are not used here.)

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- google-01.jpg - 1353px wide (goldendoodle posed with pug cutouts and "Mona"/"Mico" signs)
- google-02.jpg - 1800px wide (goldendoodle standing on a grooming table)
- google-03.jpg - 2000px wide (entrance boulder with paw-print "Mona Mico Ranch" sign)
- google-04.jpg - 2000px wide (paw-print sign on the fence by the road)
- google-05.jpg - 1773px wide (driveway boulder with paw-print sign and truck)
- google-06.jpg - 1536px wide (stone path to the ranch house)
- google-07.jpg - 2000px wide (ranch house exterior with wagon wheels)
- google-08.jpg - 1800px wide (paw-print stepping stone in the grass)

Facebook (fb-photos/, up to 20):
- fb-01.jpg - 1536px wide
- fb-02.jpg - 1152px wide
- fb-03.jpg - 1536px wide
- fb-04.jpg - 1536px wide
- fb-05.jpg - 2000px wide
- fb-06.jpg - 1536px wide
- fb-07.jpg - 1536px wide
- fb-08.jpg - 1536px wide
- fb-09.jpg - 1536px wide
- fb-10.jpg - 1536px wide
- fb-11.jpg - 1536px wide
- fb-12.jpg - 1536px wide
- fb-13.jpg - 1536px wide
- fb-14.jpg - 1536px wide
- fb-15.jpg - 1536px wide

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- yelp-01.jpg - 930px wide (two pugs, "Mona" and "Mico" photo)
- yelp-02.jpg - 750px wide (family with dogs indoors)
- yelp-03.jpg - 750px wide (family with pugs in front of memorial backdrop)
- yelp-04.jpg - 750px wide (family with white dog and black pug)
- yelp-05.jpg - 604px wide (pugs on the grass)
- yelp-06.jpg - 1000px wide (person with dogs by a bench)

## Research notes
- **Website down (main pitch point):** The listed website www.monamicoranch.com returns HTTP 404 "ConnectYourDomain Error | Wix.com" on www and apex, http and https (checked 2026-12-21). The Wayback Machine was temporarily offline, so no archived version of the old site could be checked.
- **Facebook match likely, name differs:** https://www.facebook.com/817996115016639 is named "Mona & Mico Ranch" (with "&"), not "Mona Mico Ranch". It matches on phone ((972) 800-0800, same as Google and Yelp) and on the story of the business being named after the family's pugs Mona and Mico; its photos show the same ranch, dogs and pug memorial items as the Google/Yelp photos. The page has no street address or website, and a third-party mirror lists it as "Dallas, TX". Not marked FB MATCH UNSURE because the phone and story match, but the designer should note the name difference. 1,899 followers. Facebook profile picture is a photo of two children with a donkey, not a logo; the cover is goats in a pasture. Neither is a logo.
- **Yelp match confirmed:** https://www.yelp.com/biz/mona-mico-ranch-mckinney ("Mona Mico Ranch") matches exact name, street address (3526 E University Dr, McKinney, TX 75069) and phone ((972) 800-0800). Listing is claimed. 0 recommended reviews; 3 "not recommended" reviews from 2012 call the business "Mona & Mico" and mention doggie daycare.
- **Name variants:** Google/Yelp "Mona Mico Ranch"; Facebook "Mona & Mico Ranch"; older Yelp reviews "Mona & Mico". Ask the owner which name they prefer.
- **Category note:** Queue lists "Dog groomer", but Google's primary category is "Pet boarding service" (Pet groomer, Pet sitter, Gift shop and Pet store are secondary). The Google owner description says they make handmade pet items/gifts and "also can provide grooming and personalized boarding. Just call us for more info." Yelp photos of business cards/flyers say "Pet Lovers Gift Shop", "Doggy Day Care", "Boarding Kennels", "Grooming & Day Camp", and list email monamicoranch@gmail.com and a second number 832-878-3184 (not on Google; context only).
- **Hours:** Google lists 10 AM-5 PM every day including Sunday. Consistent across all 7 days, so not flagged as an error, but worth confirming. No holiday/special hours were returned by Google. Yelp lists no hours.
- **Services:** Google profile has no Services list. Yelp Services Offered "Pet sitting" (search snapshot) used. Google review tags for context: "dog care" (3), "grooming" (2).
- **Reviews:** Only 6 Google reviews, all 5-star, newest from May 2024. Reviewer names "Personalized Touch" and "chindy500" are shown as displayed (not personal names). Reviews mention groomer/caregiver "Maria".
- **Missing fields:** Website content (site down), Facebook address/website/rating, Yelp rating, Yelp hours, Yelp specialties, history, established year, owner, service area, related search tags, amenities, menu/pricing.
- **Photo curation:** Saved 31 resized JPEGs total: 8 Google (1353-2000px wide), 15 Facebook (1152-2000px wide), 6 Yelp (604-1000px wide), plus fb-logo-source.jpg (1536px) and fb-cover.jpg (540px wide, portrait). Google returned 14 photos + 1 Street View thumbnail (Street View download failed with 403 and was skipped); only 2 show dogs (google-01, google-02), the rest are signs, the property and handmade decor, kept because there were few dog photos. Facebook returned 20; skipped goats, cows, a deer, a gravel road with a person walking dogs, and a phone screenshot. Yelp returned 13; only 6 show dogs/family with dogs, the rest are logos, business cards and flyers (skipped). Hero candidates: google-01/google-02 are the only Google dog shots; Facebook photos are up to 1536-2000px wide.
- **Apify runs:** compass/crawler-google-places, automation-lab/facebook-pages-scraper, memo23/facebook-photos-scraper (20 photos) and pro100chok/yelp-scraper succeeded. nice_dev/yelp-reviews-scraper returned 0 dataset items on the first try (startUrls as plain strings was rejected by input validation; retried with objects) and on the retry with starRatings ["5"], because the business has 0 recommended reviews; a third run with includeReviews false returned the business details (hours empty, 3 not-recommended reviews). The Facebook logo/cover URLs were thumbnails (200px/540px); the 1536px logo was fetched from the same CDN URL by dropping the size parameter; the cover stayed 540px.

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
