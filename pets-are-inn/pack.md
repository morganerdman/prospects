# Prospect: Pets Are Inn

Status: BUILT
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/pets-are-inn/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Pets Are Inn
- Google category: Pet sitter (secondary: Pet boarding service)
- Phone: (972) 424-8400
- City, State: Plano, TX
- Address: 2828 W Parker Rd #203, Plano, TX 75075 (located in Parker Office Plaza)
- GBP link: https://www.google.com/maps/search/?api=1&query=Pets%20Are%20Inn&query_place_id=ChIJKV3CgIIiTIYR6EXJi_WpTbw

## Hours (Google)
Mon-Fri 10 AM-5 PM, Sat 10 AM-12 PM, Sun 2-5:30 PM
(Google also lists separate "Delivery" hours: Mon 10 AM-5 PM, Tue 8 AM-5 PM, Wed 9 AM-5 PM, Thu 8 AM-5 PM, Fri 8 AM-5 PM, Sat 9 AM-5 PM, Sun 2-5 PM. See Research notes for conflicts with Yelp and the websites.)

## Reputation (Google)
- Rating: 5.0 from 36 Google reviews (35 five-star, 1 four-star)

## Reviews (Google, up to 10, 5-star with text only)
1. "We adore the team at Pets Are Inn! Our Australian Shepherd is so so happy when she gets picked up to go see her vacation family." - Sarah Z.
2. "We are so thankful for Pets Are Inn. We have used their services since 2019 for many long vacations as well as short stays. Our dog loves it when their van comes to pick her up. She jumps right in, ready to go. She seems to love the attention, lounging in someone else's home and having some new scents to explore. She has been well cared for by the host families and has always returned home healthy. Donna and her team provide excellent communication and answer any questions promptly. We enjoy our vacations knowing our pup is happy and in good hands." - Mary I.
3. "Easiest review I have ever written. We love Pets Are Inn and use it exclusively for our dog sitting needs. Our pup has never liked the crate, so when we found out Pets Are Inn allows her to stay in another dog lover's home, free to roam and enjoy the space like her own, we were sold. The pick up and drop off services are icing on the cake!" - Jessica J.
4. "Pets are Inn is a lifesaver for us! They take such great care of our lab, she is excited to go on her "vacation" when we go on ours. They pick her up, take her to her staycation home, and bring her back-she is always in great spirits when she gets home. They treat our dog just like she is treated at home-she gets plenty of play time and snuggle time too." - Tamara G.
5. "Pet’s Are Inn is AWESOME! We have been customers for about 4 years. Every single host has been wonderful. Our dog is deaf and great care and consideration is given to placing him in the perfect environment! During the 2021 ice storm, we were away and the hosts were without power for a time. We received pics of our dog wrapped up in a blanket. Now that is LOVE!" - Leslie F.
6. "My wife and I have been entrusting our dogs to Pets Are in Plano for more than 15 years. Our dogs have always returned to us in good health and good spirits. Donna, the owner, is friendly, efficient and kind. Their drivers have always handled the dogs with care and expertise. This organization has my highest recommendation." - Howard H.
7. "I am so glad I found Pets Are Inn. My dog got the best one-on-one attention and cuddles the whole time I was on vacation. Before my vacation, Pets Are Inn took time to get to know my dog so they could pair him with the best host, even taking the time to meet my dog. I loved being able to get updates during my vacation too! I will definitely use again!" - Kim S.
8. "I am sooo happy with my dogs’ stay with Pets Are Inn. We were gone for almost a week and I think they had a fabulous time chasing squirrels in their host family’s back yard and receiving love in another home. I had no anxiety about them going and received updates and pictures while I was gone. It was a great experience!!" - Sandy P.
9. "I took a vacation for the first time in 10 years and had to board my dog Lilly. I checked several different pet sitting services and boarding facilities, and Pets Are Inn surpassed all the others by far. Their personal touch and friendliness made me feel very comfortable leaving Lilly in their care. I also got daily updates on Lilly while I was gone." - Aurelia F.
10. "I have tried other options for my pug Stanley when I am out of town, but none compares to what Pets are Inn can provide. When he is with Pets are Inn, I tell friends that HE is on vacation too! He comes home happy and relaxed. ... And the fact that Pets are Inn comes to MY home to pick him up and return him is a lifesaver when I’m trying to get my own act together for a trip." - Heidi S.

## Services
- Source: Yelp categories (Google profile has no Services list; Yelp scrapers returned no separate "Services Offered" field)
- List: Pet Boarding, Pet Transportation
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
https://www.petsareinn2.com/ (listed on Google and Yelp; www redirects to https://petsareinn2.com/, http redirects to https). HAS SITE - live and maintained, but with fixable problems. WordPress 7.2 + Divi 4.27.9 site by Agile Development, footer "Copyright ©2026", blog posts monthly through Nov 15, 2026, pages: Home, About Us, Services, Service Areas (Richardson, Allen, Frisco), Q&A, Testimonials, Resources, Blog, Contact. Phone 972-424-8400, email petsareinnplano@sbcglobal.net, address, office and driving hours, pricing on the Services page, client reviews slider, and a "Request An Appointment" Gravity Forms contact form. The server puts an anti-bot "Checking your browser before redirecting" (Anubis) challenge in front of every page for plain HTTP clients. Franchise: this is the Plano/Far North Dallas/Richardson franchise of Pets Are Inn, Inc. (Minneapolis-based franchisor). The franchisor also runs a separate location page at https://www.petsareinn.com/our-locations/planofar-north-dallasrichardson/ (WordPress, footer "© Copyright 2017") that lists the same phone and links the same Facebook and Yelp pages. Weaknesses: no online booking or reservation calendar (only a contact/appointment request form and phone), typos ("Excellane Google rating", "We will create your pet only if you provide one"), About page heading "Pets Are Inn, Dog Kennel & Pet Care in Plano!" contradicts the "No Kennels, No Cages" pitch, "since 1984" in the home meta description and About page title vs "since 1994" everywhere else, image alt text naming other cities (Murphy, Addison, Sachse), tel: and mailto: links with a leading encoded space (%20) in the header/footer, Twitter/X link goes to a non-existent account, Facebook link goes to a page not visible logged out, two dead outbound links on Resources (classiccaninepetspa.com, dogtrainingunleashedtx.com), and viewport disables pinch zoom (user-scalable=0). See Research notes.

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/PetsAreInnPlano.pets/ (linked from petsareinn2.com and from the franchisor's Plano location page) - NOT AVAILABLE logged out
- Page name: MISSING (page not available)
- Category: MISSING
- Description: MISSING
- Phone: MISSING
- Address: MISSING
- Rating text: MISSING
- Logo source: none
- Cover photo: none

## Yelp business (from Yelp scrapers)
- Page link: https://www.yelp.com/biz/pets-are-inn-plano
- Rating: 4.7 from 13 Yelp reviews (12 five-star, 1 one-star); 10 more reviews are "not recommended" (all 5-star)
- Categories: Pet Boarding, Pet Transportation
- Phone: (972) 424-8400
- Hours: Mon-Fri 10:00 AM-5:00 PM, Sat-Sun closed
- Services Offered: MISSING (not returned by the Yelp scrapers)
- Specialties: If you are a dog lover, miss the companionship of a furry buddy, would like the freedom to take care of one family's pet at a time, give us a call. Earn extra money by loving and caring for a guest in your home. Pets Are Inn is unique. After an in person meet n greet, your pet is matched with a pre-screened, pet friendly home in W. Plano area where your pet will be the only guest. Think of it like going to Grandma's house for a sleep over. Each Host Family's home is inspected for safety, cleanliness and love of pets. We customize each pet's vacation based on his or her behaviors, schedules, medication requirements and temperament. Your pet travels to his Host home in a chauffeured pet taxi so that you can get ready for your trip without worry and returned to you when you return home. Our goal is to provide a stress-free vacation to both pet parents and pup. (plus a host-recruiting paragraph with 972-424-8400)
- History: Pets Are Inn in a franchise which began in Minnisota in 1982. The concep[t was developed out of a need to provide a loving, healthful and safe environment for our beloved pets while their human family members had to travel. Pets Are Inn in Plano was formed in 1994 taking care of pets in the Plano area. We have grown go over 30 host families who take care of their guests just as if they were part of the family. ... Visit us on our website, www.petsareinn2.com (as written on Yelp, including typos)
- Established in: 1982 (Yelp field; this is the franchise's founding year in Minnesota, not the Plano location, which Yelp's own History says was formed in 1994)
- Owner: Donna and Al B., Business Owner (Yelp About section; owner bio says both come from customer-service backgrounds). Review replies are signed "Donna B." and "al b.". Franchise site Team page names "Al & Donna Baron, Owners".
- Service area: Allen, TX, Frisco, TX, McKinney, TX, Plano, TX, Richardson, TX
- Search appearances: MISSING (pitch notes only, never on the page)
- Related search tags: MISSING (pitch notes only); Yelp review highlights: "Donna" (7 reviews), "van" (4 reviews)
- Amenities / attributes: Accessible parking near entrance, No steps or stairs, Accepts Zelle, Women-owned, Veteran-owned, Open to All. Google attributes: Identifies as women-owned, Onsite services: no, Wheelchair accessible parking lot, LGBTQ+ friendly, Transgender safespace.
- Menu / pricing: MISSING on Yelp. Website Services page: dogs under 50 lbs $60.00/day, dogs over 50 lbs $65.00/day, puppies +$10.00, senior dogs +$5.00, unneutered dogs over 1 year / multi-meds / injections extra (call), $45 per cat; transportation $65-$68 round trip depending on area; non-refundable deposit to hold reservation; $100 cancellation fee; discounts for multiple pets from the same family. Google business description: "Daily boarding rates from $56-60/day." Franchisor Plano rates page: "$56 to $76/day", round trip transportation $60-70.

## Reviews (Yelp, up to 10, 5-star with text only)
1. "We have been using PAI for several years after being recommended by them from a colleague. We are so grateful to have found Donna and her reliable team. Our rescue dog is a loner dog who had horrible separation anxiety. If we left him alone in our home with drop in visits we would find our home in disarray. Cue in the PAI team who are always able to accommodate his needs. We are able to travel as needed with the peace of mind that he is in great hands. Our pup always comes back in great spirits." - Erica N.
2. "Donna and company take amazing care of my sweet Daisy. They know her personality and physical needs. I highly recommend and trust this company." - Mary Ellen L.
3. "We just used the services from Pets Are Inn for the first time and "Wow!" From beginning to end the service and communication were phenomenal! Add in the friendliness and professionalism of the owners, Donna & Allan and it made for an incredible experience with this business." - Kat D.
4. "We have used Pets Are Inn to care for our two dogs for 4 years now, and they are wonderful! We originally found them on a neighbor's recommendation after one of our dogs was consistently sick and depressed after boarding, even at an open ranch type of facility. With Pets Are Inn, they get the comfort and care they would get at home, and undoubtedly some extra spoiling too!" - Lisa M.
5. "My dogs love their sitters so much, that they don't want to get in the car to come home. I finally am taking guilt free vacations. They sleep in bed with the owners. The pictures are so cute. I wish I had known about Pets Are Inn years ago." - Michael Z.
6. "Our dog gets overly stressed in boarding situations, we were referred to Pets Are Inn for our next vacation. Your pet are placed in a host home while you are away. Alan and Donna take such care in interviewing you and your pet to make sure pets are placed in the best fit host home. They also pick up and deliver your pet to you. Our dog, Brady, had a great time with his host. We got text and photo updates while we were away." - Jori S.
7. "These folks are fantastic. We've left Abby (our Yorkie mix) with them several times now. The dog doesn't even want to come home after a few days with Granny Sue or Ken and Norma! The owners, Al and Donna, really care about their Customers and the pooches are treated like they're at a five star hotel." - Jeff H.
8. "We used Pets Are Inn three times, for up to a week-long stay, and each time was a great experience. The van picked up and dropped off precisely on time and we were able to get updates on our dog during his stay (with two different host families) and also received detailed notes and pictures of our dog describing the fun he had on "vacation". Our dog was in great hands!" - Caryn S.
9. "Pets are Inn is great! They match up your pet with a home that would best suit them. This is so much better than a kennel , they treat your pet like one of their own and give you updates on how your pet is doing. Al was very helpful and told us to call or text for updates and we did just that." - Sandi M.
10. "The Pets Are Inn van is always very prompt in picking up and dropping off our cat. We like this option, better than leaving him at a pet hotel. We have used them a few times and have always had great customer service." - Sam A.

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- 01-white-fluffy-dog-lying-on-bed.jpg - 2000px wide
- 02-golden-retriever-smiling-on-kitchen-floor.jpg - 1280px wide
- 03-golden-retriever-lying-on-bed.jpg - 2000px wide
- 04-white-cat-resting-on-couch.jpg - 2000px wide
- 05-cream-doodle-standing-on-rug.jpg - 1546px wide
- 06-white-dog-standing-in-pool.jpg - 2000px wide
- 07-small-white-fluffy-dog-on-gray-couch.jpg - 2000px wide
- 08-beagle-lying-on-gray-couch.jpg - 2000px wide

Facebook (fb-photos/, up to 20):
- none (Facebook page not available logged out; fb-photos/ left empty; no fb-logo-source.jpg or fb-cover.jpg)

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- 01-dog-in-car-after-stay.jpg - 750px wide
- 02-white-dog-in-blue-sweater-on-host-bed.jpg - 360px wide
- 03-brown-dog-at-home-doorway.jpg - 640px wide
- 04-two-white-dogs-playing-in-backyard.jpg - 1000px wide
- 05-white-dog-relaxing-on-cushion.jpg - 1000px wide
- 06-host-with-dog-in-backyard.jpg - 640px wide
- 07-dog-lying-on-couch.jpg - 800px wide
- 08-small-dog-in-sweater.jpg - 1000px wide
- 09-white-dog-in-backyard.jpg - 750px wide
- 10-chauffeur-alta-with-dog-by-van.jpg - 480px wide
- 11-dog-resting-on-rug-indoors.jpg - 1000px wide
- 12-dog-on-first-visit-at-host-home.jpg - 640px wide
- 13-two-dogs-meeting-at-host-home.jpg - 640px wide
- 14-two-dogs-on-leopard-print-bed.jpg - 640px wide
- 15-dog-relaxing-by-fireplace.jpg - 480px wide
- 16-two-dogs-after-play-at-host-home.jpg - 1000px wide
- 17-akita-with-host.jpg - 640px wide
- 18-dog-relaxing-with-host.jpg - 1000px wide
- 19-owner-with-two-dogs-in-backyard.jpg - 1000px wide
- 20-dog-in-halloween-costume.jpg - 720px wide
- 21-dog-resting-in-basket.jpg - 480px wide
- 22-two-dogs-on-bed.jpg - 480px wide
- 23-two-dogs-in-dog-beds.jpg - 480px wide
- 24-dog-in-office-for-meet-and-greet.jpg - 750px wide
- 25-dog-and-host-sharing-sofa.jpg - 1000px wide
- 26-white-dog-in-pet-bed.jpg - 640px wide
- 27-three-dogs-resting-together.jpg - 590px wide
- 28-small-dog-on-sofa-with-afghan.jpg - 480px wide
- 29-dog-giving-owner-kisses.jpg - 750px wide
- 30-dogs-on-blue-blanket.jpg - 748px wide
- 31-dog-sleeping-on-bed.jpg - 1000px wide
- 32-dog-resting-on-sofa-watching-tv.jpg - 1000px wide
- 33-host-with-small-dogs-on-steps.jpg - 480px wide
- 34-small-dog-being-held.jpg - 1000px wide
- 35-dog-in-bed-by-window.jpg - 750px wide
- 36-dogs-dressed-for-costume.jpg - 750px wide

## Research notes
- Business model / franchise: Pets Are Inn is not a kennel or daycare. It matches pets with pre-screened host families who care for them in private homes ("No Kennels, No Cages, No Strangers In Your Home!") and provides round-trip van transportation. It is a franchise location of Pets Are Inn, Inc. (franchisor in Minneapolis, MN; franchise began 1982 per Yelp). The Plano location is locally owned by Donna and Al (Baron), "Family owned since 1994" per an owner reply on Google. Queue niche says "Pet boarding / daycare"; Google primary category is "Pet sitter" with secondary "Pet boarding service"; no source mentions daycare.
- Owners: Donna and Al Baron (franchise Team page "Al & Donna Baron, Owners"; Yelp "Donna and Al B."; reviews say Donna & Al / Allan / Alan). Yelp lists Women-owned and Veteran-owned; Google lists women-owned.
- Two websites: Google and Yelp list https://www.petsareinn2.com/ (the location's own site). The franchisor site petsareinn.com has a separate Plano/Far North Dallas/Richardson location section with Team, Rates, Reservations, Testimonials and Areas Covered pages, the same phone 972-424-8400, and its own hours ("Office: 9a - 5p", "Phones Answered 8a - 8p"). The franchisor pages look dated (footer "© Copyright 2017").
- Website access: direct curl to petsareinn2.com returns HTTP 200 but only a ~6 KB anti-bot challenge page (Anubis, "Checking your browser before redirecting"). Site content was read through web fetch / reader services instead. Real visitors in normal browsers are presumably unaffected, but this can affect some automated tools and link previewers; not verified in a real browser.
- Hours conflicts: Google main hours Mon-Fri 10 AM-5 PM, Sat 10 AM-12 PM, Sun 2-5:30 PM. Yelp Mon-Fri 10 AM-5 PM, Sat-Sun closed. petsareinn2.com office hours Mon-Fri 10 AM-5 PM (no weekend office hours listed), driving hours Mon-Sat 8-11 AM & 2-5 PM, Sun 2-5 PM. Franchisor page: office 9a-5p, transportation M-Sat 8a-5p, Sun 2-5p; its Rates page says office 9 AM-4 PM. Google's weekend hours may reflect transportation/delivery windows. Kept Google hours in the Hours section; confirm with the owners.
- Address: Google "2828 W Parker Rd #203"; Yelp and website "Ste 203d" / "Suite 203 D". Same suite, different formatting.
- Phone: (972) 424-8400 on Google, Yelp, petsareinn2.com and the franchisor page. Consistent.
- Year conflict: petsareinn2.com home meta description and About Us page title say "since 1984"; the home page About text, Google description, Yelp history and owner replies say Plano since 1994 (franchise founded 1982). Do not use 1984.
- Pricing conflicts: Google description "Daily boarding rates from $56-60/day"; franchisor rates page "$56 to $76/day" and transportation "$60-70"; petsareinn2.com Services page $60/$65 per day for dogs, $45 per cat, transportation $65-$68. Use only with confirmation.
- Reviews: Google owner replied to 28 of 36 reviews; newest Google review Apr 2026. The owner reply to the Apr 2026 review starts mid-sentence ("camper. She is absolutely adorable..."), apparently truncated. One Google 4-star review (2019) has only "Canines. Canines. Canines." Yelp: 3 owner replies (Donna B. 2026 and 2024, al b. 2019). The only negative Yelp review (1 star, Oct 2019) complains about contract terms presented at pickup, not about care. Yelp has 10 additional "not recommended" reviews, all 5-star.
- Services note: Google profile has no Services section and Yelp returned no Services Offered list, so the Services list uses Yelp categories (Pet Boarding, Pet Transportation). Google review tags: long vacations 12, host family 8, kennel 5, communication 4, worry 4, rescue 3, quick updates 2, kind staff 2, photo updates 2, peace of mind 2. Website services: cage-free host-family boarding for dogs and cats (Google Q&A: parrots only certain times of year), senior/special-needs pets, medication administration, round-trip transportation, meet and greet at the Plano office; also recruits host families.
- Service areas: website "Servicing Plano, Allen, Richardson, N.Dallas, Frisco & McKinney"; franchisor Areas Covered page "Plano, North Dallas, Richardson and Allen. Other Areas Upon Request"; Yelp lists Allen, Frisco, McKinney, Plano, Richardson.
- Facebook: FB SCRAPE FAILED / page not publicly visible. The page linked from both websites (facebook.com/PetsAreInnPlano.pets/) returned "not_available" ("This content isn't available because the owner only shared it with a small group of people or changed who can see it, or it's been deleted") from two Facebook page scrapers, and the Facebook photos scraper reported the page is not available logged out. Direct requests hit the Facebook login wall. No other Plano Facebook page for this business was found. No Facebook photos, logo or cover saved.
- Social links on petsareinn2.com: Twitter/X link (twitter.com/PetsAreInnPlano) shows "This account doesn't exist"; YouTube channel link resolves to a channel titled "Pets Are Inn".
- Photos: Google returned 83 image URLs (imagesCount 87); 81 downloaded (1 failed with HTTP 403, and one URL was a duplicate-looking repeat). 8 pet-in-home photos kept; skipped people-only shots, van/office shots, award plaque, screenshots, dark/blurry shots and duplicates. Yelp returned 41 photos; skipped a cartoon/illustration, the logo, tiny images, a promo graphic and a dark shot, leaving 36 (360-1000px wide). Most Yelp photos are from 2011-2023. Google photos are the strongest set for the hero.
- Pitch angles: strong reputation (5.0 on Google, 4.7 on Yelp, loyal long-term clients) but an unusual model that needs explaining; no online booking/reservation request calendar; broken social links (Facebook page not public, X account missing); typos and the "Dog Kennel" heading on a no-kennel business; conflicting start year (1984 vs 1994), hours and prices across Google, Yelp, own site and franchisor page; dated duplicate franchisor location pages; header tel/mailto links with a stray leading space.
- Missing: Facebook page details and photos; Yelp Services Offered, search appearances, related search tags; Google Services list.

---

# PART 2: DESIGN (filled by designer, leave blank during research)

## Brand
- Status of brand: default (H1 B1 C1)
- Header font in use: Solway 800 (headline), 700 (other headings, wordmark, stats, key tag), tracking -0.01em
- Body font in use: Anek Latin 400, 500, 600 (17px, line height 1.55)
- Colors in use: primary #0D5C63 (deep turquoise), accent #B5175E (magenta), heading #0A3F45, tint #EAF5F5. Source: palette C1 (the stripes on their pet taxi van in yelp-photos/01)
- Corner radius: 14px (hero and about photos have arched tops, like a doorway into a host home)
- Logo: none, use wordmark (manual/ is empty; there is no Facebook logo either)

## Style options (Morgan picks one of each on the review page)
- H1: Solway 800/700 | A soft, rounded slab like painted wooden house numbers or an inn's hanging sign: homey and sturdy, never cute.   H2: Trocchi 400 | A heavy, old-fashioned book serif with a grandmotherly warmth, for the "sleepover at Grandma's house" side of the business.   H3: Darker Grotesque 800/700 | Tall, tight retro grotesque letters like a vintage travel poster, for the pet's-own-vacation angle.
- B1: Anek Latin 400/500/600 | Open, friendly letters that stay clear on a phone for the many longtime, older clients; plain enough to let the slab lead.   B2: Rasa 400/500/600 | A gentle reading serif that makes the page feel like a handwritten note from the host family; set a touch larger (18px) with line height 1.6.   B3: Ruda 400/500/600 | A compact, slightly squared sans with a practical, no-fuss tone; pairs best with Darker Grotesque or Solway.
- C1 Pet taxi: primary #0D5C63 (text on it #FFFFFF), accent #B5175E (text on it #FFFFFF), heading #0A3F45, text #22343A, muted #4B5F66, page #FFFFFF, tint #EAF5F5, line #C9E2E3, on-hero #FFFFFF, overlay transparent | The magenta and turquoise stripes on their pet taxi van, deepened so white text reads clearly. The most recognizable choice: it's what clients already see in their driveway.
- C2 Guest room: primary #24435C (text on it #FFFFFF), accent #F0B43C (text on it #1C2733), heading #1B3347, text #2E3A44, muted #53616C, page #FFFFFF, tint #EEF2F6, line #D2DCE5, on-hero #FFFFFF, overlay transparent | The blue-gray walls of the host bedroom in the hero photo, with a warm lamp-light gold button. Calm and restful, like a good night's sleep.
- C3 Walnut and quilt: primary #4B2E22 (text on it #FFFFFF), accent #2D6B66 (text on it #FFFFFF), heading #3D2419, text #3A2F29, muted #66574D, page #FFFFFF, tint #F5EFEA, line #E3D6CB, on-hero #FFFFFF, overlay transparent | The dark walnut headboard and teal floor cushion from the host homes in their photos. Cozy and traditional, the most grandma's-house of the three.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md (lowest: C2 muted/tint 5.67; C1 on-accent/accent 6.46). Hero text sits on the solid primary wall, never on the photo, so the overlay is transparent in all three. Eyebrows use the heading color (the accent only colors the small ring beside them), so the light gold of C2 never carries text on white.
- Extra vars in the options: --body-size and --leading-body (Rasa is set larger with more line spacing).
- Fonts: none of the six is used by any other business's pack or page, and all six were claimed in this run's shared font list. All checked on npm under @fontsource/.

## Hero
- Headline: Pet boarding in a real home, here in Plano, TX
- Subhead: No kennels. Your dog or cat stays with a pre-screened host family as the only guest, and our pet taxi picks them up and brings them home.
- Hero image: web/hero-doodle-on-host-bed.jpg (from photos/01, 2000px, cropped 4:5 around the dog, saved at 1200px). Composition: a solid turquoise wall holds the copy on the left; the photo sits on the right (below the copy on phones) in an arched frame like a doorway, with a magenta room-key tag hung on it reading "The only guest in the house" (Yelp specialties: "your pet will be the only guest").

## Page content
- Service areas: Plano, Richardson, Allen, Frisco (from Yelp's service area list of Allen, Frisco, McKinney, Plano, Richardson; McKinney left off to fit four, and these four are the ones the website also names; confirm)
- Testimonials on page (1 to 2): "Easiest review I have ever written. We love Pets Are Inn and use it exclusively for our dog sitting needs. Our pup has never liked the crate, so when we found out Pets Are Inn allows her to stay in another dog lover's home, free to roam and enjoy the space like her own, we were sold. The pick up and drop off services are icing on the cake!" - Jessica J. (Google). "I am so glad I found Pets Are Inn. My dog got the best one-on-one attention and cuddles the whole time I was on vacation. Before my vacation, Pets Are Inn took time to get to know my dog so they could pair him with the best host, even taking the time to meet my dog. I loved being able to get updates during my vacation too! I will definitely use again!" - Kim S. (Google).

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: Pets Are Inn
- License line: MISSING
- Email: petsareinnplano@sbcglobal.net (their own site petsareinn2.com, which Google and Yelp link to; Google and Yelp list no email)
- Thumbtack: none found
- Trust stat 1: 5.0 | from 36 Google reviews
- Trust stat 2: Since 1994 | Family owned in Plano (Google owner reply "Family owned since 1994" and the Google description; Yelp's "Established in 1982" is the franchise's Minnesota founding, and Yelp's own History says the Plano location was formed in 1994, so the Google value is used)
- Trust stat 3: 4.7 | from 13 Yelp reviews

Written by designer:
- Page title: In-Home Pet Boarding in Plano, TX | Pets Are Inn
- Page description: Cage-free pet boarding in Plano, TX. Your pet stays with a pre-screened host family as the only guest, with pet taxi pick up. (972) 424-8400.
- Services heading: A vacation for your pet | while you take yours
- Service blurbs: 1. Pet Boarding: Your pet stays in a pre-screened, pet-friendly home in the West Plano area, as the only guest. 2. Pet Transportation: Our chauffeured pet taxi picks your pet up at home and brings them back when you return. 3. Long Vacations: Short stays or long trips, planned around your pet's schedule, medications and temperament. 4. Updates and Photos: You get updates and pictures while you're away, so you can enjoy your trip. (Card order follows the CLAUDE.md source order: the pack's Services list (Yelp categories Pet Boarding, Pet Transportation), then Google review tags ("long vacations" 12, the top tag; "communication" 4, "quick updates" 2 and "photo updates" 2 combined into one card). "Host family" and "kennel" tags describe the boarding itself, so they don't get their own cards; the Google categories Pet sitter and Pet boarding service are already covered by card 1. Blurb facts: Yelp specialties (pre-screened home in W. Plano, only guest, chauffeured pet taxi, customized to behaviors, schedules, medication requirements and temperament) and Google/Yelp reviews (long vacations and short stays, updates and pictures).)
- About heading: Like a sleepover at Grandma's house (from their Yelp specialties: "Think of it like going to Grandma's house for a sleep over.")
- About body: Pets Are Inn in Plano has been family owned since 1994 and is run today by Donna and Al. After an in-person meet and greet, we match your pet with one of our more than 30 host families, and every host home is inspected for safety, cleanliness and love of pets. Each stay is planned around your pet's routine, medications and temperament. (Google owner reply and description for 1994; Yelp About for Donna and Al; Yelp specialties for the meet and greet, inspections and customizing; Yelp history for "over 30 host families". Surname Baron left off: it only appears on the franchisor's Team page, not on Google or Yelp.)
- Footer tagline: Cage-free pet boarding with host families in Plano, family owned since 1994.
- FAQ 1: Will my pet stay in a kennel? | No. Your pet stays in a pre-screened, pet-friendly home in the West Plano area, and is the only guest there.
- FAQ 2: How do you choose the host home? | We meet you and your pet in person first, then match your pet with a host family. Every host home is inspected for safety, cleanliness and love of pets.
- FAQ 3: Do you pick up and drop off? | Yes. Our chauffeured pet taxi takes your pet to the host home and brings them back to you when you get home.
- FAQ 4: What are your hours? | Monday to Friday 10 AM to 5 PM, Saturday 10 AM to 12 PM, and Sunday 2 PM to 5:30 PM.
- FAQ sources: 1-3. Yelp specialties. 4. Google main hours (Yelp and the websites differ; per the conflicts rule the Google value is used). Prices left off: Google, the franchisor page and petsareinn2.com all quote different rates.
- Cats: "dog or cat" in the hero and Pet Boarding alt rely on Google photo 04 (two cats), Sam A.'s Yelp review (the van picks up their cat) and the website's cat rate.
- Hours on page: Mon-Fri 10 AM–5 PM, Sat 10 AM–12 PM, Sun 2–5:30 PM (Google main hours; Google's separate Delivery hours left off).
- Links on page: Google profile (footer icon and "Leave Us A Review"), Yelp. Facebook left off: the page linked from their sites isn't publicly visible.

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/service-boarding-doodle.jpg (photos/05, cropped 3:2) | An apricot and white doodle standing on a living room rug beside a teal floor cushion 2. web/service-transport-van.jpg (yelp-photos/01, 750px, card only) | A smiling woman sitting in the open back of a van next to a happy red hound 3. web/service-long-stays-backyard.jpg (yelp-photos/04, 1000px, card only) | Two small white dogs sniffing around a grassy backyard 4. web/service-updates-husky.jpg (yelp-photos/31, 1000px, card only) | A grinning husky on a bed surrounded by stuffed toys
- About: web/about-man-with-doberman.jpg (photos/03, cropped 4:5 to drop the camera date stamp) | A smiling man in a sun hat kneeling beside a red Doberman in a fenced backyard
- Gallery, up to 6: web/gallery-1-golden.jpg (photos/02), web/gallery-2-cats.jpg (photos/04), web/gallery-3-vizsla-kisses.jpg (yelp-29), web/gallery-4-lab-in-pool.jpg (photos/06), web/gallery-5-dogs-at-window.jpg (photos/08), web/gallery-6-couple-with-lab.jpg (yelp-09) | Dogs and cats relaxing, playing and cuddling with people in family homes around Plano
- Hero image description: A curly white and apricot doodle lying on a big bed with gray striped sheets in front of a dark wood headboard
- File name mix-ups (contents checked by eye; alts describe what the photos really show): photos/03 "golden-retriever-lying-on-bed" is a man in a sun hat with a red Doberman in a backyard; photos/04 "white-cat-resting-on-couch" is two Siamese-type cats on someone's lap; photos/05 "cream-doodle" is an apricot and white doodle; photos/06 "white-dog" is a yellow Lab in a pool at night; photos/07 "small-white-fluffy-dog" is a husky (dim and soft, not used); photos/08 "beagle" is a tan dog and a small fluffy terrier on a sofa by a window. yelp-photos/01 shows a woman and a hound in the back of the van (pink and turquoise stripes); 10 "chauffeur-alta-with-dog-by-van" is a woman holding two small black and tan dogs in a front yard, with no van; 03, 05, 07, 09, 21, 31 and others are also misnamed (e.g. 31 "dog-sleeping-on-bed" is a husky awake with toys). yelp-20 (German shepherd in a cone, dressed as a martini) left off because the cone reads as an injury.

## Pitch notes (not on the page)
- What their web presence is missing: They have a site (petsareinn2.com), but it can't take a booking: only a request form and the phone. It calls itself "Dog Kennel & Pet Care" on the About page while the whole pitch is "No Kennels, No Cages", says "since 1984" in the meta description and About title against 1994 everywhere else, has typos ("Excellane Google rating"), alt text naming other cities, header tel/mailto links with a stray encoded space, a Twitter/X link to an account that doesn't exist, a Facebook link to a page nobody can see logged out, two dead links on Resources, and pinch zoom turned off on phones. An anti-bot "Checking your browser" page sits in front of every page, which can break link previews. Hours and prices disagree across Google, Yelp, their site and the dated franchisor page (© 2017). 36 Google reviews at 5.0 and owner replies on 28 of them aren't put to work on the site.
- Hook to open with: "Donna, you have 36 five-star Google reviews and clients who've trusted you for 15 years, but your own site calls you a dog kennel. Here's a page that explains host-family boarding in one look and puts those reviews up front."
- Questions to ask in person:
  - Hours: Google shows Sat 10-12 and Sun 2-5:30, Yelp shows weekends closed, and your site lists office hours plus separate driving hours. Which should the page show? Are Google's weekend hours really pet taxi windows?
  - Confirm service areas: the mockup lists Plano, Richardson, Allen and Frisco. Yelp also lists McKinney, and your site mentions North Dallas. Which four matter most?
  - Is the magenta and turquoise striped van your current pet taxi? Its colors are the default palette. Do you have a logo file (SVG or large PNG)?
  - Are there still more than 30 host families? (That number is from your Yelp history, which isn't dated.)
  - Which rates are current: $56-60/day (Google description), $56-76 (franchisor page) or $60/$65 (your Services page)? Pricing could go on the page once it's settled.
  - Your About page title and meta description say "since 1984". Should that be 1994?
  - Is the Facebook page (PetsAreInnPlano.pets) still active? It isn't visible to the public, and the X account in your footer doesn't exist.
  - Do you board cats year-round, and other pets like parrots (Google Q&A says only at certain times of year)?
  - Would you like a "Become a host family" section? Your Yelp page recruits hosts.
  - How does the franchise handle websites: can the Plano location run its own site, and should the franchisor's Plano page point to it?
  - The owner reply on your newest Google review (April 2026) looks cut off mid-sentence; you may want to fix it.
