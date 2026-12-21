# Prospect: Blue Barn Pet Resort

Status: BUILT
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
- Status of brand: default (H1 B1 C1)
- Header font in use: Gilda Display 400, tracking -0.012em
- Body font in use: Manrope 400, 500, 600
- Colors in use: primary #234A70, accent #F5BE86, barn wall #2C5882 (heading #16314D, text #2F3D4B, tint #EDF3F8). Source: palette C1
- Corner radius: 3px
- Logo: none, use wordmark (manual/ is empty; fb-logo-source.jpg is a 993px B/B monogram, reference only)

## Style options (Morgan picks one of each on the review page)
- H1: Gilda Display 400 | An elegant serif with the same fine strokes as the B/B monogram in their logo, so the name reads as a resort.   H2: Fjalla One 400 | Sturdy, narrow letters like a painted sign on the side of a barn.   H3: Montserrat 700/600 | Wide, plain letters close to the BLUE BARN line in their logo, for a clean and modern look.
- B1: Manrope 400/500/600 | Clean and open, easy to read on a phone and a calm partner to a fine serif.   B2: Inria Serif 400/700 | A crisp book serif that gives the page a slower, more personal voice.   B3: Raleway 400/500/600 | Light and stylish with wide round letters, the dressiest of the three.
- C1 Barn siding and apricot: primary #234A70, accent #F5BE86 (text on it #2B1A0A), heading #16314D, text #2F3D4B, muted #55636F, page #FFFFFF, tint #EDF3F8, line #CEDAE5, barn wall #2C5882 (text on it #FFFFFF), roof trim #1B2126, sky #DCEAF6, overlay rgb(9 28 48 / 0.34) | The painted blue of the barn itself, with a button in the apricot of the doodles and the gravel path.
- C2 White door and pink ball: primary #24292E, accent #C22A60 (text on it #FFFFFF), heading #1D2226, text #3A4248, muted #5B656C, page #FFFFFF, tint #F1F4F6, line #D5DCE1, barn wall #DFE8EF (text on it #1D2226), roof trim #24292E, sky #FFFFFF, overlay rgb(36 60 82 / 0.17) | A lighter, quieter barn: the soft black and white of their logo and front door, with a button the pink of the ball in the yard.
- C3 Summer yard and tennis ball: primary #1E4A32, accent #DDEB5C (text on it #1B2A0E), heading #163A27, text #2E4237, muted #51645A, page #FFFFFF, tint #EFF6EA, line #D0DFCE, barn wall #9CC8E6 (text on it #10301F), roof trim #163A27, sky #EAF5D8, overlay rgb(14 58 84 / 0.22) | The barn on a bright day, with green from the lawn and a tennis-ball yellow button.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md. The barn in the hero stays some shade of blue in all three palettes, because of the name. Each palette also sets --wall, --rib, --eave and --sky for the hero, and --hero-overlay is the shadow line under each row of siding (hero text passes 4.5:1 on the wall and on the full-strength shadow line).
- Header options also set --h1-scale and --h-scale so all three fonts land at a similar size.

## Hero
- Headline: Dog and cat boarding at the blue barn in Princeton
- Subhead: A fenced yard to play in, and photos of your pet sent to you while you’re away.
- Hero image: web/hero-doodle-barn.jpg (from photos/google-08.jpg, Google, cropped to leave out the photographer's shadow, 1240px). Composition: the whole hero is the front of the barn, with a low roof line and dark trim across the top, blue metal siding behind the copy, and the yard photo standing in a white-trimmed barn door at the right. On phones the door stands under the copy.

## Page content
- Service areas: Princeton, McKinney, Farmersville, Lowry Crossing (no published service area, so these are the home city and nearby cities; confirm with the owner)
- Testimonials on page (1 to 2): "Finding Blue Barn Pet Resort so close to home in Princeton was truly a blessing. I cannot express how grateful we are for Joelle and her outstanding attention and love she showed our Caesar, an 11 year old Lab. From the daily photos to the frequent updates kept our hearts at ease on vacation. Joelle, took on his interesting feeding schedule and habits to make Caesar feel so welcome, comfortable and loved. We Highly recommend this wonderful facility to look after your furry loved ones anytime!!" - Andrew B. (Google); "We boarded our cats, and they were well taken care of. I received pictures several times a day showing how they were doing. Joelle played with them and made them feel very comfortable. Joelle made everything so easy for us and for our fur-babies. Would definitely choose to board here again." - Gossamer K. (Google)

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: Blue Barn Pet Resort (display name repeated; no legal name found)
- License line: MISSING
- Email: bluebarnpetresort@yahoo.com (Facebook, confirmed match, and their website; Google has none)
- Thumbtack: none found
- Trust stat 2: MISSING (no Yelp listing)
- Trust stat 3: MISSING
- Address on page: 4033 FM 546 (Google and website). Facebook says 4043, but the number plate on the barn in google-08.jpg reads 4033.
- Hours on page: Mon-Fri 7 AM-6:30 PM, Sat 9 AM-6:30 PM (Google and website agree). Sunday is left blank on purpose because Google and the website disagree, and the FAQ asks people to call for Sunday times.
- Social links: Facebook (the profile.php page, not the unrelated California page) and Google. No Yelp listing, so no Yelp icon.

Written by designer:
- Page title: Dog & Cat Boarding in Princeton, TX | Blue Barn Pet Resort
- Page description: Dog and cat boarding at 4033 FM 546 in Princeton, TX, with a fenced play yard and photo updates while you’re away. Call (214) 843-7992.
- Services heading: Good company | while you’re away
- Services on page: 1. Dog care 2. Pet boarding (the whole pack list, in order; two cards)
- Service blurbs: 1. Playtime in the fenced yard, with grass to run on, slides to climb and toys to chase. (Google review 7, Google and Facebook photos) 2. Overnight stays for dogs and cats. We’ll send photos and updates so you know how they’re doing. (Google reviews 3, 5, 6, 7, 8, 10)
- About heading: Yes, the barn really is blue
- About body: Blue Barn Pet Resort boards dogs and cats on FM 546 in Princeton, and does doggie daycare too. Outside there’s a fenced grass yard with slides, a playhouse and tennis balls to chase. Our reviewers often mention the daily photos and updates, and several of them thank Joelle by name. (Facebook description, Google reviews 3, 5 and 8, Google review tags, photos)
- Footer tagline: Dog and cat boarding on FM 546 in Princeton, TX.
- FAQ 1: Will I hear how my pet is doing? | Yes. We’ll send you photos and updates during the stay. It’s one of the things our Google reviewers mention most. (Google reviews and tags)
- FAQ 2: Do you board cats? | Yes. Cats are welcome to stay as well as dogs. (Google review 8)
- FAQ 3: Can my dog come for a visit first? | Yes. If your dog gets nervous away from home, a short visit is a good way to see how they do. Call (214) 843-7992 to set one up. (Google review 10)
- FAQ 4: What time can I drop off or pick up? | We’re open Monday to Friday from 7 AM to 6:30 PM, and Saturday from 9 AM to 6:30 PM. Please call for Sunday times. (Google hours)

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/fb-two-dogs-playhouse.jpg (fb-photos/fb-07) | A tall black dog and a brown and white pointer beside a play slide in the fenced yard 2. web/g-welcome-cleo.jpg (photos/google-06) | A curly tan dog sitting next to a chalkboard that reads Welcome to Blue Barn Pet Resort, Cleo
- About: web/fb-hound-blue-barn.jpg (fb-photos/fb-20) | A tan and white dog standing in the yard in front of the blue barn and its white door
- Gallery, up to 6: web/g-doodle-leaping.jpg (photos/google-07), web/g-tan-dog-smiling.jpg (photos/google-02), web/g-doodle-bandana.jpg (photos/google-01), web/fb-aussie.jpg (fb-photos/fb-14), web/fb-merle-walking.jpg (fb-photos/fb-17), web/fb-pointer.jpg (fb-photos/fb-02) | Dogs in the yard at Blue Barn Pet Resort (each photo has its own alt text on the page)
- Hero image description: A white doodle on its hind legs in the grass, watching a tennis ball in the air in front of the blue barn

## Pitch notes (not on the page)
- What their web presence is missing: They have a website, but the hero photo is broken, so visitors see a broken-image icon at the top. The home page still features a February 2024 construction update, which reads as if they haven't opened yet. It tells people to download the app but never links to it, and the phone number and email can't be tapped. The Instagram icon goes to Instagram's own front page, and one Facebook link goes to a different Blue Barn Pet Resort in California. The customer quotes don't mention the 5.0 Google rating, and the address and hours are only on the contact page. There's no Yelp listing.
- Hook to open with: "You have a perfect 5.0 on Google, and your barn really is blue. This page puts both on the first screen. Your current home page has a broken photo there, and a post about the building going up in 2024."
- Questions to ask in person:
  - What are your Sunday hours? Google says 12 to 4 PM and your website says 10 to 12 and 2 to 4. The mockup leaves Sunday blank until you confirm.
  - Is 4033 FM 546 right? Facebook says 4043, but the plate on your barn looks like 4033, so the mockup uses that.
  - Did you know a Facebook link on your home page goes to a pet sitter in Apple Valley, California? A December 2024 Facebook post also has your phone number as 224 instead of 214.
  - Joelle, are you the owner, and did you teach in Princeton ISD? Reviewers mention both, along with living on the property. Would you like that in the About section? The mockup only uses your first name, from the reviews.
  - Have you claimed your Google listing? It looks unclaimed. It has no services list, and none of the 22 reviews has a reply.
  - Which services should lead? Google only has the tags "dog care" and "pet resort", so the mockup has two cards. Your website lists doggie day care and three suites (Standard, Deluxe, Executive), which would make strong cards, and do you want prices shown?
  - Do you do a meet and greet before every first stay? Your website says it's required, so we could add it to the FAQ.
  - Can you send the App Store and Google Play links, so the page can point people to the app?
  - Which cities do your customers come from? The mockup lists Princeton, McKinney, Farmersville and Lowry Crossing.
  - Is anyone still posting on Facebook? The newest post we found is from December 2024. Do you have an Instagram?
  - Do you have photos of the suites or of cats staying with you? Every photo we found is of a dog, mostly in the yard.
  - Can we get the B/B logo as a vector or large PNG?
