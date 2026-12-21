# Prospect: Legacy Pet Grooming

Status: READY FOR REVIEW
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/legacy-pet-grooming/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Legacy Pet Grooming
- Google category: Pet groomer
- Phone: (469) 631-0929
- City, State: McKinney, TX
- Address: 5261 McKinney Ranch Pkwy Ste 200, McKinney, TX 75070
- GBP link: https://www.google.com/maps/search/?api=1&query=Legacy%20Pet%20Grooming&query_place_id=ChIJuenKz6IWTIYRIg58DfA69kE

## Hours (Google)
Mon closed, Tue-Wed 7 AM-4 PM, Thu 7 AM-2 AM (SUSPECTED LISTING ERROR — keep off page; see Research notes), Fri closed (conflicts with Yelp & website), Sat 8 AM-4 PM, Sun closed

## Reputation (Google)
- Rating: 4.2 from 339 Google reviews

## Reviews (Google, up to 10, 5-star with text only)
1. "I took my shilo here for a groom. They did amazing I love everything about his haircut. He smelled so good and came home so happy. I will definitely be returning. The pricing is also veryyy affordable!! I attached a before and after. PS I asked for him to be cut super low and even because he grows back fast." - Kayla L.
2. "We’ve been bringing our dog to Legacy Grooming since 2021, and they have always taken such wonderful care of him. About two years ago, we moved 45 minutes away and tried several groomers closer to home, but nothing compared to Legacy Grooming. They are absolutely worth the drive! Our dog always comes home looking great, smelling fresh, and most importantly, happy. The staff is kind, professional, and genuinely cares about every pet they care for. We’re so grateful for the love and attention they give him at every visit. Knowing he is in such good hands gives us true peace of mind. ❤️" - Hally B.
3. "They are the sweetest people! They are super easy to work with on scheduling and always try to get us in even last minute sometimes. My puppies (mini Aussie doodles) always look and smell soooooo good." - Lindsey P.
4. "We took Zoe to Legacy Grooming for the first time today, and it was a great experience. The staff were incredibly helpful in giving our cocker spaniel a perfect summer cut. They took the time to explain how short the trim would be and made sure we were comfortable with it. When we picked her up, she looked adorable and was clearly happy. Overall, excellent service — we’ll definitely be back!" - Ellaztre B.
5. "I’ve tried a lot of groomers over the years, but this is the first place I’ve truly been happy with. Everyone is incredibly friendly, and Kari always does an amazing job with my dog Finnegan—even when I ask for unique requests like his signature mohawk, he comes out looking perfect every time. I couldn’t be happier and would highly recommend them to anyone looking for a great grooming experience." - Kaitlin T.
6. "We have been customers of Legacy Pet Grooming for nearly 15 years! They take such great care of our husky, Nelly and it was Bailey before that! I live nearly 40 mins away from them but their attention to detail makes it worth the drive every time. They are quick and have such a high quality of work I haven’t been able to find anyone else to do something close! 10/10 would recommend you trust them with your fur babies!" - Hilary C.
7. "We had a wonderful experience at Legacy Pet Grooming with our cat. The staff was friendly, patient, and handled our cat with great care. Grooming a cat isn’t always easy, but they made the process smooth and stress-free. Our cat came home looking clean, well-groomed, and comfortable. The team was professional, attentive, and clearly loves animals. We truly appreciate the excellent service and will definitely be back. Highly recommend Legacy Pet Grooming to anyone looking for quality care for their cat!" - Dwayne C.
8. "This is one of the best grooming experiences I’ve ever had for my dog! They had appointments available at times before/after work. They asked exactly what I wanted and promptly called me to come pick my dog up. She has never been groomed this well. 10/10 recommend coming here! And it’s a family-owned business, even better!!!" - McKenzie H.
9. "I can’t say enough kind things about Legacy Grooming! I’ve taken my dogs twice and both times they’ve come out looking and smelling great. Only took 2 hours for both dogs. The staff is very friendly and accommodating, and to top it off, they’re also reasonably priced! Thanks for taking good care of my babies!" - Belma R.
10. "We love Legacy Groomers. Blu and Bear look so good after their time at Legacy! They are treated like royalty whenever I take them in. And the best thing is it is always the same people taking care of them. Not like the chain stores where you never know who will be there on any given day." - Joe

## Services
- Source: Google review tags (Google profile has no Services list and Yelp has no Services Offered list)
- List: Cat grooming, Dog haircut, Goldendoodle trims
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
http://legacygrooming.com/ (redirects via HTTP 302 to http://www.legacygrooming.com; queue listed https://legacygrooming.com/)
Weaknesses of current site:
- Broken HTTPS / SSL: https://legacygrooming.com/ fails TLS handshake completely (connection dropped / timeout) and https://www.legacygrooming.com/ throws an SSL hostname mismatch certificate error (serves *.homestead.com cert). Only loads over unencrypted HTTP.
- Ancient Homestead SiteBuilder layout: Built on Homestead SiteBuilder with Netscape 4 era code (font_styles_ns4.css), fixed absolute-positioned 1170px-1400px desktop layout, and no mobile viewport meta tag (broken on phones).
- Broken navigation & page errors: Top-nav "Promotions" link (/files/Promotion.html) returns HTTP 404; Contact Us page (/files/ContactUs.html) has the wrong page title ("Grooming Services"); CSS references /~media/elements/LayoutClipart/undefined.
- Performance & conversion gaps: Loads 36 Google Fonts in one render-blocking stylesheet; no online booking or inquiry form (phone-only "By Appointment only"); no embedded reviews or social links.

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/Legacygrooming
- Page name: Legacy Grooming Mckinney
- Category: Pet Groomer
- Description: Dog & cat grooming facility
- Phone: (469) 631-0929
- Address: 5261 McKinney Ranch Pkwy, McKinney, TX, United States, 75070-6831
- Rating text: MISSING
- Logo source: fb-logo-source.jpg (200px)
- Cover photo: none

## Yelp business (from Yelp scrapers)
- Page link: https://www.yelp.com/biz/legacy-grooming-mckinney-3
- Rating: 3.9 from 171 Yelp reviews
- Categories: Pet Groomers, Pets, Pet Services
- Phone: (469) 631-0929
- Hours: Mon closed, Tue-Fri 7:00 AM-4:00 PM, Sat 8:00 AM-4:00 PM, Sun closed
- Services Offered: MISSING
- Specialties: For all issues that involve your pet, you want to ensure that you are getting a fantastic service. Well, if you want to be sure that you have gone to the most helpful pet groomers in town, then you ought to be sure to swing on by Legacy Grooming. You will be sure to find all of the most effective pet-related services here. Regardless of the style you may want for your beloved pet, you can rest easy knowing that all of our expert pet groomers will be able to handle all of your pet's unique and individual needs. For all issues involving your little guy, you simply will not find another pet grooming service in the area that will have nearly as much collective experience as the experts here at Legacy Grooming do. You have decided to find the perfect spot to go when your pet needs to get touched up. Well, you simply cannot go wrong by partnering with the experts here at Legacy Grooming. If you are in the McKinney area of Texas, or anywhere in the surrounding cities, then you ought to only consider Legacy Grooming for all of your pet grooming service needs. It is time to get your pet the absolute perfect cut, we are the ones to trust. While fur does indeed grow back, that can take a while, so you want to be sure that you are getting exactly what you want the first time around. Well, here at Legacy Grooming you will be getting exactly what you want, whatever it may take in order to do so. You can trust the skilled and professional pet groomers here at Legacy Grooming...
- History: Legacy Grooming opened the first location in Plano over 10 years ago! We have always been family owned and operated. The Frisco location has been pampering pets for almost 2 years now. We received many requests for a location in Mckinney so we decided to give it a go! We couldn't be happier with the enormous fur family we have become over the years and we are so excited to continue to grow!
- Established in: 2005
- Owner: Kari L. (Manager) — "Over 10 years ago, Kari new she could provide a better grooming service and experience for pets than the large chain pet stores. So she and her husband saved up every penny to open their own little shop. Now, 10 years later, she is a successful mother to 3 children, 4 fur kids, and 3 wonderful pet salons!"
- Service area: McKinney, TX
- Search appearances: 2,452 (within 15 mi for Pet Groomers; popularity note: "33 people want to know about Legacy Grooming recently") (pitch notes only, never on the page)
- Related search tags: Dog Nail Trim, Livestock Veterinary Care, Dog Nail Clipping, Cat Grooming, Shih Tzu Groomer, Golden Retriever Breeders, Affordable Dog Teeth Cleaning, Mobile Vet, Yorkie Groomer, Low Cost Veterinary, Mobile Haircut, Rent A Dog, Dog Grooming, Veterinarians, Self Dog Wash, Free Puppies, Goldendoodle Groomer, Groomer, Mobile Groomer, Yorkie Rescue, Doodle Groomer, Cat Nail Trim, Veterinary Clinic, English Bulldog Breeder (pitch notes only)
- Amenities / attributes: Accessible parking near entrance, ADA-compliant main entrance
- Menu / pricing: MISSING

## Reviews (Yelp, up to 10, 5-star with text only)
1. "I'm new to McKinney and this was the first grooming place I brought my dog and I haven't gone elsewhere. Normally Kerry is the one who grooms my dog and she does an extremely excellent job! I always pay cash including tip and I'm always asked if I want a bandanna and cologne (free) for my pup. Yes, please! I'm a very pleased customer." - Liz O.
2. "Always do an excellent job with my two big labradoodles! They are fast, thorough and never give me a hard time about matting, etc." - Jessica L.
3. "They did great! This was my first time coming here and they did amazing with my dog. Recommend" - Shannon D.
4. "My Shiba Inu is extremely picky, but they do an amazing job with her! I highly recommend this place" - Cori C.
5. "Wesson's first time at the groomers and they did such an amazing job! He smells great, his nails were cut and filed perfectly, and his coat is extremely soft. This may have been his first time at Legacy Grooming, but it was the first of many visits to come!" - Kat S.
6. "They did a great job in grooming my dog. He's very strong and doesn't much like to be groomed. However, the groomers were able to handle him and provide a great service." - Mariana P.
7. "Best groomer ever! I have struggled to find a good groomer in the area for my Pomeranian and they did a fantastic job! Very friendly staff! We will be coming back" - Marie G.
8. "I take 2 Maine Coons to Legacy Grooming. If you need a Cat Whisperer, he is there. They accommodate all my requests and the cats look beautiful. I'm impressed. Cats aren't always, almost never over thrilled about grooming. I drop them off, don't worry and pick up 2 professionally styled cats." - Patrice B.
9. "If I could give Legacy Grooming 100 out of 5 stars, I would!!! I spent2yrs after moving to Texas trying groomers. I took our dogs all over McKinney, Allen, Plano & Frisco trying to find a groomer who could SAFELY AND PROPERLY handle TRULY deshedding winter coated dogs before I found Legacy Grooming. I love that the owners are husband & wife and that they are the ones grooming dogs too so it's not just a rotating door of 'lightly experienced people who wash dogs' but experienced owners & a very small staff who remember you, your dogs and most importantly your dogs personality. We have been seeing them for almost 4yrs and have brought in a total of 11 dogs. 5 of my own dogs and 6 foster dogs. PERSONAL DOGS & with winter coats 3 of the 5 of my dogs are winter and/or long coats that require special attention and should NEVER, for the health and safety of their coat, be trimmed or shaved. EVER. 2 Siberian Huskies and a Great Pyrenees Which multiple previous groomers 'who specialized in winter coats' suggested be done. So finding Legacy Grooming was heaven sent bc I HATE hair (ya I know) & waisting money on poorly de-shed dogs was super frustrating. They also took care of my senior dog with amazing care. At about 8-9yrs old grooming can become very hard because of the stress on the dog so they were amazing about scheduling him on quieter week day appointments so it would be less stressful, and though we have lost our oldest pup since, I'll always be so grateful to them for handling him care bc I was always so dang fearful of trimming an older dogs nails especially since he had black nail beds. FOSTER RESCUE DOGS Because we had had such amazing experiences with our personal dogs once we started fostering I had a chat with the owners about bringing in my foster dogs for just basic washes and nail trims. Not so much bc they needed it but bc it is so important to get dogs acclimated to those services so as they grow older their fur-ever homes would have an easier time continuing them. Thankfully they have amazingly good prices so I was able to do that for our fosters. Of course just like our personal dogs, when I picked them up, there were zero signs of fear or anxiety which means they were on the right path for the future thanks to Legacy's entire staff. This is definitely my fur-EVER groomer!" - Tara C.
10. "I can't say enough good things about Legacy Grooming! I have a nervous dog and the staff are so patient with him. My pup always comes home looking and smelling amazing! You can tell they truly care about the animals they work with. Highly recommend for anyone looking for a skilled and compassionate groomer!" - Lori B.

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- google-01.jpg - 1500px wide
- google-02.jpg - 1500px wide
- google-03.jpg - 1500px wide
- google-04.jpg - 2000px wide
- google-05.jpg - 1500px wide
- google-06.jpg - 2000px wide
- google-07.jpg - 1500px wide
- google-08.jpg - 720px wide

Facebook (fb-photos/, up to 20):
- fb-01.jpg - 960px wide
- fb-02.jpg - 960px wide
- fb-03.jpg - 720px wide
- fb-04.jpg - 540px wide
- fb-05.jpg - 405px wide
- fb-06.jpg - 960px wide
- fb-07.jpg - 768px wide
- fb-08.jpg - 770px wide
- fb-09.jpg - 768px wide
- fb-10.jpg - 562px wide
- fb-11.jpg - 720px wide

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- yelp-01.jpg - 750px wide
- yelp-02.jpg - 563px wide
- yelp-03.jpg - 750px wide
- yelp-04.jpg - 750px wide
- yelp-05.jpg - 750px wide
- yelp-06.jpg - 750px wide
- yelp-07.jpg - 750px wide
- yelp-08.jpg - 750px wide
- yelp-09.jpg - 750px wide
- yelp-10.jpg - 750px wide
- yelp-11.jpg - 750px wide
- yelp-12.jpg - 750px wide
- yelp-13.jpg - 652px wide
- yelp-14.jpg - 750px wide
- yelp-15.jpg - 849px wide
- yelp-16.jpg - 750px wide
- yelp-17.jpg - 665px wide
- yelp-18.jpg - 750px wide
- yelp-19.jpg - 563px wide
- yelp-20.jpg - 750px wide
- yelp-21.jpg - 1000px wide
- yelp-22.jpg - 750px wide
- yelp-23.jpg - 750px wide
- yelp-24.jpg - 750px wide
- yelp-25.jpg - 750px wide
- yelp-26.jpg - 750px wide
- yelp-27.jpg - 750px wide
- yelp-28.jpg - 750px wide
- yelp-29.jpg - 750px wide
- yelp-30.jpg - 563px wide
- yelp-31.jpg - 750px wide
- yelp-32.jpg - 750px wide
- yelp-33.jpg - 750px wide
- yelp-34.jpg - 1000px wide
- yelp-35.jpg - 750px wide
- yelp-36.jpg - 750px wide
- yelp-37.jpg - 1000px wide
- yelp-38.jpg - 750px wide
- yelp-39.jpg - 750px wide
- yelp-40.jpg - 750px wide

## Research notes
- **Suspected Google listing error (Hours):** Google Business Profile lists **Thursday "7 AM to 2 AM"** (almost certainly an AM/PM typo for 4 PM or 2 PM) and **Friday "Closed"**, whereas both Yelp and the business's own website state **Tue-Fri 7:00 AM-4:00 PM, Sat 8:00 AM-4:00 PM, Sun-Mon Closed** (website states "We are OPEN Tuesday-Saturday By Appointment only"). Keep the erroneous Google Thu "7 AM to 2 AM" off the mockup page and flag this hours discrepancy as a pitch talking point.
- **Source conflicts:**
  - **Business name:** Google lists "Legacy Pet Grooming", Facebook lists "Legacy Grooming Mckinney", and Yelp & the website list "Legacy Grooming". Google is primary ("Legacy Pet Grooming").
  - **Suite number:** Google ("Ste 200") and website ("#200") include the suite number; Facebook and Yelp omit the suite number at 5261 McKinney Ranch Pkwy, McKinney, TX 75070.
  - **Website URL / SSL:** Google and Facebook list `http://legacygrooming.com/`, Yelp lists `http://www.legacygrooming.com`, and the queue listed `https://legacygrooming.com/`. HTTPS is completely broken on the apex domain (TLS handshake drops) and throws a hostname mismatch cert error (`*.homestead.com`) on `www`.
- **Facebook match confirmed:** https://www.facebook.com/Legacygrooming ("Legacy Grooming Mckinney") matches exact street address (5261 McKinney Ranch Pkwy, McKinney, TX 75070), exact phone ((469) 631-0929), and website (legacygrooming.com). Email listed on Facebook: legacygrooming@aol.com. Page has 225 followers, 83 check-ins, price range `$$`, no cover photo, and no Facebook rating text.
- **Yelp match confirmed:** https://www.yelp.com/biz/legacy-grooming-mckinney-3 ("Legacy Grooming") matches exact street address, exact phone ((469) 631-0929), and website (http://www.legacygrooming.com). Claimed listing. Note: Yelp History & Owner bio reference opening over 10 years ago with Plano, Frisco, and McKinney locations (established 2005); website says "pampering pets for over 20 years!".
- **Google profile attributes (extra context):** Identifies as Latino-owned and women-owned; Onsite services; Wheelchair accessible entrance and parking lot; accepts credit cards, debit cards, and NFC mobile payments.
- **Missing fields:** Google Services list, Yelp Services Offered, Yelp menu/pricing, Facebook rating text, Facebook cover photo. (Website /files/Servicemenu.html mentions "Spa Bath" and meta description mentions dog/cat ear cleaning & nail trims, but Services section strictly uses Google review tags per fallback order.)
- **Photo curation & strength:** Saved 60 resized JPEGs total (8 Google 720-2000px wide, 11 Facebook 405-960px wide, 40 Yelp 563-1000px wide, plus 1 fb-logo-source.jpg at 200px). Google photos are high-resolution (mostly 1500-2000px wide) and include both groomed dogs and a lion-cut cat — strong enough for hero and main sections. Skipped Google stock/storefront/small shots, 9 Facebook flyers/holiday graphics/memes/watermarked show proofs/near-duplicates, and Yelp complaint screenshots, paw-pad complaint shots, text banners, stock photos, and storefront-only shots.
- **Apify runs:** All 5 actors (`compass/crawler-google-places`, `automation-lab/facebook-pages-scraper`, `memo23/facebook-photos-scraper`, `nice_dev/yelp-reviews-scraper`, `pro100chok/yelp-scraper`) succeeded on the first attempt with no captchas or errors.

---

# PART 2: DESIGN (filled by designer, leave blank during research)

## Brand
- Status of brand: default (H1 B1 C1)
- Header font in use: Marcellus 400
- Body font in use: Proza Libre 400, 500, 600
- Colors in use: primary #22357C, accent #F29C40 (hero wall #A9D2E4, picture frames #1D2233, tint #EAF4F8). Source: palette C1
- Corner radius: 4px
- Logo: none, use wordmark (manual/ is empty; fb-logo-source.jpg is a 200px stock-style photo of a hound and a kitten, not a logo, and is not used)

## Style options (Morgan picks one of each on the review page)
- H1: Marcellus 400 | Flared letters like an engraved nameplate under a framed portrait. It suits the word Legacy without feeling stiff.   H2: Abril Fatface 400 | Thick-and-thin poster letters, the loudest option. Reads like an old shop window.   H3: Viga 400 | A sturdy, friendly sans with no fuss. The most casual, neighborhood-shop direction.
- B1: Proza Libre 400/500/600 | A sans with slightly flared strokes that echo Marcellus, and wide open letters that read well on a phone.   B2: Golos Text 400/500/600 | Plain and compact, made for screens. Stays out of the way of a loud heading like Abril Fatface.   B3: Gelasio 400/500/600 | A Georgia-style book serif for a warmer, storybook feel. Balances the blocky Viga.
- C1 Shop wall: primary #22357C, accent #F29C40 (text on it #2A1706), heading #182657, text #2C3448, muted #535E78, page #FFFFFF, tint #EAF4F8, line #C9DEE7, hero wall #A9D2E4 (hero text #14204A), picture frames #1D2233, overlay rgb(169 210 228 / 0.7) | The sky-blue wall in their grooming room with its black picture frames, the groomer's royal-blue shirt for the dark areas, and a button in the Pomeranian's orange.
- C2 Walnut and rug blue: primary #40261A, accent #A9C1F2 (text on it #18233F), heading #3A2116, text #3A302B, muted #6A5A52, page #FFFFFF, tint #F1F0F3, line #DAD6DA, hero wall #40261A (hero text #FFFFFF), picture frames #C9A27C, overlay rgb(48 28 18 / 0.72) | The dark wood floor and blue diamond rug under the lion-cut cat. The darkest, most formal of the three.
- C3 Husky on the lawn: primary #26472B, accent #F2A0B4 (text on it #351420), heading #1E3A23, text #2E3A30, muted #536056, page #FFFFFF, tint #EFF5E8, line #D3E0C8, hero wall #C7DEAA (hero text #17301C), picture frames #4A3627, overlay rgb(199 222 170 / 0.7) | Fresh lawn green, weathered-fence brown frames and the pink of the husky's tongue. The most outdoorsy and cheerful.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md (lowest: C1 5.80, C2 5.79, C3 5.95). Hero text sits on the plain wall color, never on a photo: C1 9.76, C2 13.91, C3 9.80.
- Each palette also sets --color-wall and --color-frame (hero background and picture frames). In C1 and C3 the hero is light with dark text, so --color-on-hero is meant for the wall color, not for --color-primary. --hero-overlay is defined but unused in this layout.
- Header options also set --h1-scale so the three fonts look the same size.

## Hero
- Headline: Dog and cat grooming in McKinney
- Subhead: Haircuts and trims at a family-owned shop on McKinney Ranch Parkway.
- Hero image: web/hero-pomeranian.jpg (from photos/google-05.jpg, 1500px, cropped and resized to 1200). Composition: photos beside the copy, not behind it. Three framed portraits hang on a sky-blue wall, like the framed pet pictures on the blue wall of their own grooming room (yelp-04, yelp-09). The two small frames are web/hero-lion-cut-cat.jpg (photos/google-06.jpg) and web/hero-husky.jpg (photos/google-07.jpg). Right of the copy from 810px up, above it on phones. The gallery repeats the frames.

## Page content
- Service areas: McKinney (Yelp lists only McKinney)
- Testimonials on page (1 to 2): Google review 7, "We had a wonderful experience at Legacy Pet Grooming with our cat. ..." - Dwayne C. (Google); Google review 4, "We took Zoe to Legacy Grooming for the first time today, and it was a great experience. ..." - Ellaztre B. (Google). Both quoted in full, word for word.

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: MISSING (footer uses Legacy Pet Grooming)
- License line: MISSING
- Email: legacygrooming@aol.com (Facebook, match confirmed; Google has none)
- Thumbtack: none found
- Trust stat 2: Since 2005 | family owned and operated (Yelp "Established in 2005" and Yelp History "We have always been family owned and operated". The first shop was in Plano, so nothing on the page says McKinney since 2005.)
- Trust stat 3: MISSING (Yelp is 3.9, under 4.5)
- Yelp icon: left blank (Yelp rating is under 4.0). Footer links: Facebook and Google.
- Hours on page: Sun and Mon closed, Tue-Wed 7 AM-4 PM, Sat 8 AM-4 PM (Google). Thu and Fri are left out because the Google entries look wrong (see Research notes).

Written by designer:
- Page title: Pet Groomer in McKinney, TX | Legacy Pet Grooming
- Page description: Family-owned dog and cat grooming at 5261 McKinney Ranch Pkwy in McKinney, TX. Call Legacy Pet Grooming at (469) 631-0929.
- Services heading: Cat cuts, dog cuts | and doodle trims
- Services on page: Cat Grooming, Dog Haircut, Goldendoodle Trims (Google review tags; the fourth card is hidden)
- Service blurbs: 1. Grooming for cats, including lion cuts. (customer photos google-06, yelp-39) 2. Tell us the style and length you want. (Google reviews 1, 4 and 8; Yelp specialties) 3. Trims for Goldendoodles. Labradoodles and Aussiedoodles come in too. (Google review 3, Yelp review 2) 4. MISSING
- About heading: A family business that grew by request
- About body: Kari and her husband saved up to open their own grooming shop, and the first Legacy opened in Plano. So many customers asked for one in McKinney that the family opened here too. It has always been family owned and operated. (Yelp History and Owner bio)
- Footer tagline: Family-owned dog and cat grooming in McKinney, TX.
- FAQ 1: Do you groom cats? | Yes. We groom both cats and dogs. (Google review tag; Facebook description "Dog & cat grooming facility")
- FAQ 2: Are you open on Saturdays? | Yes, from 8 AM to 4 PM. (Google hours)
- FAQ 3: How can I pay? | We take credit cards, debit cards and contactless mobile payments. (Google attributes)
- FAQ 4: Is the shop wheelchair accessible? | Yes. The entrance and the parking lot are both wheelchair accessible. (Google attributes; Yelp amenities)

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/lion-cut-cat-ruff.jpg (yelp-photos/yelp-39.jpg) | A brown tabby cat with a lion cut: short body, full ruff and fluffy tail 2. web/black-tan-dog-bandana.jpg (photos/google-02.jpg) | A black and tan dog with trimmed, rounded ears and an orange bandana 3. web/cream-doodle-bandana.jpg (yelp-photos/yelp-19.jpg, cropped to 500px, a little soft on large screens) | A curly cream-colored dog with a rounded haircut and a blue bandana 4. MISSING
- About: web/groomer-at-table.jpg (yelp-photos/yelp-37.jpg) | A smiling groomer sitting at a grooming table with a small white dog
- Gallery, up to 6 (each photo has its own alt text): web/sheepdog-grooming-table.jpg (fb-06), web/round-head-haircut.jpg (fb-07), web/long-haired-tabby.jpg (yelp-17), web/white-dog-bone-bandana.jpg (yelp-38), web/puppy-on-table.jpg (fb-01), web/white-curly-dog-car.jpg (google-01) | Dogs and a cat from the shop's own Facebook photos and customers' review photos
- Hero image description: A Pomeranian with a neatly rounded face looking at the camera
- Not used: photos/google-04.jpg (studio husky). It looks like a professional or stock portrait, so it isn't shown as this shop's work.

## Pitch notes (not on the page)
- What their web presence is missing: Their site, legacygrooming.com, only opens over plain HTTP. The secure address fails or shows a certificate warning. It's a fixed-width Homestead page with no phone layout, the "Promotions" link is a 404, and there's no form, online booking, reviews or social links. Google also shows wrong-looking hours: Thursday 7 AM to 2 AM and Friday closed.
- Hook to open with: "Google says you're open until 2 in the morning on Thursdays and closed on Fridays. Your own site says Tuesday through Friday, 7 to 4. How many Friday customers do you think that's costing you?"
- More talking points: They showed up in 2,452 Yelp searches for pet groomers within 15 miles. 339 Google reviews, including one from a customer of nearly 15 years who drives nearly 40 minutes. Ask for Kari (listed as Manager on Yelp; her bio says she and her husband started the business).
- Questions to ask in person:
  - What are the right hours for Thursday and Friday? The page leaves both days off until you confirm. Yelp and your website say 7 AM-4 PM. Was it a holiday-week change on Google?
  - Which name do you want: "Legacy Pet Grooming" (Google, used on the page) or "Legacy Grooming" (Yelp and your website)?
  - Are the Plano and Frisco shops still open and still yours? Yelp mentions three salons. Only McKinney is on the page.
  - When did the McKinney shop open? 2005 is when the business started in Plano.
  - Are you appointment only (your website says so)? Should the page say that, or offer online booking?
  - Is the woman in the About photo Kari, and is that the McKinney shop? Other Yelp photos show a room with sky-blue walls.
  - The Old English Sheepdog photos on your Facebook look like dog shows. Do you show or groom show dogs? That would be a strong story for the site.
  - Do you want baths, nail trims, ear cleaning or the "Spa Bath" from your website listed as services?
  - Would you rather the main button say "Book an appointment" than "Get Free Quote"?
  - Is legacygrooming@aol.com still checked?
  - Do you have a logo file? Facebook only has a small photo of a hound and a kitten.
