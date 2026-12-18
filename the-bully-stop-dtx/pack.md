# Prospect: The Bully Stop DTX

Status: READY FOR REVIEW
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
- Status of brand: default (H1 B1 C1)
- Header font in use: Barlow Condensed 800 italic (hero headline, uppercase; wordmark) / 700 italic (section headings) / 700 (card titles, FAQ)
- Body font in use: Barlow 400, 500, 600
- Colors in use: primary #161D2B, accent #E3AF2B (heading #141A26, text #2C323F, tint #EFF1F5). Source: palette C1
- Corner radius: 3px
- Logo: none, use wordmark (manual/ is empty; fb-logo-source.jpg is a 200px paw-and-three-bullies badge with slanted "THE BULLY STOP" lettering, used only as type and color reference)

## Style options (Morgan picks one of each on the review page)
- H1: Barlow Condensed 800 italic / 700 | Heavy, slanted condensed letters like THE BULLY STOP on their storefront sign.   H2: Unbounded 800/600 | Wide, blocky streetwear and sneaker-shop letters for a newer, more urban look.   H3: Ultra 400 | A fat Texas feed-store slab, like a hand-painted sign or a sack of feed.
- B1: Barlow 400/500/600 | Regular-width partner of Barlow Condensed: plain, sturdy, easy on a phone.   B2: Libre Franklin 400/500/600 | Classic American gothic, no-nonsense like a feed-store price board.   B3: Bitter 400/500/600 | Sturdy slab serif for a warmer, old-time shop feel; pairs with Ultra.
- C1 Sign and chain: primary #161D2B, accent #E3AF2B (text on it #1A1406), heading #141A26, text #2C323F, muted #596072, page #FFFFFF, tint #EFF1F5, line #D7DBE3, overlay rgb(14 19 30 / 0.62) | The black storefront sign with a gold button, like the gold Cuban-link chains in their collar case.
- C2 Raw bar: primary #571621, accent #2B6A8A (text on it #FFFFFF), heading #3D0F17, text #3A2A2D, muted #6A5457, page #FFFFFF, tint #F8EEEC, line #EBD5D2, overlay rgb(46 12 18 / 0.62) | Deep raw-meat red with a cold freezer-steel blue button, built around the raw food they're known for.
- C3 Front lawn: primary #213F2A, accent #E59E86 (text on it #2A1610), heading #1A3322, text #2D3A30, muted #55635A, page #FFFFFF, tint #EDF3EB, line #D0DCCD, overlay rgb(16 34 22 / 0.62) | The lawn the bulldogs pose on, with a rose-gold button from the rose-gold chains in the case.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md (min ratios: C1 5.56, C2 5.95, C3 5.61; hero text checked on the panel and on the photo with the overlay).
- Header options also set --style-heading, --case-h1 and --h1-scale (italic + uppercase + larger size only for the condensed H1).

## Hero
- Headline: Raw food, dog food and a self-wash station in Dallas
- Subhead: A small pet store on the I-35 service road, open seven days a week.
- Hero image: web/hero-four-bullies-outside-shop.jpg (from fb-photos/four-bullies-outside-shop.jpg, 2000px, resized to 1920). Composition: poster stack. The photo is a wide band on top (four bulldogs on the grass in front of the Dallas storefront with its "The Bully Stop Dallas TX" window decals), the copy sits below on the solid primary panel, split by a slanted gold accent bar. On desktop the headline takes the left column and subhead, buttons and stats the right.

## Page content
- Service areas: Dallas, Farmers Branch, Carrollton, Addison (no Yelp service area; cities around the 75229 address)
- Testimonials on page (1 to 2): "The Bully Stop is my One Stop Shop for all my Pets Raw Food Needs, 5 + Customer Service." - Anthony M. (Google); "From the moment I walked in, the staff was friendly and helpful!" - Estephany H. (Google)

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: The Bully Stop, LLC (Facebook page name; the Dallas storefront sign also reads "THE BULLY STOP, LLC"; Google has none)
- License line: MISSING
- Email: MISSING
- Thumbtack: none found
- Trust stat 2: MISSING (no Yelp listing, so no Yelp rating or "Established in")
- Trust stat 3: MISSING

Written by designer:
- Page title: Pet Store in Dallas, TX | The Bully Stop DTX
- Page description: Raw pet food, dog food, treats and a self-wash dog station at 11441 I-35 Service Rd in Dallas, TX. Call (469) 845-5775.
- Services heading: Food, treats | and a place to wash your dog
- Services on page: 1. Raw Pet Food 2. Dog Food (Google review tags, the pack's Services list) 3. Self-Wash Dog Wash 4. Pet Treats (Google review mentions the pack lists as supplements: Oscar M.'s 5-star review "self wash my dogs ... good quality food and treats")
- Service blurbs: 1. Frozen raw food for dogs, kept in the shop’s freezer. 2. Bags of dry dog food on the shelves, ready to take home. 3. Bathe your dog yourself at the shop’s wash station. 4. Treats and chews to pick up along with your dog’s food.
- About heading: A small pet store on the I-35 service road
- About body: The Bully Stop DTX is a small pet store in Dallas, here to help with all your pet needs. It stocks raw food, dog food and treats, and has a self-wash station where you can bathe your dog yourself. Find it at 11441 I-35 Service Rd, open every day of the week. (Sources: Google owner description "Small pet store, we are here to help you with all your pet needs"; Google review tags and reviews; Google address and hours.)
- Footer tagline: Raw food, dog food, treats and self-wash in Dallas, TX.
- FAQ 1: When are you open? | Monday 10 AM to 6 PM, Tuesday and Wednesday 9 AM to 6:30 PM, Thursday through Saturday 9 AM to 6 PM, and Sunday 11 AM to 5:30 PM. (Google hours)
- FAQ 2: Can I wash my dog at the shop? | Yes. There’s a self-wash station where you can bathe your dog yourself. (Google review, Oscar M.)
- FAQ 3: Do you sell raw dog food? | Yes. Raw pet food is sold frozen in the shop, along with dry dog food and treats. (Google review tags; Google photo of the raw-food freezer)
- FAQ 4: Is the shop wheelchair accessible? | Yes. The entrance and the parking lot are wheelchair accessible. (Google attributes)
- Gallery heading changed from "Our Work" to "Inside the shop" (a store, not a service trade).

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/raw-food-chubs-pack.jpg (fb-photos/raw-food-chubs-pack.jpg) | Frozen chubs of raw dog food packed side by side 2. web/bully-on-xl44-food-bags.jpg (fb-photos/bully-on-xl44-food-bags.jpg) | A bulldog sitting on top of stacked bags of XL-44 dog food 3. web/self-wash-station-room.jpg (fb-photos/self-wash-station-room.jpg) | The self-wash room with steel tubs and a grooming table 4. web/g-supplements-treats-display.jpg (photos/supplements-treats-display.jpg) | Shelves of dog treats and goat milk in the shop
- About: web/dallas-storefront-suite-119.jpg (fb-photos/dallas-storefront-suite-119.jpg) | The Bully Stop storefront in Dallas, with its paw-print sign above the door
- Gallery, up to 6: web/g-shop-interior-supplies.jpg (photos/), web/g-raw-food-freezer.jpg (photos/), web/g-inukshuk-dog-food-shelves.jpg (photos/), web/chains-collars-case.jpg (fb-photos/), web/grooming-shampoos-shelf.jpg (fb-photos/), web/raw-bar-aisle.jpg (fb-photos/) | Inside The Bully Stop: raw food, dog food, collars and grooming supplies
- Hero image description: Four bulldogs sitting on the grass in front of The Bully Stop storefront in Dallas
- web/ total: 2.6 MB, 12 images (hero 1920px; others 1000px wide or source size if smaller; JPEG q80 progressive). fb-cover.jpg (Fort Worth storefront) and fb-logo-source.jpg are not used on the page.

## Pitch notes (not on the page)
- What their web presence is missing: No website at all (none on Google or Facebook, none found by web search) and no Yelp listing, so Google and a Facebook page shared with the Fort Worth shops are the only places to find them. The Facebook page still describes a Fort Worth store, shows a Fort Worth phone number and drops its map pin in Fort Worth, so anyone looking for the Dallas shop on Facebook gets sent to the wrong city. Google has no Services list, so the raw food and self-wash station only come up in reviews.
- Hook to open with: "Right now if someone in Dallas looks you up on Facebook, they get a Fort Worth phone number and a map pin in Fort Worth. Here's a page that's only about the Dallas shop: your bulldogs out front, the raw food, the self-wash, your hours and the right number."
- Questions to ask in person:
  - Which name do you want on the site: "The Bully Stop DTX" (Google) or "The Bully Stop, LLC" (Facebook and the storefront sign)? Is the LLC the same for the Dallas and Fort Worth shops?
  - Which phone number is the Dallas shop's: (469) 845-5775 (Google, used on the page), (214) 377-7205 (April 2025 Facebook post) or (817) 386-9731 (Facebook header, Fort Worth)?
  - Should the address show "Suite 119"? Facebook posts and the storefront door include it; Google doesn't.
  - Are Google's hours current (Mon 10-6, Tue-Wed 9-6:30, Thu-Sat 9-6, Sun 11-5:30)? Older Facebook posts said Mon-Fri 11-8, Sat 11-6, Sun 12-6.
  - Facebook's map pin and "Northside of Fort Worth" description are out of date for Dallas; want help fixing those, or a separate Dallas page?
  - Are the Facebook interior photos (self-wash room, raw bar, chains and collars case, shampoos) from the Dallas shop or the Fort Worth ones? The page uses them, and Google's own photos for the shop-floor shots.
  - Self-wash: price, whether it's walk-in, and what's included (shampoo, towels, dryer)? That would make a strong FAQ.
  - What raw and dry food brands do you carry (the photos show XL-44, Origins, Inukshuk, Victor)? Do you sell chains, collars and grooming supplies at the Dallas shop too? Those could be extra service cards.
  - Facebook says you specialize in bull breeds. OK to say that on the site? It's left off for now because that description still names Fort Worth.
  - The template's main button says "Get Free Quote", which doesn't fit a pet store well; would you rather it say "Call the shop" or "Ask about an order" on the real site?
  - Can we get your logo file? The only one we found is a 200px picture on Facebook.
