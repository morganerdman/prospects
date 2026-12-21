# Prospect: Blue Barn Pet Resort

Status: RESEARCHED
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/blue-barn-pet-resort/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Blue Barn Pet Resort
- Google category: Pet boarding service
- Phone: (214) 843-7992
- City, State: Princeton, TX
- Address: 4033 FM546, Princeton, TX 75407
- GBP link: https://www.google.com/maps/search/?api=1&query=Blue%20Barn%20Pet%20Resort&query_place_id=ChIJdWorgRQPTIYRy8C_k55AsKs

## Hours (Google)
Mon-Fri 7 AM-6:30 PM, Sat 9 AM-6:30 PM, Sun 12-4 PM

## Reputation (Google)
- Rating: 5.0 from 22 Google reviews

## Reviews (Google, up to 10, 5-star with text only)
1. "Very pleasant in door out door facility, clean beautiful outdoor set up. Definitely would recommend to see. Taking my 2 dogs there this week to try out" - Linda H.
2. "Wonderful! My pups were well taken care of and happy during their visit.  Its so easy to book on the app and the staff is amazing and kind." - Tori K.
3. "Our dog is very anxious but seems to love it here. Shes always excited to see the woman who works there(joelle i believe her name is) and we get daily pictures with updates. Would very much recommend this place." - Haylie G.
4. "Plesent and comforting experience, I feel confident that my Yorkies will be in good hands" - James B.
5. "Finding Blue Barn Pet Resort so close to home in Princeton was truly a blessing. I cannot express how grateful we are for Joelle and her outstanding attention and love she showed our Caesar, an 11 year old Lab. From the daily photos to the frequent updates kept our hearts at ease on vacation. Joelle, took on his interesting feeding schedule and habits to make Caesar feel so welcome, comfortable and loved. We Highly recommend this wonderful facility to look after your furry loved ones anytime!!" - Andrew B.
6. "I was so happy to find this resort; I left my dog there for the first time, and despite my nerves, I have nothing bad to say. Excellent service. They sent me photos and updates about Nico every day, and best of all, it's very close to my home. Thank you for taking such good care of our dog." - Elizabeth M.
7. "She sent pictures and updates of our dogs daily. It was great that they had a place to play and be safe while we were away for a few days." - S. T.
8. "We boarded our cats, and they were well taken care of. I received pictures several times a day showing how they were doing. Joelle played with them and made them feel very comfortable. Joelle made everything so easy for us and for our fur-babies. Would definitely choose to board here again." - Gossamer K.
9. "You can tell they love pups! Great place to board your pets!" - Leah B.
10. "Highly, highly recommend them to anyone! I have a super clingy dog that gets anxious when my family and I are out of the house, so I was terrified of leaving him with anyone. I called Blue Barn Pet Resort to inquire about their services and she recommended I bring my dog in to see how he does with a brief visit. As soon as we got off of the car, my dog ran around their gated area and had so much fun. I knew he was in good hands when my dog looked happy and even interacted with her. I picked him up the next day and he was as happy as if he were with someone he's known for forever! I received picture updates about his day and it was reassuring that he was being taken care of!" - Daniela T.

## Services
- Source: Google review tags (Google profile has no Services list and no Yelp listing was found, so there is no Yelp Services Offered)
- List: Dog care, Pet boarding (the tags themselves are "dog care" and "pet resort"; the website lists Boarding Suites and Doggie Day Care, and Google reviews mention cat boarding)
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
https://bluebarnpetresort.com/
Weaknesses of current site (Hostinger AI Builder / Zyro site, last modified 2026-11-21):
- Broken images: the home page hero background image has no source (the image tag has no src, and its srcset is null), so a broken-image icon shows at the top-left of the hero on desktop and mobile. The thumbnail for the blog card on the home page is also missing, so it shows as a plain blue box with a broken-image dot.
- Stale construction content: the home page features a blog post "Construction Update: Blue Barn Pet Resort Progress" dated 2/3/2024 (the post itself says 2/4/2024). It describes the building shell, wiring and plumbing going in before opening ("we are eagerly looking forward to welcoming you"), which reads as if the resort is not open yet, almost 3 years later. The post (/blog-post) is also listed in the sitemap.
- Booking friction: the hero says "Download Our Mobile App to Schedule Your Pet's Stay!" in bold, but it is not a link, and no App Store or Google Play link or badge appears anywhere on the site. The app exists ("Blue Barn Pet Resort" on the Apple App Store, 5.0 from 16 ratings, by iTrust Ventures LLC). Day care packages are also only "available to purchase on our App". The only web option is a contact form (name, email, message). The phone number and email are plain text, not tap-to-call or mailto links.
- "Happy Customers" testimonials are hard to read: the three quotes are set in small, low-contrast blue-gray text on top of a full-width photo of a dog in a blue bed. On mobile the text is larger, but it sits over the dog's face and the bed and is still low contrast. The quotes show first names only, with no star rating or link to the 5.0 Google rating.
- Wrong or dead social links: the Instagram icon links to the generic https://www.instagram.com/ home page, not a profile. The home page HTML also contains a Facebook icon linking to facebook.com/bluebarnpetresort, which is an unrelated pet sitter in Apple Valley, CA (see Research notes). The footer Facebook icon links to the correct page (profile.php?id=61555153804112).
- Mobile layout: on a phone-width screen the hero heading wraps to four lines ("Dog and Pet / Boarding-Blue / Barn / Pet / Resort") between two small photos. On the Gallery page the heading "Experience the Ultimate Doggie Day Care at Blue Barn Pet Resort" drops below all the photos instead of sitting above them.
- Weak SEO and accessibility: the home page title repeats the brand ("Luxury Pet Resort - Blue Barn Pet Resort | Blue Barn Pet Resort"). The Gallery and Policies pages have no H1. Content photos have empty alt text. The home page has no address, hours or map (they are only on /contact). The Policies page is one long bullet list in small type, and the cat vaccination list has an empty "Panleukopenia (also known as feline distemper)-" item.
- Technical basics are fine: HTTPS works with HSTS, http:// and www redirect (301) to https://bluebarnpetresort.com/, there is a mobile viewport tag, the server responds in about 1 s, and unknown URLs return a real 404. Boarding prices are published (Standard Room $55/night, $90 for two dogs; Deluxe Suite $70, $105 for two; Executive Suite $80, $115 for two; day care $30/day).
- Hostinger shows an automatic "Checking your browser before accessing bluebarnpetresort.com" interstitial to some automated/headless visits (seen on a few page loads). It is not confirmed to affect real visitors.

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/profile.php?id=61555153804112
- Page name: Blue Barn Pet Resort
- Category: Animals and pets
- Description: Blue Barn Pet Resort is a luxury pet boarding and doggie daycare facility.
- Phone: (214) 843-7992
- Address: 4043 FM 546, Princeton, TX, United States, 75407 (conflicts with Google/website 4033 FM 546; see Research notes)
- Rating text: 100% recommend (11 reviews)
- Logo source: fb-logo-source.jpg (993px)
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
- Search appearances: MISSING (pitch notes only, never on the page)
- Related search tags: MISSING (pitch notes only)
- Amenities / attributes: MISSING
- Menu / pricing: MISSING

## Reviews (Yelp, up to 10, 5-star with text only)
none found (no Yelp listing)

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- google-01.jpg - 2000px wide
- google-02.jpg - 2000px wide
- google-03.jpg - 2000px wide
- google-04.jpg - 2000px wide
- google-05.jpg - 2000px wide
- google-06.jpg - 2000px wide
- google-07.jpg - 2000px wide
- google-08.jpg - 2000px wide

Facebook (fb-photos/, up to 20):
- fb-01.jpg - 1536px wide
- fb-02.jpg - 1512px wide
- fb-03.jpg - 1536px wide
- fb-04.jpg - 1536px wide
- fb-05.jpg - 1536px wide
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
- fb-16.jpg - 1536px wide
- fb-17.jpg - 1536px wide
- fb-18.jpg - 1536px wide
- fb-19.jpg - 1536px wide
- fb-20.jpg - 1536px wide

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- none (no Yelp listing found)

## Research notes
- **Facebook match confirmed:** https://www.facebook.com/profile.php?id=61555153804112 ("Blue Barn Pet Resort", 912 followers) matches the name, phone (214) 843-7992, website (bluebarnpetresort.com) and email (bluebarnpetresort@yahoo.com). It is the Facebook link in the website footer and on the Contact page. Facebook lists "Online booking" as a service. The newest of the 10 recent posts returned is dated 2024-12-18, so the page may not have posted since then (unverified).
- **Wrong Facebook link on the website:** the vanity URL https://www.facebook.com/bluebarnpetresort is a different business: "Blue Barn Pet Resort", category Pet Sitter, in Apple Valley, CA 92307, linking to a Rover sitter profile (rover.com/sit/laceyc80471). The home page HTML includes a Facebook icon pointing to this CA page. Worth asking the owner about.
- **Address conflict:** Facebook lists 4043 FM 546, Princeton, TX 75407. Google and the website Contact page list 4033 FM 546 (written "4033 FM546" on Google). Google is primary, so use 4033 and ask which is correct.
- **Phone error on Facebook:** a Facebook post from 2024-12-09 says "Call us to schedule your tour today! 224-843-7992", but the business phone is (214) 843-7992.
- **Hours conflict:** Google lists Sunday 12-4 PM. The website Contact page lists "Sunday: 10:00-12:00 and 2:00-4:00". Mon-Fri 7 AM-6:30 PM and Sat 9 AM-6:30 PM match on both. No holiday or special hours were returned by Google, so there are no holiday-hours errors to flag. Google is primary.
- **Google listing:** the scrape returned claimThisBusiness = true, which suggests the profile may be unclaimed (worth confirming). All 22 Google reviews are 5-star. 2 of them (A T, Lucretia Hardin) have no text and were left out. None of the reviews has an owner reply. Review tags: dog care (10), daily picture updates (5), daily updates (5), vacation (3), playtime, happy pet, attentive staff, pet resort, love and care, home (2 each).
- **Owner:** Google reviews name "Joelle" as the owner (Nancy Gonzalez: "Joelle, the owner"). Brian Reagan says the owner/operator is "a former Princeton ISD teacher" and "lives on property". Owner is not listed on any profile.
- **Other facts:** Email on website and Facebook: bluebarnpetresort@yahoo.com. Website says "family owned and operated" and requires a Meet and Greet before boarding is approved. Dogs 9 months or older must be spayed or neutered. A 50% deposit is required for holiday weeks. Policies list vaccinations for both dogs and cats, and the site mentions cat boarding.
- **Yelp:** No Yelp listing found. nice_dev/yelp-reviews-scraper (details ON, reviews ON, 5-star only) searched "Blue Barn Pet Resort" in Princeton, TX and saved 0 items ("No reviews found"). Direct alias lookups for blue-barn-pet-resort-princeton and -princeton-2 returned "Yelp has no business with this alias". pro100chok/yelp-scraper searches for "Blue Barn Pet Resort" and "pet boarding" in Princeton, TX returned 15 other businesses. A nice_dev search for "pet boarding" in Princeton returned 30 businesses, none of them Blue Barn. Web searches found no Yelp page, and direct Yelp URLs return HTTP 403 to curl. All Yelp fields are MISSING.
- **Services:** Google profile has no Services list and there is no Yelp listing, so Services uses Google review tags. Website services for context: Boarding Suites (Standard Room, Deluxe Suite, Executive Suite) and Doggie Day Care.
- **Missing fields:** Google Services list, all Yelp fields, Yelp photos.
- **Photo curation:** Saved 30 resized JPEGs: 8 Google (all 2000px wide, from originals 3024-4284px wide), 20 Facebook (1512-1536px wide), plus fb-logo-source.jpg (993px, B/B monogram wordmark) and fb-cover.jpg (960px, red holiday version of the logo). Google returned 14 images. Skipped a photo taken from inside a car (side mirror), a distant yard shot and a playground shot. Facebook: all 20 returned photos are dogs in the play yard. None are flyers. fb-10 shows a small dog near a slide with an RV and street behind it. Several Facebook shots are similar yard photos. No Yelp photos. Hero candidates: the Google photos are high-resolution (2000px wide).
- **Apify runs:** compass/crawler-google-places and automation-lab/facebook-pages-scraper succeeded (the Facebook page scraper was run once with both Facebook URLs). memo23/facebook-photos-scraper was first run on facebook.com/bluebarnpetresort, which returned 20 photos of the unrelated CA page. Those were discarded, and a second run on profile.php?id=61555153804112 returned 20 photos of the correct page. pro100chok/yelp-scraper returned "No input to scrape" twice when proxy settings were passed at the top level. It worked once proxyConfiguration was nested. No captchas blocked the scrapers.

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
