# Prospect: Mona Mico Ranch

Status: BUILT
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
- Status of brand: default (H1 B1 C1)
- Header font in use: Londrina Solid 900 (H1, rating) / 400 (other headings, wordmark in capitals)
- Body font in use: Andika 400, 700
- Colors in use: primary #3B5722, accent #F8D084 (heading #293C19, text #363F2D, tint #F1F5EA, path #C6B189). Source: palette C1
- Corner radius: 14px
- Logo: none, use wordmark (there is no manual/ folder; fb-logo-source.jpg is a photo of two children with a donkey, not a logo. The real logo, a heart made of a leash with paw prints, is only visible on banners in the photos)

## Style options (Morgan picks one of each on the review page)
- H1: Londrina Solid 900/400 | Tall, hand-cut letters, the closest match to the hand-lettered name on their own banner.   H2: Rye 400 | Wood-type lettering like the sign over a ranch gate, to go with the wagon wheels on the house.   H3: Arima 700/600 | Soft, brushed curves, the gentlest of the three and the closest to a family business.
- B1: Andika 400/700 | Drawn for people learning to read, so every letter is plain and open. Friendly next to the hand-cut headline.   B2: Ubuntu 400/500/700 | Rounded corners and a more modern feel, compact enough for long lines on a phone.   B3: Brygada 1918 400/500/600 | A sturdy old-style book serif, the most traditional choice and a natural partner for Rye.
- C1 Grass, gravel and house paint: primary #3B5722, accent #F8D084 (text on it #2A2210), heading #293C19, text #363F2D, muted #59634D, page #FFFFFF, tint #F1F5EA, line #D7DECA, hero #3B5722 with #FFFFFF text, path #C6B189, overlay rgb(41 60 25 / 0.72) | The ranch itself: grass green, the pale gravel of the path, and a button in the soft yellow of the house.
- C2 Yellow house, blue pot: primary #3A2114, accent #2F69B5 (text on it #FFFFFF), heading #3A2114, text #463930, muted #6B5A4E, page #FFFFFF, tint #FDF4E3, line #E8DAC2, hero #F6CF8B with #3A2114 text, path #A9643C, overlay rgb(58 33 20 / 0.72) | The sunniest of the three: the house yellow fills the first screen, with the rust of the front boulder and the cobalt of the painted pot by the door.
- C3 Pug sign and red paws: primary #22262D, accent #C5261E (text on it #FFFFFF), heading #22262D, text #3B4048, muted #5D636D, page #FFFFFF, tint #F0F2F4, line #D8DCE1, hero #22262D with #FFFFFF text, path #4A505A, overlay rgb(34 38 45 / 0.72) | Charcoal from the cut-out Mona and Mico sign and the logo, with the red of the paw prints in their old portrait.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md. Hero text sits on the solid hero color, never on the photo, so --hero-overlay only tints the page behind the quote pop-up.
- Each palette also sets --color-hero, --color-path and --color-star. Header options also set --case-mark, --h1-scale, --h-scale and --lead-h1.

## Hero
- Headline: Pet boarding and grooming on a McKinney ranch
- Subhead: Named after Mona and Mico, two of our family’s first pugs. Open every day, 10 AM to 5 PM.
- Hero image: web/hero-doodle-mona-mico.jpg (from photos/google-01.jpg, Google, 1353px, saved at 1100px because it only fills half the screen). Composition: the ranch has a gravel path of paw-shaped stepping stones up to the house. The same path climbs beside the hero photo, using a real stone cut out of photos/google-08.jpg (web/paw-stones.webp). Text left, path and photo right; on phones the path and photo sit under the copy.

## Page content
- Service areas: McKinney, Princeton, Fairview, Allen (no Yelp service area listed, so these are the home city plus nearby cities around the address; confirm with the owner)
- Testimonials on page (1 to 2): "Maria was fantastic with our goldendoodle girl Rockie! Not only was the grooming exactly what I asked for, but more importantly our girl was not stressed like she has been at other places we’ve taken her. This is the first time she’s been interested in the other person and not trying to climb on me to save her and take her away! This was before and after her haircut. Pricing is great and I feel like Maria really loves what she does and cares about each of our babies we leave in her care. Definitely a return customer!" - Heather J. (Google); "We had a last minute change in plans and needed a place for Max. He loved the farm and all the animals and was super happy while he was there. I will definitely be using Mona Mico Ranch in the future for our fur baby!" - chindy500 (Google; username shown as displayed)

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: Mona Mico Ranch (display name repeated; no legal name found)
- License line: MISSING
- Email: MISSING (monamicoranch@gmail.com is only printed on flyers in Yelp photos; ask before using it)
- Thumbtack: none found
- Trust stat 2: MISSING (no Yelp "Established in", no Yelp rating)
- Trust stat 3: MISSING
- Hours on page: every day 10 AM-5 PM (Google)
- Social links: Facebook, Google and Yelp. The Yelp listing is claimed and matches name, address and phone; it has no star rating, so no rating is shown.

Written by designer:
- Page title: Pet Boarding & Grooming in McKinney, TX | Mona Mico Ranch
- Page description: Pet boarding, grooming and pet sitting at a ranch on E University Dr in McKinney, TX. Open every day, 10 AM to 5 PM. Call (972) 800-0800.
- Services heading: Stay with us, | or stop in for a haircut
- Services on page: 1. Pet boarding 2. Pet grooming 3. Pet sitting
- Services sourcing: the pack's list has one item, "Pet sitting", from a search snapshot of Yelp. Google has no Services list, but its categories are Pet boarding service (primary), Pet groomer and Pet sitter, its owner description says "grooming and personalized boarding", and the Google reviews describe both. Google comes first, so boarding (their primary category) leads, then grooming, then pet sitting. There is no gift card on purpose: Gift shop is a Google category but not a service, so it's in About and the FAQ. Doggy day care appears only on old flyers and 2012 Yelp reviews, so it's left off.
- Service blurbs: 1. A place for your dog to stay at the ranch while you’re away, even for a full week. (Google category, Google review 6) 2. Haircuts done the way you ask for them. (Google review 2) 3. Someone to look after your pet when you can’t be there. (plain reading of the service)
- About heading: It started with two pugs
- About body: Mona Mico Ranch is named after Mona and Mico, two of our family’s first pugs. We board and groom pets at the ranch on East University Drive, and we make pet gifts by hand. Follow the paw-print stones to the yellow house. There are goats here too. (Facebook description; Google categories and owner description; Google photos; Facebook cover photo)
- Footer tagline: Pet boarding, grooming and pet sitting on East University Drive in McKinney, TX.
- FAQ 1: Are you open on weekends? | Yes. The ranch is open every day of the week, 10 AM to 5 PM. (Google hours)
- FAQ 2: Can my dog stay for a whole week? | Yes, dogs have stayed with us for a week. Call with your dates and we’ll talk it through. (Google review 6; Google description says to call)
- FAQ 3: Do you groom dogs too? | Yes. We do grooming as well as boarding. Tell us what cut you’d like when you call. (Google category, reviews 2 and 5)
- FAQ 4: Do you sell pet gifts? | Yes. We make pet gifts by hand and sell them at the ranch. Call to ask what we have right now. (Google categories Gift shop and Pet store, Google owner description)

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/fb-dog-resting-bed.jpg (fb-photos/fb-05, left edge trimmed to remove a piece of equipment) | A red-brown dog lying on a quilted bed with a gray dog lying behind it 2. web/g-doodle-grooming-table.jpg (photos/google-02) | A curly goldendoodle standing on the grooming table with its mouth open 3. web/fb-golden-hand.jpg (fb-photos/fb-02) | A golden retriever resting its chin near an open hand on the arm of a sofa
- About: web/g-paw-stone-path.jpg (photos/google-06) | A gravel path with paw-shaped stepping stones leading to the yellow ranch house
- Gallery, up to 6: web/y-dogs-picnic-table.jpg (yelp-photos/yelp-06), web/fb-two-doodles.jpg (fb-photos/fb-11), web/fb-dog-ranch-road.jpg (fb-photos/fb-03), web/g-ranch-house.jpg (photos/google-07), web/fb-goats.jpg (fb-cover.jpg, 540px, small tile only), web/fb-dogs-kitchen.jpg (fb-photos/fb-09) | Each photo has its own alt text on the page
- Hero image description: A groomed goldendoodle sitting under a black cut-out sign of two pugs labeled Mico and Mona
- Photos left off: every photo with children (fb-logo-source, fb-01, fb-04, fb-12, yelp-02, yelp-03, yelp-04), the portrait with text over it (yelp-01), the entrance shots with vehicles or the traffic cone (google-03 to google-05), and the puppy whose ears look recently cropped and sore (fb-15).

## Pitch notes (not on the page)
- What their web presence is missing: The whole website. www.monamicoranch.com is linked from Google and printed on their cards and flyers, and it opens a Wix error page. There is nowhere to see services, photos, reviews or hours, and no way to ask about a stay except by phone. Google has only 6 reviews (all 5 stars, the newest from May 2024) and Yelp shows none.
- Hook to open with: "I tapped the website on your Google listing and got an error page. Here's what people could see instead, starting with Mona and Mico and your paw-print path." Backup: "You showed up in 198 Yelp searches with no working website to send people to."
- Questions to ask in person:
  - Did you know monamicoranch.com is showing an error? Do you still have the login for the domain and the Wix account?
  - Is it "Mona Mico Ranch" (Google, Yelp) or "Mona & Mico Ranch" (Facebook)? The mockup uses the Google name.
  - Who is the owner? Reviews mention Maria, and your Google description names Lexi, Keith, Mami Maria and Mama Phemy. Who should be in the About section?
  - Which services do you offer today: boarding, grooming, pet sitting, day care? Is pet sitting at the ranch or in the customer's home?
  - Do you board other pets, or only dogs? The mockup says "pet boarding", as Google does, but every review is about a dog.
  - Are you really open 10 AM to 5 PM every day, including Sundays and holidays? Is that also drop-off and pick-up time for boarding?
  - Do you still have the goats, and can boarding dogs see the other animals?
  - Do you still sell the handmade gifts at the ranch? Those could become their own section.
  - Are monamicoranch@gmail.com and 832-878-3184 (both on your flyers) still in use?
  - Which towns do your customers come from? Princeton, Fairview and Allen are our guess.
  - Can we get the heart-and-paws logo as a file? We only have it in photos of your banner.
