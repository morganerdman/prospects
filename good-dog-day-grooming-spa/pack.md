# Prospect: Good Dog Day Grooming & Spa

Status: BUILT
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/good-dog-day-grooming-spa/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Good Dog Day Grooming & Spa
- Google category: Pet groomer (no secondary categories)
- Phone: (800) 503-0302
- City, State: Plano, TX
- Address: 800 Fulgham Rd Ste 10, Plano, TX 75093 (mobile grooming business; see Research notes for address conflict with Yelp/Yahoo/MapQuest)
- GBP link: https://www.google.com/maps/search/?api=1&query=Good%20Dog%20Day%20Grooming%20%26%20Spa&query_place_id=ChIJL8c4WK4PVWoR7-rHydRCiTk

## Hours (Google)
Mon-Thu 8 AM-7 PM, Fri closed, Sat 8 AM-7 PM, Sun closed

## Reputation (Google)
- Rating: 4.9 from 28 Google reviews (27 five-star, 1 one-star)

## Reviews (Google, up to 10, 5-star with text only)
1. "This company is wonderful! They do a great job, communicate well, and are very customer service oriented. My dog is well cared for. Viryan is her groomer and he is fantastic! I highly recommend them." - Gina Q.
2. "Calvin is great with my baby. He and Lauren (training him) always make my girl feel special and she always looks beautiful after their visit. I always look forward to every groom. Thanks so much Calvin and Lauren!!" - Karen M.
3. "Viryan always does an amazing job with our pup!" - Baylee H.
4. "I really like the service and convenience that Good Dog Day Grooming offers me! My groomer Viryan is an Ace. My doggies always look great. Thanks, team!" - Patrick S.
5. "Vyran has been grooming our Bailey for a while now and always does a good job!" - Anna N.
6. "Thanks Viryan you are the best Groomer . Period !!!!! Sookie looks amazing 🤩🐶" - Sonia M.
7. "I'm extremely pleased with the amazing job they did with Sookie . She looks wonderful and smells great! You can really tell the care and attention to detail they put into their work. The best part is that they come right to your home, Sookie didn't have to go anywhere or deal with any stress. The service is convenient, professional, and top quality." - Sonia M.
8. "Our groomer Viryan (so professional with a personality filled with enormous warmth) did a beautiful job on our Kai Bear! He looked and smelled sooo good. Kai was strutting proudly with confidence because HE knew he looked AMAZING! But most importantly, Kai enjoyed the pampering he received from Viryan. Thank you Good Dog Day Grooming, and Viryan for a ⭐️⭐️⭐️⭐️⭐️ experience!!" - Channie M.
9. "Wonderful service! Trusted my groomer from the jump! Charlie looks amazing!" - Tamin E.
10. "10/10 Our favorite groomers! Jace loves Viryan! And he always has the perfect cut ❤️" - Tae C.

## Services
- Source: Google review tags (no Google Services list and no Yelp Services Offered found)
- List: Mobile grooming, Nail trim, Haircut
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
https://gooddogdaygrooming.com/ (listed on Google, Facebook and Yelp). Live, modern WordPress site (Beaver Builder theme, WP Rocket, Yoast; pages last modified 2026-06-28) branded "Good Dog Day Grooming" and focused on mobile grooming. HTTPS works (http and www redirect to https://gooddogdaygrooming.com/), mobile viewport set, home HTML about 810 KB uncompressed / ~97 KB compressed, fast response (~0.06 s). Pages: Home, Services (/mobile-grooming-services/), About, Contact, Careers, Request a Quote, Locations. Online booking via MoeGo (booking.moego.pet), "Call or Text 800.503.0302", contact/quote forms (Gravity Forms), Trustindex Google review widget, links to Facebook, Instagram and TikTok. Weaknesses: SECURITY RED FLAG - the /request-a-quote/ page serves injected <link rel="preconnect"> tags pointing to an external IP (http://45.156.87.155:8080/... wp-upgrade-*.php/.css) plus a /wprlab-inj-6f36e645 link (404), seen on two separate fetches; other pages are clean. Careers and Locations pages are empty (header/footer only). Contact page email link shows "gooddog@gooddogdaygrooming.com" but the mailto: goes to "gooddogdaygrooming@gmail.com". Stock Getty Images photos are used on the site (og:image and About/Services/Contact images are GettyImages files) instead of their own van/dog photos. No prices, no hours, no service area list, no owner/team names on the site. Name on site omits "& Spa".

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/profile.php?id=61575584757136 (linked from the website; resolves to facebook.com/people/Good-Dog-Day-Grooming/61575584757136/)
- Page name: Good Dog Day Grooming
- Category: Pet Groomer
- Description: "✨ Fear-Free Mobile Dog Grooming & Spa 🐾 🚐 We bring the spa to your doorstep! 🧡 Stress-free, one-on-one care for happy, healthy pups 📍..." (truncated by scraper)
- Phone: (800) 503-0302
- Address: MISSING (none listed; consistent with a mobile service)
- Rating text: "Not yet rated (0 reviews)"
- Logo source: fb-logo-source.jpg (1889px)
- Cover photo: fb-cover.jpg (1254px)
Also: email listed on Facebook is gooddog@gooddogdaygrooming.com; 45 followers; website listed as http://gooddogdaygrooming.com/.

## Yelp business (from Yelp scrapers)
- Page link: https://www.yelp.com/biz/good-dog-day-grooming-plano
- Rating: no rating shown, 0 Yelp reviews (Yelp also reports 2 "not recommended" reviews)
- Categories: Pet Groomers (parent categories: Pets, Pet Services)
- Phone: (800) 503-0302
- Hours: MISSING
- Services Offered: MISSING
- Specialties: MISSING
- History: MISSING
- Established in: MISSING
- Owner: MISSING
- Service area: MISSING on Yelp
- Search appearances: MISSING (pitch notes only, never on the page)
- Related search tags: MISSING (pitch notes only)
- Amenities / attributes: MISSING
- Menu / pricing: MISSING

## Reviews (Yelp, up to 10, 5-star with text only)
None shown. Yelp lists 0 reviews. The one Yelp photo is attached to a 5-star review by "S M." (Aug 2026): "They are the best . Viryan is the groomer for Sookie and he always gets the best treatment and the best groomer ever." That review is not counted in Yelp's review count, so it is not listed here.

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- 01-apricot-doodle-standing-inside-grooming-van.jpg - 2000px wide
- 02-white-fluffy-dog-with-blue-collar-portrait.jpg - 1513px wide
- 03-cream-long-haired-dog-portrait.jpg - 2000px wide
- 04-brown-doodle-lying-on-carpet.jpg - 2000px wide
- 05-brown-doodle-with-pink-bandana-standing.jpg - 1290px wide
- 06-black-and-white-dog-lying-by-door.jpg - 2000px wide
- 07-cream-doodle-standing-on-carpet.jpg - 2000px wide
- 08-black-doodle-with-yellow-bandana.jpg - 2000px wide

Facebook (fb-photos/, up to 20):
- 01-apricot-doodle-standing-on-van-grooming-table.jpg - 1536px wide
- 02-apricot-doodle-smiling-on-grooming-table.jpg - 1536px wide
- 03-apricot-doodle-with-red-bow-close-up.jpg - 1536px wide
- 04-black-and-white-dog-and-tan-dog-in-grooming-tub.jpg - 1536px wide
- 05-two-small-dogs-in-green-bandana-and-pink-hat.jpg - 1536px wide
- 06-black-and-white-doodle-with-bow-tie-on-table.jpg - 1203px wide
- 07-three-small-dogs-with-bandanas-on-grooming-table.jpg - 1536px wide
- 08-apricot-doodle-lying-on-grooming-table.jpg - 2000px wide
- 09-brown-and-white-doodle-standing-in-grooming-tub.jpg - 1536px wide
- 10-apricot-doodle-in-pink-hat-in-grooming-tub.jpg - 1536px wide
- 11-apricot-doodle-standing-on-grooming-table.jpg - 810px wide
- 12-two-white-dogs-outdoors-by-van.jpg - 1536px wide
- 13-black-dog-with-purple-bandana-on-grooming-table.jpg - 1536px wide
- 14-black-dog-with-yellow-bandana-on-grooming-table.jpg - 1536px wide
- 15-black-schnauzer-on-grooming-table.jpg - 1536px wide
- 16-yorkie-in-yellow-outfit-on-grooming-table.jpg - 1536px wide
- 17-two-yorkies-on-grooming-table.jpg - 1536px wide
- 18-yorkie-with-yellow-bandana-on-grooming-table.jpg - 1536px wide
- 19-white-and-gray-sheepdog-type-dogs-on-table.jpg - 1080px wide
- 20-black-doodle-lying-on-grooming-table.jpg - 1320px wide
(fb-logo-source.jpg - 1889px wide, circular orange/blue sunburst logo with cartoon dog and "Good Dog Day! Mobile Grooming and Spa"; fb-cover.jpg - 1254px wide, illustrated branded grooming van with logo, phone and website)

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- 01-black-poodle-mix-with-bandana-on-recliner.jpg - 750px wide

## Research notes
- Name: Google shows "Good Dog Day Grooming & Spa". Website, Facebook, Yelp, Yahoo and MapQuest show "Good Dog Day Grooming" (logo says "Good Dog Day! Mobile Grooming and Spa"). Same business everywhere.
- Business type: mobile dog grooming (inverter-powered vans that come to the customer's door). Google profile description: "Serving Plano, Allen, Frisco & nearby areas. By appointment only." and "We also serve McKinney, Richardson, Dallas, and surrounding communities." The About page says they "transitioned from our brick-and-mortar roots" to mobile; a Sep 2025 Google review says "We use to work with this groomer in their store, but now that they are mobile".
- ADDRESS CONFLICT: Google lists 800 Fulgham Rd Ste 10, Plano, TX 75093. Yahoo Local and MapQuest list 3333 Sandy Trail Ln, Plano, TX 75023. Yelp lists no street, only Plano, TX 75023. Facebook lists no address. The website lists no address. Because this is a mobile business, confirm with the owner which address (if any) is current before using one on the page.
- Contact consistency: phone (800) 503-0302 matches on Google, website, Facebook, Yelp and Yahoo. Email conflict on the website Contact page: visible text "gooddog@gooddogdaygrooming.com" links to mailto:gooddogdaygrooming@gmail.com; Facebook lists gooddog@gooddogdaygrooming.com.
- Hours: only Google lists hours (Mon-Thu 8-7, Fri closed, Sat 8-7, Sun closed). Friday closed is unusual but appears on Google only; not contradicted elsewhere. Website and Yelp show no hours.
- Owner: MISSING. No owner name on Google, website, Facebook or Yelp. Groomers named in reviews: Viryan (most often; one review spells "Vyran"), Lauren, Calvin (being trained by Lauren), Jackson. The single Google owner reply (to a Jun 2025 review) is written in first person but unsigned.
- Reputation: Google 4.9 from 28 reviews. One 1-star Google review (Feb 2026) alleges an eye ulcer after grooming, a ~$300 vet bill, text-only communication, only a future-groom credit offered, and ~$150 for a deshedding bath with no haircut; it has no owner reply. Only 1 of 28 Google reviews has an owner reply. Yelp: 0 reviews shown, 2 "not recommended" reviews; unclaimed per tri_angle scraper. Facebook: "Not yet rated (0 reviews)", 45 followers.
- Reviews used: the 10 newest 5-star Google reviews with text (Nov 2026 back to Mar 2026); one 5-star review with no text (Apr 2026) was skipped. Reviewer "ANNA NIMITY" written as "Anna N."; "tamin erario" as "Tamin E.".
- Services note: Google profile has no Services section and Yelp returned no Services Offered, so Google review tags were used (mobile grooming 6, convenience 3, smell 3, nail trim 2, haircut 2, others 2). Website Services page lists Dog Haircut and Nail Trimming, Bathing and Drying, Ear Cleaning, Teeth Brushing, De-Shedding; home page says every appointment is "all-inclusive" (baths, trims, nail care, ear cleaning). No prices published anywhere found.
- Website security red flag: /request-a-quote/ (linked from the Services page "Get Your Grooming Quote" button) contains injected preconnect links to http://45.156.87.155:8080/ paths named wp-upgrade-*.php / .css and a /wprlab-inj-6f36e645 link. This pattern looks like a site compromise/SEO spam injection. Confirmed on a second fetch; the other six pages were clean. Strong pitch point (site health/security), but phrase carefully.
- Other website issues: empty Careers and Locations pages (both in the sitemap), contact email mismatch, stock Getty photos instead of their own photos, no pricing, hours, service-area list or team info, name without "& Spa". Otherwise the site is current, mobile-friendly, fast, and has online booking (MoeGo).
- Facebook match: confirmed. Linked from the website, page name "Good Dog Day Grooming", category Pet Groomer, phone (800) 503-0302, website gooddogdaygrooming.com, email gooddog@, and logo/cover match the Google van graphic. Page scraper returned no posts; direct curl got HTTP 400 (login wall), so posts were not reviewed. Profile picture from the page scraper was 200x200; the 1889x1889 original was saved instead. Cover saved at 1254x902 (original).
- Yelp match: confirmed. Yelp name "Good Dog Day Grooming", phone (800) 503-0302, website gooddogdaygrooming.com, Plano TX 75023. tri_angle and kaix returned data; delicious_zebu returned FAILED with empty fields; beatanalytics returned 0 items; tri_angle review scraper returned 0 reviews. Direct curl of Yelp got HTTP 403.
- Photos: Google returned all 10 photos; 8 groomed-dog shots kept (van illustration and one dimly lit portrait skipped). Facebook photos scraper returned 32 photos; logo versions, van cover graphic, green "G" placeholder and near-duplicate shots were skipped, leaving 20 dog photos. Yelp has 1 photo (customer-uploaded, 750px wide). Facebook photos are the strongest set; Google photos are high-resolution.
- Missing: owner name; Facebook address and full description; Facebook posts; Yelp hours, services, owner, history, established year, service area, search appearances, related tags, amenities; Google Services list; pricing.

---

# PART 2: DESIGN (filled by designer, leave blank during research)

## Brand
- Status of brand: default (H1 B1 C1)
- Header font in use: Titan One 400 (its only weight; headline, headings, wordmark, stats), tracking 0
- Body font in use: Outfit 400, 500, 600
- Colors in use: primary #1446A0 (royal blue), accent #FF8A1F (sunburst orange), heading #0C2559, tint #EDF3FF. Source: palette C1 (taken from the van wrap and the Facebook logo; no logo file in manual/)
- Corner radius: 18px (cards 1.25x; the hero photo is a circle)
- Logo: none, use wordmark (manual/ is empty; fb-logo-source.jpg is reference only and is not on the page). The wordmark carries a small CSS sunburst badge drawn from the rays on their logo and van.

## Style options (Morgan picks one of each on the review page)
- H1: Titan One 400 | Heavy, rounded and cheerful, the closest match to the bold "Good Dog Day!" lettering on their van wrap.   H2: Lustria 400 | A calm, gently flared serif for the spa side of the name: softer and more grown-up than the van.   H3: Familjen Grotesk 600/700 | Crisp, modern grotesque with a little quirk in its curves; the clean, professional direction.
- B1: Outfit 400/500/600 | Round, geometric letters that echo the circle of their logo and stay clear on a phone; pairs with all three headers.   B2: Source Sans 3 400/500/600 | Quiet and very readable, so a loud header stays the star; best with Titan One or Familjen Grotesk.   B3: Gentium Book Plus 400/700 | A warm book serif that reads like a note from your groomer; best with Lustria for the full spa feel.
- C1 Van wrap: primary #1446A0 (text on it #FFFFFF), accent #FF8A1F (text on it #2A1300), heading #0C2559, text #26324C, muted #4A5674, page #FFFFFF, tint #EDF3FF, line #CCDAF3, on-hero #FFFFFF, overlay transparent | The royal blue and sunburst orange wrapped around their grooming van and logo; loud, sunny and instantly theirs.
- C2 Spa day: primary #0E5F66 (text on it #FFFFFF), accent #FFAE94 (text on it #3A1408), heading #0A3F44, text #28393B, muted #4D6062, page #FFFFFF, tint #E8F4F2, line #C5DFDB, on-hero #FFFFFF, overlay transparent | Deep spa-water teal with a soft coral, for the calmer "& Spa" side of the business; quieter and more pampering.
- C3 Tennis ball: primary #1D4D33 (text on it #FFFFFF), accent #D4E84A (text on it #1B2A0C), heading #163B27, text #2B372F, muted #4F5E53, page #FFFFFF, tint #F1F6E4, line #D6E3C2, on-hero #FFFFFF, overlay transparent | Tennis-ball yellow-green on a deep park green: playful and outdoorsy, a fresh direction.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md (lowest: C2 muted on tint 5.89). Hero text sits on the solid primary wall, never on the photo, so on-hero is checked against primary (C1 8.70, C2 7.38, C3 9.72).

## Hero
- Headline: Mobile dog grooming and spa, right at your door in Plano
- Subhead: Stress-free, one-on-one grooming in our van, parked outside your home. Serving Plano, Allen, Frisco and nearby areas, by appointment only.
- Hero image: web/hero-apricot-doodle-smiling.jpg (square crop of fb-photos/02-apricot-doodle-smiling-on-grooming-table.jpg, 1536px source, saved at 1100px). Composition: copy on the solid royal-blue wall; the dog sits in a round white-ringed badge on an orange-and-blue sunburst, like their logo and van wrap. Beside the copy on wide screens, above it on phones.

## Page content
- Service areas: Plano, Allen, Frisco, McKinney (from the Google profile description: "Serving Plano, Allen, Frisco & nearby areas" and "We also serve McKinney, Richardson, Dallas"; Yelp lists none)
- Testimonials on page (1 to 2): "I'm extremely pleased with the amazing job they did with Sookie . She looks wonderful and smells great! You can really tell the care and attention to detail they put into their work. The best part is that they come right to your home, Sookie didn't have to go anywhere or deal with any stress. The service is convenient, professional, and top quality." - Sonia M. (Google). "This company is wonderful! They do a great job, communicate well, and are very customer service oriented. My dog is well cared for. Viryan is her groomer and he is fantastic! I highly recommend them." - Gina Q. (Google).

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: Good Dog Day Grooming & Spa
- License line: MISSING
- Email: MISSING (Google has none; Research notes list a conflict between the website's mailto, gooddogdaygrooming@gmail.com, and gooddog@gooddogdaygrooming.com on Facebook and the website text, so it stays off until confirmed)
- Address on page: 800 Fulgham Rd Ste 10, Plano, TX 75093 with map (Google value, per the conflict rule; Yahoo/MapQuest show 3333 Sandy Trail Ln. See questions.)
- Thumbtack: none found
- Trust stat 1: 4.9 | from 28 Google reviews
- Trust stat 2: MISSING (no Yelp rating or "Established in")
- Trust stat 3: MISSING

Written by designer:
- Page title: Mobile Dog Grooming in Plano, TX | Good Dog Day Grooming & Spa
- Page description: Mobile dog grooming and spa that comes to your home in Plano, Allen, Frisco and nearby. Rated 4.9 from 28 Google reviews. Call (800) 503-0302.
- Services heading: A full groom, | parked outside your home
- Service blurbs: 1. Mobile grooming: The grooming van comes to your home, so your dog never has to leave the driveway. 2. Nail trim: Nail care is part of every appointment, done on the grooming table in the van. 3. Haircut: A fresh cut, from fluffy doodles to tidy little Yorkies. 4. Dog grooming: Every appointment is all-inclusive: bath, trim, nail care and ear cleaning. (Cards 1-3 are the Google review tags in pack order; card 4 comes from the Google category "Pet groomer", named "Dog grooming" because every photo, the logo and Facebook are dog-only. "All-inclusive" wording is from their website home page.)
- About heading: From storefront to your front door
- About body: Good Dog Day started out as a brick-and-mortar grooming shop, then went mobile so the spa could come to you. Your dog gets stress-free, one-on-one care in our grooming van, right outside your home, with no car ride. We groom by appointment only, Monday through Thursday and Saturday. (Website About page and a Sep 2025 Google review for the store-to-mobile history; Facebook description for "stress-free, one-on-one"; Google description for "by appointment only"; Google hours.)
- Footer tagline: Mobile dog grooming and spa for Plano, Allen, Frisco and nearby. We bring the spa to your doorstep. (second sentence from their Facebook description)
- FAQ 1: Do you come to my house? | Yes. We're a mobile groomer: the grooming van comes to your home, by appointment only. (Google description, Research notes)
- FAQ 2: What areas do you serve? | Plano, Allen, Frisco and nearby areas. We also serve McKinney, Richardson, Dallas and surrounding communities. (Google description)
- FAQ 3: What days do you groom? | Monday through Thursday and Saturday, 8 AM to 7 PM. We're closed on Friday and Sunday. (Google hours)
- FAQ 4: What's included in a groom? | Every appointment is all-inclusive: bath, trim, nail care and ear cleaning. (website home page)
- Hours on page: Sun Closed, Mon-Thu 8 AM-7 PM, Fri Closed, Sat 8 AM-7 PM (Google)
- Links on page: Google profile (footer icon and "Leave Us A Review"), Facebook. Yelp icon left off: the Yelp page is unclaimed with 0 reviews, so it would send visitors to an empty listing.
- Section wording: eyebrows "What we do", "About us", "Gallery", "Questions", "Google reviews"; headings "Fresh off the grooming table" (gallery), "Good to know before the van pulls up" (FAQ), "What dog owners say" (reviews), "Where the van goes" (areas).

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/service-mobile-at-your-door.jpg (fb-photos/12) | A freshly groomed white poodle mix smiling on the front doormat at home 2. web/service-nail-trim-apricot-doodle.jpg (fb-photos/01) | An apricot doodle sitting on the grooming table in the van with its front paws forward 3. web/service-haircut-yorkie.jpg (fb-photos/16) | A Yorkie on the grooming table after a haircut, with scissors and clippings beside it 4. web/service-groom-doodle-in-tub.jpg (fb-photos/09) | A brown and white doodle standing in the stainless steel tub inside the grooming van
- About: web/about-doodle-inside-van.jpg (photos/01, 4:5 crop) | A freshly groomed apricot doodle sitting inside the grooming van by the open side door
- Gallery, up to 6: web/gallery-1-two-yorkies.jpg (fb-17), web/gallery-2-red-bow-doodle.jpg (fb-03), web/gallery-3-three-small-dogs.jpg (fb-07), web/gallery-4-poodle-pair.jpg (fb-19), web/gallery-5-bow-tie-doodle.jpg (fb-06), web/gallery-6-doodle-pink-bandana.jpg (photos/05) | A dog freshly groomed by Good Dog Day, in the grooming van or back at home
- Hero image description: A smiling apricot doodle with its tongue out on the grooming table inside the Good Dog Day van

## Pitch notes (not on the page)
- What their web presence is missing: They have a decent, fast WordPress site with MoeGo booking, but the Request a Quote page (the one the Services page "Get Your Grooming Quote" button sends people to) carries injected links to an outside IP address (45.156.87.155) that look like a site compromise; worth raising carefully as a security check, not an accusation. The site uses Getty stock photos while they have 20+ great photos of real dogs in their own van, it shows no hours, service areas, team or prices, the Careers and Locations pages are empty, the contact email text and its mailto link point to two different addresses, and the site name drops "& Spa". Their 4.9 from 28 Google reviews only appears inside a widget. Only 1 of 28 Google reviews has an owner reply, and Yelp is unclaimed with 0 reviews.
- Hook to open with: "Your site has your 4.9 on Google, but it's showing stock photos instead of your own dogs, and your quote page has something in its code that shouldn't be there. Here's a home page built from your real grooms, the van and your hours."
- Questions to ask in person:
  - Which name do you want on the site: "Good Dog Day Grooming & Spa" (Google) or "Good Dog Day Grooming" (website, Facebook, Yelp)?
  - Google lists 800 Fulgham Rd Ste 10, but Yahoo and MapQuest show 3333 Sandy Trail Ln. Is either one current, and do you want an address on the page at all as a mobile groomer? (The mockup shows Google's address and map for now.)
  - Confirm service areas: the mockup shows Plano, Allen, Frisco and McKinney from your Google description. Should Richardson or Dallas be on the list?
  - Google says you're closed Fridays. Is that right?
  - Which email should customers use: gooddog@gooddogdaygrooming.com or gooddogdaygrooming@gmail.com? Your contact page shows one and links to the other. Email is off the mockup until you confirm.
  - Who's the owner, and would you like your name and story (the move from the store to the vans) on the page?
  - Viryan, Lauren, Calvin and Jackson are named in reviews. Are they still on the team, and can we feature them?
  - Your website lists bathing, ear cleaning, teeth brushing and de-shedding, but Google has no services list. Which services and prices should be listed? Adding them to your Google profile would help too.
  - Have you seen the Feb 2026 one-star Google review? It has no reply yet.
  - Do you have the logo as an SVG or large PNG file? We'd use it in the header and build the colors from it.
  - Can we use the van wrap artwork on the site?
