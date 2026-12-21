# Prospect: Good Dog Day Grooming & Spa

Status: RESEARCHED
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
