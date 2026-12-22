# Prospect: Doggie's Wonderland

Status: BUILT
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/doggies-wonderland-plano/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Doggie's Wonderland
- Google category: Dog day care center (also listed: Pet boarding service, Pet groomer)
- Phone: (972) 954-1551
- City, State: Plano, TX
- Address: 460 Independence Pkwy, Plano, TX 75075
- GBP link: https://www.google.com/maps/search/?api=1&query=Doggie's%20Wonderland&query_place_id=ChIJDSuRx9wYTIYRV0OZTP5z5m4

## Hours (Google)
Mon-Wed 7 AM-7 PM, Thu 7-11 AM, Fri closed, Sat-Sun 9 AM-5 PM (as returned on 2026-12-21; the Thursday/Friday entries look like holiday hours, see Research notes. Website and Yelp list Mon-Fri 7 AM-7 PM, Sat-Sun 9 AM-5 PM.)

## Reputation (Google)
- Rating: 4.6 from 334 Google reviews

## Reviews (Google, up to 10, 5-star with text only)
1. "I took our pup Jordan here for the first time for grooming and they did a wonderful job. I definitely will be back." - Pervez V.
2. "Our reliable go to for when we need to board our dog. The dog gets to roam around and play/socialize with the other dogs during day. At night, the dog is crated." - Paul M.
3. "Tina and the team were more than hospitable. They were simply outstanding in the handling of our 2 Great Danes." - Engleburg T.
4. "I absolutely love this place and so does my dog. I love the fact that they have a big outdoor space where they spent most of the time. I left my dog for a week and he seemed very happy. I absolutely recommend it!" - Francesca A.
5. "Our dog has grown up at Doggie's Wonderland(DW) over the last 2 1/2 years. We tried other places but DW just does it better. The dogs don't ever get isolated except for feeding and so that staff can clean at the end of the day which is very important to us and our dog's social well being. There's never been an issue or fight with other dogs. They have cool events like a bubble foam rave party and take pictures of the dogs for you if you want your dog to participate for a small fee. The staff are always warm and welcome. Picking up our dog is very efficient compared to other facilities and the wait is never very long. Can't say enough good things about DW!" - Kevin E.
6. "Great staff and facility!" - Rob D.
7. "Cooper and Timmy had such fun. They are now sounds asleep on the couch." - Amelia L.
8. "Took my dog Theo in for the "spa treatment" grooming option. Folks were friendly at drop off, and he was ready to come home after about two hours. He looks great, and seems to have had a good time. The pricing aligns with other groomers in the area as well, so relatively reasonable. I would definitely recommend and will most likely book future grooming." - Luis O.
9. "I can’t recommend Doggie’s Wonderland enough! Our dog Koda attended their boarding and training program with Damian, and the experience has been incredible from start to finish. Not only did Koda learn his basic commands, but he also gained confidence and learned how to properly socialize with other dogs—something that has made such a difference in his behavior and overall happiness. We now take him to their daycare twice a week, and he absolutely loves going. It’s clear that the staff truly care about the dogs, and it gives us peace of mind knowing he’s in such a positive, safe, and fun environment. If you’re looking for a place that genuinely invests in your dog’s growth and well-being, this is it!" - Tracy L.
10. "We love doggie wonderland, the boys are so excited when we pull up to the door! Then I love it going home totally exhausted. Favorite place for Brutus and Durango" - Valerie F.

## Services
- Source: Google review tags (Google profile has no Services list; Yelp has no Services Offered section)
- List: dog socialization, outdoor area, indoor area, live cam / camera access
- Website services for context (not the listed source): open-play cage-free dog daycare (half day / full day, prepaid packages), cage-free overnight boarding in private suites, dog grooming (Bath & Brush / Bath & Blow-out, Full Service Groom, doodle/poodle pricing, add-ons such as Furminator deshedding, nail clip & Dremel, toothbrushing, ear cleaning), positive reward-based dog training with AKC Canine Good Citizen testing on site, Pack Memberships (Bronze $25, Silver $50, Gold $99 per month per dog), live cams.

## Website
https://www.doggieswonderland.com/ (Google lists http://www.doggieswonderland.com/; www redirects to https://doggieswonderland.com/). Current WordPress + Divi site on GoDaddy hosting (pages updated Jul-Aug 2026), mobile viewport present, served through Cloudflare, real 404 page. Not broken, but has pitchable gaps (below).
Weaknesses of current site:
- No photo in the desktop hero: the hero is a plain dark-blue block with the headline and a "Get Started" button. The dog photo under it (a German Shepherd in a foam pit) is hidden on screens 981px and wider, so desktop visitors see no dogs until the review widget.
- Mobile hides the copy: on phones (767px and narrower) the hero intro paragraph and all four service descriptions are hidden by CSS, leaving only icons, headings and "More Info" buttons. The viewport tag also sets maximum-scale=1.0, user-scalable=0, which blocks pinch-zoom.
- Daycare-first, grooming buried: the H1 and title lead with daycare/boarding ("Award Winning Dog Daycare, Boarding, & Grooming"); grooming is the fourth service card and there are no groomed-dog before/after photos on the home page.
- Booking friction: "Get Started" and "Book Now" go to a /book/ page that only offers four off-site Gingr portal links (new client / returning login, for Plano and for Corinth). Grooming is "by appointment only" and requires setting up a Gingr profile.
- Leftover old pages are still public and indexable: /register/ shows the placeholder text "FORM GOES HERE"; /plano/ is an old Plano page that lists a different phone number, (972) 881-1905; /reviews/ only has two links ("Corinth Reviews", "Plano Reviews"); /login/ is an old 2021 login page.
- Live Cams in the main menu are password-protected: both /live-cam/plano/ and /live-cam/corinth/ show "To view this protected post, enter the password below", with no explanation of how clients get the password.
- No About page (/about/ and /about-us/ return 404), so the history (opened in Plano in 2005, per Yelp) and the Fear Free / Best in DFW claims have no page behind them.
- Phone numbers in the footer are plain text, not tap-to-call links.
- Small errors: two different meta description tags on the home page; 8 of 11 home-page images have empty alt text; the embedded Google review widget says "Based on 206 reviews" while Google shows 334, and one embedded review has the typo "Tge staff"; the Pack Membership page says "Complimentary Bithday / Gotchya Day Celebration"; the 404 page shows a blog-style sidebar ("Recent Comments", "Archives", "Categories: No categories") although the site has no blog.
- Page weight: home page HTML is about 210 KB with 14 stylesheets and 30 script tags, including the Google AdSense script (the ad slot was unfilled/hidden on load).

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/doggieswonderland
- Page name: Doggie's Wonderland (Google's Facebook profile data shows "Doggie's Wonderland | Plano TX")
- Category: Dog Day Care Center
- Description: Where Dog Dreams Come True! Daycare • Grooming • Boarding. Cage-free play, loving staff, and cozy stays. 📍 DFW | 🌐...
- Phone: (972) 954-1551
- Address: 460 Independence Pkwy, Plano, TX, United States, 75075
- Rating text: 76% recommend (50 reviews)
- Logo source: fb-logo-source.jpg (1080px)
- Cover photo: fb-cover.jpg (1536px)

## Yelp business (from Yelp scrapers)
- Page link: https://www.yelp.com/biz/doggies-wonderland-plano
- Rating: 3.2 from 93 Yelp reviews
- Categories: Pet Sitting, Pet Groomers (parent categories: Pets, Pet Services)
- Phone: (972) 881-1905
- Hours: Mon-Fri 7:00 AM-7:00 PM, Sat 9:00 AM-5:00 PM, Sun 9:00 AM-10:00 AM and 4:00 PM-5:00 PM
- Services Offered: MISSING (not returned by either Yelp scraper)
- Specialties: Open-Play Doggie Daycare Facility. We believe dogs like to play and socialize with other dogs in large open spaces - not on a leash or locked in the kennel. At Doggie's Wonderland we have an open-play and kennel-free atmosphere. All dogs boarding at Doggie's Wonderland, other than feeding and sleeping time, can access our indoor facilities and outdoor playground at their own will. Dogs are group animals just like us, at Doggie's Wonderland, they will benefit from the stimulation of interaction and socialization with other dogs and humans throughout the day. By strengthening the human & animal bond, dogs enjoy longer, happier lives.
- History: We opened up our first location in Plano in 2005. We've been committed to healthier and happier dogs through open-play and kennel-free daycare and boarding ever since. In 2008 we expanded and opened our second location in Coppell. Now in 2013 we are expanding again by building a new facility for our Plano location.
- Established in: 2005
- Owner: Davidlee C., listed on Yelp as Manager ("With almost 10 years in the industry David, was the perfect fit..."); the website footer says "Designed by Davidlee Clay".
- Service area: MISSING
- Search appearances: 577 (pitch notes only, never on the page)
- Related search tags: Animal Shelters, Doggie Day Care, Dog Nail Clipping, Dog Boarding, Cat Boarding, Golden Retriever Breeders, Dog Daycare, Dog Grooming School, Dog Kennel, Free Or Low-cost Vet Clinics, Dog Hotel, Dog Nail Trim, Bird Boarding, Walk In Vet, Animals, Mobile Vet, Dog Treats, Maltese Breeders, Emergency Vet, Affordable Dog Teeth Cleaning, Cheap Dog Grooming, Dog Swimming Pool, Pit Bull Rescue, Dog Adoption (pitch notes only)
- Amenities / attributes: MISSING (none returned)
- Menu / pricing: MISSING on Yelp (website publishes prices: Bath & Blow-out from $25-$65 by weight; Full Service Grooming from $65+ ($85+ poodles/doodles) up to $105+ ($125+); daycare half day $28 / full day $38; boarding $65/night for 1 pup)

## Reviews (Yelp, up to 10, 5-star with text only)
1. "Jacob is a wonderful groomer and always makes my pup feel like she's at home. always looks good, smells good. And another thing always call me when she's done so she don't have to wait in the kennel. love Doggies wonderland" - Camilo R.
2. "We LOVE Doggie's Wonderland and would recommend it to everyone with a dog. Our rescue dog is extremely active and hyper and needs more exercise that any other dog we've ever had. We bring her to Doggie's Wonderland a couple of times a week and she runs and plays with the other dogs and is almost exhausted when she comes home, which is exactly what she needs. We have taken a few trips since we've had her and we board her at Doggie's Wonderland, they are great with her and great with all the other dogs I've seen there. Highly recommend, we are so thankful that we found them! (Our dog is happy to get out of the car when we drop her off, which says a lot)" - Robin M.
3. "We take our pup here everyday for daycare and she absolutely loves it - especially their large play yard! The staff is caring and welcoming, and management is quick to respond to inquiries. I definitely recommend." - Matt C.
4. "Piper always seems to have fun when she stays, and comes home with bath and pedi! We'll be back in January!" - Bruce R.
5. "I love this place. My Teddy is a handful and they always do a great job. Thank you for all that you do." - Constance D.
6. "Our dog, Murphy, is excited when we pull up to Doggies Wonderland and tired and happy when we pick him up at the end of the day. The staff are so caring and helpful. Highly recommend!" - Lisa C.
7. "The staff is great with our pups! very experienced and knowleadble of how to take of dogs and their different personalities. Very caring too! My favorite thing is that this place has shaded outdoor areas where doggies can run and play." - Lupe P.
8. "Doggie's Wonderland is an awesome place for daycare and boarding. Our loves going and playing with the other dogs. The staff is very friendly and helpful." - Terri F.
9. "Our dog is so excited in the morning to go to day care, and she is so happy when she is there. The staff is great and the services they provide are terrific. They just give off good vibes that show they really care about your dog." - Angel R.
10. "Y'all did a good job on my Maltese - He looks great for Christmas! Thanks...we will be back" - Nancy R.

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- google-01.jpg - 2000px wide (cavalier and small black dog indoors)
- google-02.jpg - 1744px wide (two small fluffy dogs and a poodle-mix in a yellow play structure)
- google-03.jpg - 1440px wide (two doodles outdoors)
- google-04.jpg - 2000px wide (black dog with bow tie on a blue mat)
- google-05.jpg - 1536px wide (white dog with blue bandana lying indoors)
- google-06.jpg - 2000px wide (small white fluffy dog on turf)
- google-07.jpg - 1440px wide (gray-and-white doodle with bandana on turf)
- google-08.jpg - 2000px wide (group of dogs in the play yard)

Facebook (fb-photos/, up to 20):
- fb-01.jpg - 2000px wide
- fb-02.jpg - 2000px wide
- fb-03.jpg - 1200px wide
- fb-04.jpg - 1536px wide
- fb-05.jpg - 1536px wide
- fb-06.jpg - 2000px wide
- fb-07.jpg - 1920px wide
- fb-08.jpg - 1536px wide
- fb-09.jpg - 1536px wide
- fb-10.jpg - 2000px wide
- fb-11.jpg - 1536px wide
- fb-12.jpg - 1536px wide
- fb-13.jpg - 1784px wide
- fb-14.jpg - 2000px wide
- fb-15.jpg - 2000px wide
- fb-16.jpg - 2000px wide
- fb-17.jpg - 1920px wide
- fb-18.jpg - 2000px wide

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- yelp-01.jpg - 985px wide ("Before and after", two groomed doodles)
- yelp-02.jpg - 750px wide ("Teddy is spiffy in his tie")
- yelp-03.jpg - 1000px wide (small dog in a tub, "loved being pampered during his spa bath")
- yelp-04.jpg - 800px wide ("A Doggie Christmas Dinner")
- yelp-05.jpg - 1000px wide (small dogs group)
- yelp-06.jpg - 1000px wide (small dogs in indoor playroom)
- yelp-07.jpg - 753px wide (dog in a car after daycare)
- yelp-08.jpg - 1000px wide (dog with ball)
- yelp-09.jpg - 1000px wide (small dog yard from above)
- yelp-10.jpg - 750px wide (dog in the new facility)
- yelp-11.jpg - 960px wide (rainy day yard)
- yelp-12.jpg - 1000px wide (big dogs chasing a ball)
- yelp-13.jpg - 1000px wide (smiling dogs)
- yelp-14.jpg - 1000px wide (dog after a day of play)
- yelp-15.jpg - 1000px wide (big dog yard from above)
- yelp-16.jpg - 1000px wide (big dog yard from above)
- yelp-17.jpg - 642px wide (dog on couch)
- yelp-18.jpg - 1000px wide (happy dog)
- yelp-19.jpg - 1000px wide (dog resting)
- yelp-20.jpg - 1000px wide (dog sniffing in big dog yard)
- yelp-21.jpg - 1000px wide (big dog yard from above)
- yelp-22.jpg - 562px wide (dog portrait)
- yelp-23.jpg - 750px wide (dog posing)
- yelp-24.jpg - 562px wide (two dogs)
- yelp-25.jpg - 750px wide (dog in small dogs area)
- yelp-26.jpg - 750px wide (dog lying down)
- yelp-27.jpg - 750px wide (two dogs playing)
- yelp-28.jpg - 563px wide (dog with mohawk ponytail)
- yelp-29.jpg - 750px wide (dog after daycare)
- yelp-30.jpg - 562px wide (small dog)
- yelp-31.jpg - 960px wide (dog in costume)
- yelp-32.jpg - 480px wide (small dog)
- yelp-33.jpg - 753px wide (two dogs in costume by a fireplace)
- yelp-34.jpg - 1000px wide (golden retriever on turf)
- yelp-35.jpg - 750px wide (dogs in costume on purple ride-on toy)
- yelp-36.jpg - 960px wide (small dog indoors)
- yelp-37.jpg - 480px wide (white dog)
- yelp-38.jpg - 562px wide (dog at a door)
- yelp-39.jpg - 1000px wide (golden retriever in a kiddie pool)
- yelp-40.jpg - 1000px wide (dog on a lounge chair)

## Research notes
- **Franchise check:** Not a franchise. Local two-location business: Plano (460 Independence Pkwy) and Corinth (6643 S. Interstate 35E Suite 102). Yelp history says it opened in Plano in 2005 and opened a Coppell location in 2008 (Coppell is not on the current site). Yelp flags isChain false. Researched as RESEARCHED.
- **Category:** The queue lists "Dog groomer", but Google's primary category is "Dog day care center" (Pet groomer is a secondary category). The business leads with open-play daycare and boarding; grooming is offered at both locations.
- **Hours conflict / possible holiday hours:** Google returned Mon-Wed 7 AM-7 PM, Thu 7-11 AM, Fri Closed, Sat-Sun 9 AM-5 PM. The website says Mon-Fri 7 AM-7 PM, Sat-Sun 9 AM-5 PM, and Yelp says Mon-Fri 7-7, Sat 9-5. Thursday Dec 24 is Christmas Eve and Friday Dec 25 is Christmas Day, so the Google Thursday/Friday entries are most likely holiday hours for this week shown without a label; Google returned no separate holiday-hours field. Flag for confirmation; use Mon-Fri 7 AM-7 PM, Sat-Sun 9 AM-5 PM only after confirming. Yelp's Sunday hours are split into 9-10 AM and 4-5 PM, which looks like a Yelp listing error.
- **Phone conflict:** Google, Facebook and the website footer list (972) 954-1551 for Plano. Yelp lists (972) 881-1905, which also appears on the old /plano/ page of the website. Google's contact scrape also picked up "5075(972) 954-1551" and "6210(940) 213-3755" (the Corinth number with ZIP fragments), which look like scrape artifacts.
- **Facebook match confirmed:** https://www.facebook.com/doggieswonderland is linked from the website and matches the Plano phone (972) 954-1551, address (460 Independence Pkwy, Plano) and email (plano@doggieswonderland.com). 1,836 followers, created Feb 4, 2010. The newest posts returned are from April 2026, so the page may not have posted in about 8 months (the scraper may not return every post).
- **Yelp match confirmed:** https://www.yelp.com/biz/doggies-wonderland-plano ("Doggie's Wonderland", Plano) matches the address and website; its phone differs (see above). Claimed. Rating 3.2 from 93 reviews: 43 five-star, 8 four-star, 1 three-star, 5 two-star, 36 one-star; 41 not-recommended reviews. Several Yelp photos are complaint photos of injuries (bite wounds, swelling, rope burns), which were not saved. The separate Corinth Yelp page (doggies-wonderland-corinth, 4.7 from 13) was not used.
- **Google listing:** claimed (claimThisBusiness = false). 334 reviews: 279 five-star, 16 four-star, 6 three-star, 11 two-star, 22 one-star. Recent 1-star reviews mention a dog that escaped during daycare (2026-09-20), a dog bitten five times (2026-08-25) and an incomplete groom with no callback (2026-10-22). Google lists 139 photos; 40 were returned. Google owner description: "Plano's Best Dog Daycare... 2022 & 2023 Best in DFW 1st place for Dog boarding & daycare by the Dallas Morning News!" Google attributes: onsite services, wheelchair accessible entrance and parking lot. One 5-star review (Paul M.) says dogs are crated at night, while the marketing says kennel-free/cage-free.
- **Services:** Google profile has no Services list and Yelp returned no Services Offered, so Services uses Google review tags, which describe features rather than service names. Website service list is included for context.
- **Missing fields:** Google Services list, Yelp Services Offered, Yelp service area, Yelp amenities, Yelp menu/pricing.
- **Photo curation:** Saved 68 resized JPEGs: 8 Google (1440-2000px wide), 18 Facebook (1200-2000px wide), 40 Yelp (480-1000px wide), plus fb-logo-source.jpg (1080px, yellow Lab puppy on grass) and fb-cover.jpg (1536px, storefront sign). All verified as valid JPEGs. Facebook returned 20; skipped the calendar screenshot (f10) and the "August Dog of the Month" graphic (f13). Yelp returned 60; skipped injury/complaint photos, the "New Client Special" flyer, the sign photo, the interview photo and a holiday gift display. Most photos are daycare/play shots; few are grooming shots (yelp-01 before/after, yelp-02, yelp-03 bath). Hero candidates: Google photos are high-resolution.
- **Apify runs:** compass/crawler-google-places (by place ID), automation-lab/facebook-pages-scraper, memo23/facebook-photos-scraper (20 photos), nice_dev/yelp-reviews-scraper (search "Doggie's Wonderland", Plano, TX; details and 5-star reviews; also returned Corinth and an unrelated Dallas business, filtered out) and pro100chok/yelp-scraper (search mode, proxyConfiguration nested) all succeeded on the first run. The Facebook profile picture came back at 200px; a 1080px version was fetched by changing the CDN size parameter.

---

# PART 2: DESIGN (filled by designer, leave blank during research)

## Brand
- Status of brand: default (H1 B1 C1)
- Header font in use: Paytone One 400 (its only weight; headings, wordmark, stats), tracking -0.01em
- Body font in use: Catamaran 400, 500, 600, 700
- Colors in use: primary #1D3C96, accent #B4C6FF (text on accent #13235A, headings #13235A, tint #F7F0E1). Source: palette C1
- Corner radius: 16px (cards and review cards 24px)
- Logo: none, use wordmark (manual/ is empty; fb-logo-source.jpg is a photo of a yellow Lab, not a logo, and is not on the page). The wordmark is led by a small paw mark, after the periwinkle paw prints that replace the o's on their storefront sign (fb-cover.jpg).

## Style options (Morgan picks one of each on the review page)
- H1: Paytone One 400 | Chunky and round like a playground sign; loud enough for a place called Wonderland without turning into a cartoon.   H2: Comic Neue 700 | A cleaned-up cousin of the hand-drawn letters on their storefront sign, so the page reads like the building they already know.   H3: Arvo 700 | A sturdy geometric slab for the grown-up direction: an established business open in Plano since 2005.
- B1: Catamaran 400/500/600/700 | Friendly, slightly narrow sans that keeps long service lines compact on a phone; sits well under Paytone One.   B2: Outfit 400/500/600/700 | Round, geometric and modern, echoing the circles in Comic Neue and Paytone; the cleanest of the three.   B3: Gentium Book Plus 400/700 | A warm reading serif with a letter-from-the-owner feel; best with Arvo.
- C1 Storefront sky: primary #1D3C96 (text on it #FFFFFF), accent #B4C6FF (text on it #13235A), heading #13235A, text #2D3347, muted #545A70, page #FFFFFF, tint #F7F0E1, line #E5DAC3, on-hero #FFFFFF, overlay linear-gradient(90deg, rgb(13 29 82 / 0.88) 0%, rgb(13 29 82 / 0.74) max(820px, 50% + 100px), rgb(13 29 82 / 0.16) 100%) | The deep blue sky over their sign, the periwinkle paw prints in its lettering, and the sandstone of the building; also close to the blue on their current site.
- C2 Play yard: primary #22572A (text on it #FFFFFF), accent #FFC93C (text on it #2B2205), heading #173D1D, text #2C3A2D, muted #536152, page #FFFFFF, tint #F2F6E6, line #D6E2BF, on-hero #FFFFFF, overlay linear-gradient(90deg, rgb(15 44 20 / 0.88) 0%, rgb(15 44 20 / 0.74) max(820px, 50% + 100px), rgb(15 44 20 / 0.16) 100%) | Turf green and the yellow of the play slides in their yard photos: the outdoor, run-around direction.
- C3 Foam party: primary #3A2272 (text on it #FFFFFF), accent #7DE3D8 (text on it #14303A), heading #29175A, text #352F48, muted #5B5470, page #FFFFFF, tint #F3EFFA, line #DDD4EE, on-hero #FFFFFF, overlay linear-gradient(90deg, rgb(34 18 72 / 0.88) 0%, rgb(34 18 72 / 0.74) max(820px, 50% + 100px), rgb(34 18 72 / 0.16) 100%) | Party violet with bubble aqua, after the bubble foam rave parties a Google reviewer mentions; the boldest option.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md (lowest: C2 muted on tint 5.97). Hero text: on screens 810px and up it sits on the photo under the overlay, which holds 0.88 to 0.74 opacity across the whole text column (the color stop tracks the text's right edge) and only fades to 0.16 past it over the dogs; worst case with a pure white photo pixel under the 0.74 stop is 6.5:1 (C2). Under 810px the photo sits above the copy and the text is on solid primary (8.5:1 or better).

## Hero
- Headline: Open-play dog daycare, boarding and grooming in Plano
- Subhead: Since 2005, dogs here have played off leash in large open spaces, indoors and out, instead of waiting in a kennel.
- Hero image: web/hero-pack-in-play-yard.jpg (from photos/google-08.jpg, 2000px, resized to 1920). Composition: full-bleed photo with copy bottom-left over a primary-color wash on wide screens; on phones the photo is framed above the copy. A row of foam bubbles (after the bubble foam parties in Kevin E.'s Google review) closes the hero into the services section.

## Page content
- Service areas: Plano, Richardson, Allen, Carrollton (Yelp has no service area, so home city plus nearby cities; confirm in person)
- Testimonials on page (1 to 2): "I absolutely love this place and so does my dog. I love the fact that they have a big outdoor space where they spent most of the time. I left my dog for a week and he seemed very happy. I absolutely recommend it!" - Francesca A. (Google). "We love doggie wonderland, the boys are so excited when we pull up to the door! Then I love it going home totally exhausted. Favorite place for Brutus and Durango" - Valerie F. (Google).

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: Doggie's Wonderland
- License line: MISSING
- Email: plano@doggieswonderland.com (Google has none; matches on the Facebook page per Research notes)
- Thumbtack: none found
- Trust stat 1: 4.6 | from 334 Google reviews
- Trust stat 2: Since 2005 | open-play daycare in Plano (Yelp "Established in" 2005 and Yelp history)
- Trust stat 3: MISSING (Yelp rating is 3.2, under the 4.5 cutoff)

Written by designer:
- Page title: Dog Daycare, Boarding & Grooming in Plano, TX | Doggie's Wonderland
- Page description: Open-play, kennel-free dog daycare with boarding and grooming at 460 Independence Pkwy in Plano, TX. Rated 4.6 from 334 Google reviews.
- Services heading: Off leash and | out of the kennel
- Service blurbs: 1. Dog Socialization: Dogs spend the day playing in groups with other dogs and people, not alone on a leash. 2. Outdoor Play Area: A big outdoor playground with shaded areas, open to dogs whenever they want to run. 3. Indoor Play Area: Indoor space dogs can head into whenever they like, so play goes on rain or shine. 4. Live Cam Access: Camera access, so you can check in on your dog during the day. (Titles are the four Google review tags, which is the Services source per the pack; Google categories daycare, boarding and grooming would come next but there's no 5th slot, so they are in the headline, title, FAQ and footer instead. Blurbs use Yelp specialties and review wording.)
- About heading: Open play since 2005
- About body: Doggie's Wonderland opened its first location in Plano in 2005, built on one belief: dogs like to play and socialize in large open spaces, not on a leash or locked in a kennel. Other than feeding and sleeping time, every dog here, boarding guests included, can move between the indoor facilities and the outdoor playground at their own will. Dogs are group animals just like us, and time spent with other dogs and people helps them enjoy longer, happier lives. (Yelp history and specialties.)
- Footer tagline: Where dog dreams come true. Open-play dog daycare, boarding and grooming in Plano, TX. (first sentence is their Facebook description)
- FAQ 1: Will my dog spend the day in a kennel? | No. Other than feeding and sleeping time, dogs can move between our indoor facilities and outdoor playground at their own will.
- FAQ 2: Can I check on my dog during the day? | Yes. We offer live cam access, so you can look in on your dog while you're away.
- FAQ 3: Do you offer boarding and grooming too? | Yes. Along with open-play daycare, we offer overnight boarding and dog grooming.
- FAQ 4: Where are you located? | We're at 460 Independence Pkwy, Plano, TX 75075.
- FAQ sources: 1. Yelp specialties. 2. Google review tag "live cam / camera access". 3. Google categories. 4. Google address. No hours question, because Thursday and Friday can't be answered yet.
- Hours on page: Mon-Wed 7 AM–7 PM, Sat-Sun 9 AM–5 PM (Google). Thursday and Friday are left blank on purpose: Google's Thu 7-11 AM / Fri Closed look like Christmas Eve/Day holiday hours (Research notes).
- Links on page: Google profile (footer icon and "Leave Us A Review"), Facebook. Yelp is left off: 3.2 stars with recent injury complaints is not a page their own site should send visitors to.
- Section headings rewritten: gallery "Faces from the play yard", FAQ "Before your dog's first visit", reviews "What dog parents say", areas "Dogs come to play from".

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/service-socialization-golden-and-labs.jpg (fb-photos/fb-18.jpg) | A golden retriever and two yellow Labs grinning at each other in an indoor playroom 2. web/service-outdoor-doodles.jpg (photos/google-03.jpg) | A cream doodle and a black and white doodle side by side on the turf under the trees 3. web/service-indoor-playroom.jpg (fb-photos/fb-14.jpg) | A German Shepherd mix and a group of dogs hanging out in the indoor playroom 4. web/service-live-cam-smiling-lab.jpg (photos/google-05.jpg) | A smiling yellow Lab in a blue collar lying on the playroom floor and looking up at the camera
- About: web/about-dogs-on-yellow-slide.jpg (photos/google-02.jpg) | Three small fluffy dogs piled together on a yellow play slide in the outdoor yard
- Gallery, up to 6: web/gallery-1-bow-tie.jpg (google-04), web/gallery-2-doodle-bandana.jpg (google-07), web/gallery-3-groomed-doodles.jpg (yelp-01, 985px, gallery only: the one grooming before/after photo), web/gallery-4-fluffy-on-turf.jpg (google-06), web/gallery-5-back-to-school-glasses.jpg (fb-09), web/gallery-6-back-to-school-pyrenees.jpg (fb-06) | Dogs playing, posing and freshly groomed at Doggie's Wonderland in Plano
- Hero image description: Australian Shepherds and other dogs resting together on the turf of a shaded outdoor play yard

## Pitch notes (not on the page)
- What their web presence is missing: They have a site, but desktop visitors see a plain dark-blue hero with no dogs (the photo is hidden at 981px and up), and phones hide the hero paragraph and every service description and block pinch-zoom. Grooming is buried as the fourth card with no groomed-dog photos. Every "Book Now" goes to a page of four off-site Gingr links. Old pages are still public: /register/ says "FORM GOES HERE" and /plano/ lists the old number (972) 881-1905, which is also the number on Yelp. The Live Cams in the main menu are password pages with no explanation, there's no About page for the 2005 story, footer phone numbers aren't tap-to-call, and the review widget says 206 reviews while Google shows 334. About 210 KB of HTML with 14 stylesheets and 30 scripts, including an unused AdSense script.
- Hook to open with: "Your Google profile has 334 reviews at 4.6, but your own site's desktop hero doesn't show a single dog, and your Yelp listing, which showed up in 577 searches, gives a different phone number than Google. Here's a home page that leads with the play yard."
- Questions to ask in person:
  - Google shows Thursday 7-11 AM and Friday closed this week. Christmas Eve and Christmas Day only? Your site and Yelp say Mon-Fri 7-7. Thursday and Friday are blank on the mockup until you confirm.
  - Yelp lists (972) 881-1905 (also on your old /plano/ page), while Google, Facebook and the site use (972) 954-1551. Is the 881 number still yours? Yelp should be updated either way.
  - Your Google description says 2022 and 2023 Best in DFW, 1st place for boarding and daycare from the Dallas Morning News. Do you have the badge or link? It would go on the page once we can show it.
  - Confirm service areas: the mockup shows Plano, Richardson, Allen and Carrollton. Where do most of your Plano clients come from?
  - Should the Corinth location be on this page or have its own? Is Coppell (in your Yelp history) closed?
  - How do clients get the live cam password? Should the page explain it?
  - Is Davidlee (listed on Yelp as Manager) the owner, and would he or the team (Tina, Damian the trainer, Jacob the groomer are named in reviews) like to be on the page?
  - Training with AKC Canine Good Citizen testing and Pack Memberships are on your site but not on Google. Want them on Google so they can be on the page too?
  - Do you have the original logo file (SVG or large PNG)? Facebook only has a photo of a yellow Lab.
  - Recent Google 1-star reviews mention an escaped dog (Sept), a bite (Aug) and an unfinished groom (Oct). Have they been answered? Worth replying before you send people to the reviews.
  - One Google reviewer says dogs are crated at night while the site says cage-free boarding. Which is right? The mockup only says dogs roam freely "other than feeding and sleeping time" (your Yelp wording).
