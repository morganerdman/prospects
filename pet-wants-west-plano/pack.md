# Prospect: Pet Wants West Plano

Status: BUILT
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/pet-wants-west-plano/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Pet Wants West Plano
- Google category: Pet groomer (secondary: Pet store, Pet supply store)
- Phone: (469) 214-2101
- City, State: Plano, TX
- Address: 1501 Preston Rd Sute 500, Plano, TX 75093 (as written on Google, including the "Sute" typo)
- GBP link: https://www.google.com/maps/search/?api=1&query=Pet%20Wants%20West%20Plano&query_place_id=ChIJIzHXnUUBqCIR6e6CaqKfzVU

## Hours (Google)
Mon-Wed 10 AM-6 PM, Thu 10 AM-2 PM, Fri closed, Sat 12-6 PM, Sun closed
(Google also lists separate "Pickup" hours: Mon 10 AM-5 PM, Tue-Fri 9 AM-5 PM, Sat 12-5 PM, Sun closed; and "Delivery" hours: Tue 4-8 PM, Thu 4-8 PM, Sat 12-6 PM, Mon/Wed/Fri/Sun closed. See Research notes: the website and Yelp show very different hours.)

## Reputation (Google)
- Rating: 4.9 from 79 Google reviews (75 five-star, 3 four-star, 1 one-star)

## Reviews (Google, up to 10, 5-star with text only)
1. "They did such a great job with my girls. I love their cuts !!!" - Ken H.
2. "Our baby boy Salem first time being groomed at Pet Wants and they did an amazing job. We will definitely be using them moving forward." - Cody S.
3. "I absolutely love this place! I know my husky winter is always in good hands when I take her here! Luis is AWESOME!! Wouldn't trust anyone else with my precious baby!! Thank you Pet Wants!!!" - Ruby G.
4. "We've been struggling to find the right groomer for our Lil guy. The cuts are either inconsistent, service is a struggle or he's completely traumatized. So we got a referral to check out Camille @ Pet Wants. The energy is great from the moment you arrive and are greeted by the owner/staff. Camille did an amazing job and our guy just felt so comfortable and relaxed. Definitely check them out!" - Deirdra K.
5. "I was so anxious to take my boys to a new groomer, but as soon as I walked in, Sharmeen made us feel at ease! Camille did the best job on our boys' grooms and they were the most relaxed upon pickup I've ever seen them. Grooming typically makes them very anxious and tired. We will definitely be back!" - Kara E.
6. "We can't say enough about this place. We moved to the area about a year ago and were so happy to find Sharmeen and her store. Pet Wants has the best food, chews and treats. Finding a good groomer has been a struggle, but Luis is THE BEST! They take such good care of our Remington!" - William D.
7. "We love this store! Not only do they offer super healthy dog food and treats they have amazing groomers. They dont kennel dogs and being a dog rescue they give us a nice discount for our rescue dogs. The owner and other team members are so kind in every way." - Dan S.
8. "Absolutely LOVELY PLACE! Took my sweet boy Milo, who is a Goldendoodle, in for grooming with Luis and just had the BEST experience!! Sharmeen was up front with her baby doggo too and we chatted and I felt extremely welcomed! I absolutely cannot wait to go back with Milo and my two new puppies" - Stephanie O.
9. "Extremely friendly and knowledgeable. They do both Dogs/Cats for grooming and keep them separate. They really care about our pets and keeping them happy while they are groomed. Plus, scratch made food/treats! Hoghly recommended." - Nathan M. (typo as written)
10. "First time grooming for my two pups. Great reception and wonderful service. Will be returning for grooming and nutritious food soon." - Beth L.

## Services
- Source: Google review tags (Google profile has no Services list; Yelp scrapers returned no "Services Offered" field)
- List: rescue dog, comfortable and relaxed pet, first time groomer, informative staff, awesome owner, welcoming atmosphere, healthy treats, walk-in, natural items, happy pets
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.
(Actual offerings, for reference: Google owner description says small-batch slow-cooked pet food with delivery, plus grooming "From haircuts and nail trimming to full grooming packages" that is "cage-free, stress-free". Website booking page lists Bath and Brush, "Pawlished" and Deluxe packages for dogs by weight, two cat packages, and add-ons such as nail trim/grind and mat removal. Website shop sells fresh/freeze-dried/frozen dog and cat food, treats, bones and chews, Spaw products, supplements, toys and supplies. Facebook lists Delivery, Contactless delivery, Online booking.)

## Website
https://petwantswestplano.com/ (listed on Google, Facebook and Yelp; http redirects to https; www serves 200). HAS SITE - live, modern, mobile-friendly franchise e-commerce site, but with content problems. Next.js storefront on the Franpos e-commerce/booking platform used by the Pet Wants franchise; footer "Copyright © 2026, Pet Wants Franchise System, LLC. All rights reserved. Each office is independently owned and operated. Powered by Franpos". Home HTML ~200 KB (~51 KB compressed), loads in under 1 s. Title "Pet Wants West Plano - Fresh Local Pet Food"; meta description "Fresh pet food and grooming for dogs and cats in West Plano, Texas." Header: address 1501 Preston Road Plano TX 75093, "Open today from" (hours filled in by script), (469) 214-2101, Sign in, Favorites, Cart; nav Shop, Brands, Classes, Grooming Services, Our Story, Food Calculator. Online shop with cart and checkout, store pickup, delivery and shipping; online ordering, booking and classes are enabled. Social links: facebook.com/petwantswestplano, instagram.com/petwantswestplano. Store hours in site data: Mon-Wed 10 AM-6 PM, Thu 9 AM-6 PM, Fri 10 AM-6 PM, Sat 12-6 PM, Sun 10 AM-6 PM. Delivery note on home page: "Delivery on Tues, Thurs, and Sat. Tues/ Thursdays 10 to 6 pm and Saturday 11 to 5 pm." Pages: Home, Our Story (/page/about-us), Grooming (/203450/page/grooming), Booking (/booking), Classes, Contact Us (form), shop categories. "Grooming Services" in the nav goes to /booking, which shows booking instructions with the current West Plano grooming menu and prices, then Service / Provider / Pet / Date and time steps.
Weaknesses: (1) The separate Grooming page (/203450/page/grooming and /page/grooming) is leftover copy from another franchise: "New pricing in affect January 2025" (typo), "Pet Wants Grooming provides the same customized service ... as you're used to with our food in Naperville, Illinois", "Call or stop in today to meet our groomers and receive a quote on your pet's visit to Pet Wants Naperville", and a "Pet Wants Plus Grooming Spa Menu" priced by breed size that differs from the West Plano menu on the booking page. It is not linked from the visible nav but is indexed by search engines. (2) Hours on the site conflict with Google (see Research notes). (3) /terms-conditions (the footer "Terms and Conditions" link target) returns HTTP 404. (4) robots.txt points to /sitemap.xml, which returns 404. (5) "Food Calculator" nav item is a script-driven element with no link in the HTML; not verified in a browser. (6) Brand data for "A Pup Above" contains "Braden Daniels / Area Manager / 5187290545" (a New York area code), apparently misplaced vendor text. (7) The site is food-first: title and branding emphasize pet food, and grooming is reached through the booking flow rather than a dedicated grooming landing page with photos/reviews.

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/petwantswestplano/ (linked from the website and Yelp)
- Page name: Pet Wants West Plano
- Category: Pet Store
- Description: Small-batch, slow-cooked pet food delivered to your door 🚚📦. Fast & easy online checkout 🛒.
- Phone: (469) 214-2101
- Address: MISSING (no address returned)
- Rating text: 100% recommend (5 reviews)
- Logo source: fb-logo-source.jpg (200px) - Pet Wants "Fresh Local Delivered" round logo
- Cover photo: fb-cover.jpg (960px) - brown and white spaniel-type dog sitting in grass
- Other: email sjilla@petwants.com, website https://petwantswestplano.com/, 509 followers, 368 following, services listed: Delivery, Contactless delivery, Online booking. No hours returned. Recent posts: none returned by the scraper.

## Yelp business (from Yelp scrapers)
- Page link: https://www.yelp.com/biz/pet-wants-plano (listed as "Pet Wants"; phone, website, Facebook and coordinates match)
- Rating: 4.2 from 5 Yelp reviews (4 five-star, 1 one-star); 1 more review is "not recommended" (4-star, by "Sharmeen J.")
- Categories: Pet Stores, Pet Groomers (pro100chok also lists parent categories Pets, Pet Services)
- Phone: (469) 214-2101
- Hours: Mon-Wed 10:00 AM-6:00 PM, Thu 9:00 AM-6:00 PM, Fri 10:00 AM-6:00 PM, Sat 10:00 AM-6:00 PM, Sun 10:00 AM-6:00 PM
- Services Offered: MISSING (not returned by the Yelp scrapers)
- Specialties: It's simple. Freshness is the key to good nutrition. We provide our proprietary pet food formula that has been carefully developed over the years and deliver to your home to ensure freshness. Your pets will appreciate a healthy, complete and balanced pet food made from fresh, all-natural ingredients. Since our food is slow-cooked to lock in nutrients and is made in frequent, small batches, we deliver the fresh and highly nutritional food to our customers within weeks, not months, of being made. Our customers appreciate the convenience of our auto-delivery system that they can modify prior to each delivery. This ensures that the best possible food is delivered when they need and only how much they need - delivered right to their door - for the same price as most premium commercial pet foods. (franchise boilerplate text)
- History: MISSING
- Established in: MISSING
- Owner: Sharmeen J., Business Owner. Bio: "Hello, I am the owner of Pet Wants West Plano. The picture is of my best furry friend Luka. Luka was the inspiration behind starting this business. I wanted to bring a one stop shop for all things related to pet nutrition, wellness and education to Plano. My family and I are long time Plano residents. We are excited to open our store in April and would love for you and your fur babies to come say hi." Google reviews give the full name Sharmeen Jilla.
- Service area: MISSING (none listed; Yelp shows no street address, only "Plano, TX 75093")
- Search appearances: 930 (pitch notes only, never on the page); Yelp search category "Pet Stores", radius 15
- Related search tags: MISSING (pitch notes only); Yelp "people also searched" terms are generic (Feed Store, Dog Training Classes, Cat Grooming, Dog Nail Trim, Raw Dog Food, ...)
- Amenities / attributes: Women-owned, Offers military discount, Open to All. Google attributes: Identifies as Asian-owned, Identifies as women-owned, Onsite services, Wheelchair accessible entrance/parking lot/restroom, Gender-neutral restroom, LGBTQ+ friendly, Transgender safespace, Credit/debit cards, Free parking lot, Free street parking.
- Menu / pricing: MISSING on Yelp. Website booking instructions (West Plano): Bath and Brush starting at Small (up to 29 lbs) $45, Medium (30-59 lbs) $55, Large (60-79 lbs) $65, XL (80 lbs+) $75; "Pawlished" Package Small $60, Medium $75, Large $90, XL $110; Deluxe Package Small $75, Medium $90, Large $110, XL $130 (+$10 per 10 lbs above 80 lbs); cat packages Feline Refresh $65, Feline Pawlish $75; add-ons listed without prices (mat removal, face/feet/sanitary package, nail trim, nail trim and grind). "Final pricing depends on your pet's coat condition and temperament." The orphaned Grooming page shows different Naperville pricing.

## Reviews (Yelp, up to 10, 5-star with text only)
1. "Love Pet Wants! They are such a vital part of our community. Thank you for taking care of my pet needs... from food, to grooming, to toys and other must haves..." - RoseAnn J.
2. "Their pet food has made a huge difference in my dogs' coats. Much healthier and shiny. My 14 year old dog also has a spring in his step. Owner is great and very helpful with product choices." - Lina K.
3. "Sharmeen, the owner, is the sweetest most personable woman you'll ever meet. Not only is she knowledgeable and incredibly well versed in all things doggos, she will make you feel like family. The dog food they make is fresh and very convenient and my dog loves it. Also her dog greets at the front and is so sweet. Go for grooming too! She has everything you need!" - Cat L.
4. "Pet Wants West Plano is a standout in the world of pet food, offering fresh pet food made with high- quality ingredients. Their delivery service is fast, reliable, and convenient! Sharmeen is always available to discuss products and services for your furry friend!" - Kecia C.

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- 01-goldendoodle-freshly-groomed-on-grooming-table.jpg - 1816px wide
- 02-gray-schnauzer-mix-groomed-on-grooming-table.jpg - 2000px wide
- 03-cream-doodle-sitting-on-rug.jpg - 2000px wide
- 04-apricot-doodle-sitting-in-store.jpg - 2000px wide
- 05-cream-doodle-standing-in-store.jpg - 2000px wide
- 06-brown-doodle-on-grooming-table-with-trimmed-fur.jpg - 2000px wide
- 07-white-fluffy-dog-freshly-groomed.jpg - 2000px wide
- 08-white-and-brown-doodle-with-red-collar.jpg - 2000px wide

Facebook (fb-photos/, up to 20):
- 01-beagle-puppy-lying-next-to-pet-wants-bag.jpg - 1080px wide
- 02-dog-lying-on-rug-beside-pet-wants-bag.jpg - 1080px wide
(fb-logo-source.jpg - 200px wide; fb-cover.jpg - 960px wide)

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- 01-merle-dog-with-bully-stick.jpg - 1000px wide
- 02-great-dane-looking-up-for-treat.jpg - 750px wide
- 03-gray-poodle-sitting-by-green-wall.jpg - 750px wide
- 04-tan-dog-looking-up-at-treat.jpg - 750px wide
- 05-gray-poodle-lying-on-couch.jpg - 727px wide
- 06-poodle-in-store-entryway.jpg - 750px wide
- 07-black-and-white-cat-in-store.jpg - 932px wide
- 08-black-and-white-cat-with-treat-bag.jpg - 750px wide
- 09-small-dog-on-wood-floor.jpg - 563px wide
- 10-doodle-being-held-after-groom.jpg - 772px wide

## Research notes
- Business type / category: Pet Wants West Plano is a franchise pet food and supply store (Pet Wants Franchise System, LLC; "Each office is independently owned and operated") that also runs an in-store grooming salon for dogs and cats. Queue niche says "Dog groomer" and Google's primary category is "Pet groomer", but the brand, website title ("Fresh Local Pet Food"), Facebook category ("Pet Store"), Yelp categories ("Pet Stores" first) and most reviews are food/retail focused. Secondary Google categories: Pet store, Pet supply store. It is a storefront at 1501 Preston Rd, not mobile grooming (site setting enableOnlineMobileGrooming = false). Grooming is real and active: many recent Google reviews praise groomers Luis, Camille and (earlier) Madison, and the site has online grooming booking.
- Owner: Sharmeen (Yelp "Sharmeen J., Business Owner"; Google reviews "Sharmeen Jilla"; store admin email and Facebook email sjilla@petwants.com). Our Story page: started her Standard Poodle Luka on Pet Wants food, left a corporate healthcare career to open the store; married 22 years, raised two boys in Plano; mentions grooming rescues, hosting local events and donating to fundraisers. Yelp owner bio says the store would open "in April"; a Google review mentions her "grand opening event" (Oct 2024), and the earliest Google reviews are from March 2024. Google: Asian-owned and women-owned; Yelp: Women-owned.
- Team named in reviews: groomers Luis, Camille (owner reply spells "Camile"), Madison (2024-2025); "Shelly" thanked in one review.
- Address: Google "1501 Preston Rd Sute 500" (typo "Sute", suite 500). Website "1501 Preston Road, Plano, TX 75093" (no suite). Yelp shows only "Plano, TX 75093" (no street address). Facebook returned no address. Same location by coordinates.
- Phone: (469) 214-2101 on Google, website, Facebook and Yelp. Consistent.
- Hours conflicts (major): Google main hours Mon-Wed 10 AM-6 PM, Thu 10 AM-2 PM, Fri closed, Sat 12-6 PM, Sun closed. Website store data Mon-Wed 10 AM-6 PM, Thu 9 AM-6 PM, Fri 10 AM-6 PM, Sat 12-6 PM, Sun 10 AM-6 PM. Yelp Mon-Wed 10 AM-6 PM, Thu 9 AM-6 PM, Fri 10 AM-6 PM, Sat 10 AM-6 PM, Sun 10 AM-6 PM (Yelp differs from the website only on Saturday opening). Google's Friday and Sunday closures and short Thursday may be outdated or temporary hours. Kept Google hours in the Hours section; confirm current hours with the owner. Delivery windows also differ: website "Tues/Thursdays 10 to 6 pm and Saturday 11 to 5 pm" vs Google Delivery "Tue 4-8 PM, Thu 4-8 PM, Sat 12-6 PM".
- Reviews: Google owner replied to 76 of 79 reviews; newest Google review Dec 5, 2026. Serious complaint: the only 1-star Google review (Aug 2026) alleges a dog developed a serious spinal injury after grooming and disputes the owner's account; the owner replied. Not used anywhere. A 4-star Google review (Nov 2026) is a mild complaint about choppy/unblended grooming; owner replied asking customers to raise issues before leaving. Several 5-star Google reviews are rating-only with no text. Yelp: no owner replies on the 4 five-star reviews; the 1-star Yelp review was not returned (only 5-star requested). One Yelp review is "not recommended": 4 stars by "Sharmeen J." (likely the owner reviewing her own business).
- Website assessment: modern franchise platform with online shop and online grooming booking, so not an outdated site, but it has franchise leftovers (Naperville grooming page with "affect" typo and different prices), 404 on /terms-conditions and /sitemap.xml, and hours that disagree with Google. Pitch angle is fixing content/consistency and giving grooming its own strong presence, not a brand-new site; franchise branding rules may limit what the franchisee can change.
- Facebook: page name, phone, email and website match. 40 photos returned; almost all are corporate Pet Wants marketing graphics, holiday text cards or product shots. Only 2 usable photos without heavy text kept. Profile picture is only 200x200 as served.
- Yelp: listed as "Pet Wants" (not "Pet Wants West Plano"); matched by phone, website, Facebook link and map coordinates. 33 photos returned; kept 10 pet photos, skipped product/logo/sign shots, storefront and event tent photos, flyers and tiny logo images.
- Photos: Google returned 100 image URLs (imagesCount 110); many are store shelves, product displays, events with people, the storefront/logo sign, dental close-ups and flyers. 8 groomed-dog photos kept.
- Missing: Facebook address, hours, recent posts; Yelp street address, Services Offered, History, Established year, service area, related search tags; Google Services list.

---

# PART 2: DESIGN (filled by designer, leave blank during research)

## Brand
- Status of brand: default (H1 B1 C1)
- Header font in use: Patua One 400 (its only weight; headline, headings, wordmark, stats, FAQ questions, cities), tracking -0.005em, sized at 0.92x the template scale because it runs wide
- Body font in use: Kantumruy Pro 400, 500, 600 (1rem, line height 1.55)
- Colors in use: primary #46351F (stamp-ink brown), accent #55651A (olive, from the logo ring), hero panel #CDB083 (kraft paper), tint #F4EDE1. Source: palette C1
- Corner radius: 10px (cards and review cards 15px, hero photo 20px)
- Logo: none, use wordmark ("Pet Wants" in the header font with "West Plano" under it in the body font). manual/ is empty; fb-logo-source.jpg was only a color reference and is not on the page.

## Style options (Morgan picks one of each on the review page)
- H1: Patua One 400 | A chunky, friendly slab like the lettering stamped on a Pet Wants food bag: warm and sturdy, and easy to read on a phone.   H2: Antonio 700/600 | Tall, narrow letters like the shelf tags and signs in a fresh-food market: crisp and current, and long headings fit on one line.   H3: Libre Bodoni 700/600 | A polished high-contrast serif with a boutique feel, for leaning into the grooming salon side of the shop.
- B1: Kantumruy Pro 400/500/600 | Open, rounded and plain-spoken: clear for prices, hours and delivery days, and quiet enough to let the heading font lead.   B2: Varta 400/500/600 | A compact humanist sans with a slightly hand-cut feel; fits more on a line and pairs well with the narrow Antonio.   B3: Ibarra Real Nova 400/500/600 | A warm book serif that reads like a note from the owner; the homiest of the three, best with Patua One or Libre Bodoni.
- C1 Kraft bag: primary #46351F (text on it #FFFFFF), accent #55651A (text on it #FFFFFF), hero panel #CDB083 (text on it #2F2314), heading #3A2B1A, text #3B3026, muted #67574A, page #FFFFFF, tint #F4EDE1, line #E2D5C0, overlay transparent | The kraft paper bag and the brown and olive stamp of the Pet Wants logo, so the page looks like the bags customers carry home. Earthy and natural, which suits fresh, slow-cooked food.
- C2 Green wall: primary #173826 (text on it #FFFFFF), accent #2E6A21 (text on it #FFFFFF), hero panel #AFD25A (text on it #14301C), heading #173826, text #233229, muted #4D5E52, page #FFFFFF, tint #F0F6E2, line #D5E4BC, overlay transparent | The lime green walls in the store and grooming room (they show up behind the dogs in the photos), with deep forest green. Bright, fresh and grocery-market.
- C3 Salon pink: primary #2E1B33 (text on it #FFFFFF), accent #B32D5E (text on it #FFFFFF), hero panel #F5DCE3 (text on it #2E1B33), heading #2E1B33, text #3A2E3C, muted #66566A, page #FFFFFF, tint #FBF0F3, line #EED6DE, overlay transparent | Blush and raspberry like the pink grooming loops in their photos, with a deep plum for text. Soft and boutique, it puts the grooming salon first.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md, checked numerically (lowest: C1 muted on tint 5.94; on-accent/accent 6.44 / 6.56 / 6.08; hero text on the hero panel 7.39 / 8.30 / 12.29). Hero text sits on a solid hero panel (new `--color-hero`, filled in every palette), never on the photo, so the overlay is transparent in all three.
- Each heading option also sets `--heading-scale` (Patua One 0.92, Antonio 1.12, Libre Bodoni 1) and each body option sets `--size-body` and `--leading-body`, so every combo looks evenly sized.
- Fonts were checked against every other pack and this run's shared claims list: none of the six is used by any other business. All six verified on npm under @fontsource/.

## Hero
- Headline: Fresh pet food and grooming in West Plano
- Subhead: Small-batch, slow-cooked food, healthy treats and cage-free grooming for dogs and cats, from a women-owned shop on Preston Rd.
- Hero image: web/hero-groomed-goldendoodle.jpg (from photos/01-goldendoodle-freshly-groomed-on-grooming-table.jpg, 1816px, cropped 4:5 to the dog, saved at 1080px). Composition: a kraft-paper colored panel (palette hero color with a faint paper grain) holds the copy; the photo sits beside it on tablet and desktop and below the copy on phones. The bottom edge of the panel is pinked like the cut top of a paper food bag.

## Page content
- Service areas: Plano, Dallas, Addison, Carrollton (no Yelp service area: home city plus the nearest neighbors to 1501 Preston Rd in southwest Plano; confirm)
- Testimonials on page (1 to 2): "We can't say enough about this place. We moved to the area about a year ago and were so happy to find Sharmeen and her store. Pet Wants has the best food, chews and treats. Finding a good groomer has been a struggle, but Luis is THE BEST! They take such good care of our Remington!" - William D. (Google). "I was so anxious to take my boys to a new groomer, but as soon as I walked in, Sharmeen made us feel at ease! Camille did the best job on our boys' grooms and they were the most relaxed upon pickup I've ever seen them. Grooming typically makes them very anxious and tired. We will definitely be back!" - Kara E. (Google).

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: Pet Wants West Plano
- License line: MISSING
- Email: sjilla@petwants.com (Facebook page email; Google lists none)
- Thumbtack: none found
- Trust stat 1: 4.9 | from 79 Google reviews
- Trust stat 2: MISSING (no Yelp "Established in")
- Trust stat 3: MISSING (Yelp rating is 4.2, under the 4.5 cutoff)

Written by designer:
- Page title: Fresh Pet Food & Grooming in Plano, TX | Pet Wants West Plano
- Page description: Small-batch pet food, healthy treats and cage-free dog and cat grooming at 1501 Preston Rd in Plano, TX. Call (469) 214-2101.
- Services heading: Food, treats and grooming | for dogs and cats
- Service blurbs: 1. Healthy treats: Chews, bones and scratch-made treats for dogs and cats. 2. Natural pet food: Small-batch, slow-cooked food made from fresh, all-natural ingredients, delivered to your door. 3. Dog & cat grooming: Haircuts, nail trims and full grooming packages, all cage-free. 4. Pet supplies: Toys and everyday must-haves, plus help choosing the right food. (Cards follow the source order: the two Google review tags that name an offering, "healthy treats" and "natural items", then the Google categories "Pet groomer" and "Pet supply store"/"Pet store". The other tags (rescue dog, comfortable and relaxed pet, first time groomer, informative staff, awesome owner, welcoming atmosphere, walk-in, happy pets) describe the experience, not a service, so they don't get cards. Blurb facts: Google reviews ("best food, chews and treats", "scratch made food/treats"), the Google owner description (small-batch, slow-cooked food with delivery; haircuts, nail trimming, full grooming packages; cage-free), Yelp specialties (fresh, all-natural ingredients), Google review 9 (dogs and cats), Yelp reviews RoseAnn J. ("toys and other must haves") and Lina K. ("very helpful with product choices").)
- About heading: Inspired by Luka
- About body: Pet Wants West Plano is owner Sharmeen’s one-stop shop for pet nutrition, wellness and education. Her best furry friend, Luka, was the inspiration, and her family has lived in Plano for years. Stop in for small-batch, slow-cooked food and healthy treats, or book a cage-free groom for your dog or cat. (Yelp owner bio, Google owner description; about eyebrow "Women-owned, by a Plano family" from the Google women-owned attribute and the Yelp bio. Franchise boilerplate from Yelp specialties and the website's Our Story details left off.)
- Footer tagline: Fresh food, healthy treats and cage-free grooming for dogs and cats in West Plano.
- FAQ 1: What are your hours? | Monday to Wednesday, 10 AM to 6 PM. Thursday, 10 AM to 2 PM. Saturday, 12 to 6 PM. Closed Friday and Sunday.
- FAQ 2: Do you groom cats? | Yes. We groom both dogs and cats, and we keep them separate.
- FAQ 3: Do you deliver? | Yes. We deliver fresh food to your door on Tuesdays, Thursdays and Saturdays.
- FAQ 4: Do you offer a military discount? | Yes, we offer a military discount.
- FAQ sources: 1. Google main hours (Google wins the hours conflict with the website and Yelp). 2. Google review 9 (Nathan M.), backed by the cat packages on the booking page. 3. Google owner description and Google Delivery hours (Tue, Thu, Sat; the website agrees on the days). Delivery time windows left off because Google and the website disagree. 4. Yelp amenity "Offers military discount".
- Hours on page: Sun Closed, Mon-Wed 10 AM–6 PM, Thu 10 AM–2 PM, Fri Closed, Sat 12–6 PM (Google main hours).
- Address on page: 1501 Preston Rd, Suite 500, Plano, TX 75093 (Google's address with its "Sute" typo corrected).
- Links on page: Google profile (footer icon and "Leave Us A Review"), Facebook, Yelp.

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/service-treats-senior-dog.jpg (yelp-photos/04, 750px, card only) | A gray-muzzled fawn dog gently taking a treat from a hand 2. web/service-food-cat.jpg (yelp-photos/07, 932px, card only) | A black and white cat eyeing a few pieces of food next to a Pet Wants fresh pet food card 3. web/service-grooming-doodle-on-table.jpg (photos/06) | A curly doodle sitting on the grooming table in a pile of freshly trimmed fur 4. web/service-supplies-doodle-at-counter.jpg (yelp-photos/03, 750px, card only) | A brown curly doodle with its paws up on the store counter beside a bag of food and the lime green wall
- About: web/about-doodle-in-store.jpg (photos/04, cropped to leave out a customer's legs) | A curly red doodle on a pink leash sitting in the store, with bags of pet food on the shelves behind
- Gallery, up to 6: web/gallery-1-dark-dog-on-table.jpg (photos/02), web/gallery-2-white-doodle-green-wall.jpg (photos/07), web/gallery-3-parti-doodle-on-couch.jpg (photos/08), web/gallery-4-cream-doodle-on-rug.jpg (photos/03), web/gallery-5-gray-doodle-with-chew.jpg (yelp-05), web/gallery-6-senior-dog-and-treat.jpg (yelp-02) | Dogs who come to Pet Wants West Plano for food and grooming
- Hero image description: A freshly groomed apricot goldendoodle sitting on the grooming table in the Pet Wants salon
- Photo notes (contents checked by eye): fb-photos/01 "beagle puppy" is really a gray-muzzled brown lab-type dog chewing a bully stick on a deck; both fb-photos are polished franchise marketing shots with a Pet Wants bag, so they were left off in favor of real customer and store photos. photos/05 "in store" is really a kitchen at home (same jute rug and likely the same dog as photos/03). photos/08 "red collar" is a blue collar with a pink tag. photos/02 "gray schnauzer mix" reads as a dark brown or black doodle-type dog. yelp-07 was cropped so a framed family photo of a child on the counter is not on the page. fb-cover.jpg (960px stock-style spaniel) not used.

## Pitch notes (not on the page)
- What their web presence is missing: They have a modern franchise store (online shop and grooming booking), but grooming is buried: the nav's "Grooming Services" goes straight into the booking flow, and the only grooming page is leftover copy from Pet Wants Naperville, Illinois ("New pricing in affect January 2025", "Pet Wants Naperville", a different price menu) that search engines still index. The site title and branding are food-only, and none of their 79 Google reviews at 4.9 or their groomers (Luis, Camille) appear anywhere. Store hours on the website (open Fri and Sun, Thu until 6) don't match Google (closed Fri and Sun, Thu until 2), and Yelp has a third set; delivery windows also disagree. /terms-conditions and /sitemap.xml return 404. A franchise vendor's New York phone number shows up in the brand data.
- Hook to open with: "Sharmeen, you have 79 Google reviews at 4.9, many of them naming Luis and Camille, but the grooming page on your website still talks about Pet Wants Naperville, Illinois, and it's still indexed by search engines. Here's a West Plano page that puts your groomers, your food and your reviews up front."
- Questions to ask in person:
  - Which hours are right? Google says closed Friday and Sunday and Thursday until 2 PM; the website and Yelp say open seven days. Are Google's hours temporary?
  - Which delivery window is current: Tue/Thu 4-8 PM and Sat 12-6 PM (Google) or Tue/Thu 10-6 and Sat 11-5 (website)?
  - Yelp lists you as "Pet Wants" with no street address, and Google spells the suite "Sute 500". Want help fixing both?
  - What can a franchisee change on the website? Would the franchise allow a separate grooming page or landing site for West Plano?
  - Confirm service areas: the mockup lists Plano, Dallas, Addison and Carrollton. Where do you deliver?
  - Is sjilla@petwants.com the email customers should use, or is there a store address?
  - Do you offer a rescue discount (a Google reviewer from a dog rescue mentions one)? Could it go on the page?
  - Can we use a photo of Luka for the about section?
  - Do you have the logo as an SVG or large PNG, and are there franchise brand rules for colors and fonts?
  - Is there a photo of the grooming room or the storefront you like? Most of the usable photos online are customers' dogs at home.
  - Pitch caution: the only 1-star Google review (Aug 2026) alleges a spinal injury after grooming, and a Nov 2026 4-star mentions a choppy cut; both have owner replies. Not used on the page. One "not recommended" Yelp review appears to be the owner reviewing her own store.
