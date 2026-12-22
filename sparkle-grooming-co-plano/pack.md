# Prospect: Sparkle Grooming Co.

Status: BUILT
QA attempts: 0
Live mockup: https://morganerdman.github.io/prospects/sparkle-grooming-co-plano/

Home page mockup for a pitch. Public sources only, pulled 2026-12-21.
Anything unverified is marked MISSING. Do not invent stats, years, or license claims.
Google is the primary source. Facebook and Yelp only fill fields Google is missing. Conflicts go in Research notes, never silently picked.
Anything that looks like an error (e.g. "Open 24 hours" on one day only, a phone number from another state) is flagged in Research notes and kept off the page.

---

# PART 1: RESEARCH (filled by research bot)

## Identity (Google Business Profile)
- Display name: Sparkle Grooming Co.
- Google category: Pet groomer
- Phone: (469) 884-6828
- City, State: Plano, TX
- Address: 3400 Preston Rd Ste 245, Plano, TX 75093
- GBP link: https://www.google.com/maps/search/?api=1&query=Sparkle%20Grooming%20Co.&query_place_id=ChIJmdpvuswjTIYRvr7E3AN4NxY

## Hours (Google)
MISSING (Google lists no hours; the profile shows "Opens Feb 15". Yelp lists Mon-Sat 8:00 AM-6:00 PM, Sun 9:00 AM-6:00 PM, but see Research notes: the salon has not opened yet.)

## Reputation (Google)
- Rating: MISSING (no Google rating; 0 Google reviews)

## Reviews (Google, up to 10, 5-star with text only)
None (0 Google reviews; the salon is listed as opening Feb 15).

## Services
- Source: MISSING (Google profile has no Services list, Yelp Services Offered was not found, and there are no Google review tags)
- List: MISSING (the location website lists K9 Hygiene / The Essentials, Salon-Style Grooming (Haircut, Trim, Blow-Out), A-La-Care treatments and Bundles; see Research notes. Not used because the website is not in the fallback order.)
Fallback order: Google profile Services list, then Yelp Services Offered, then Google review tags.

## Website
https://sparkledogcare.com/texas/plano/plano (Google's website field; same URL as the queue). HAS A CURRENT SITE: this is the Plano location page of Sparkle Grooming Co., a national dog grooming franchise (Sparkle Grooming Corp., founded 2022, 500+ licenses awarded across 25+ states per its own press stories). Not skipped: CLAUDE.md has no rule to skip franchises, and petsuites-mckinney (a national chain) was researched the same way.
Notable / weak points:
- Corporate franchise template shared by every Sparkle salon, so the content is brand-wide (Founders Sale memberships, Guest Pass, national "Stories + News" about Trinity, Chesterfield and Chicago openings, a "Want to own a Sparkle? Franchise" promo). Little is specific to the Plano team or salon.
- Not open yet: the hero says "Opening Soon" and pushes Founding Memberships ("Join before we open"). Google says "Opens Feb 15".
- Empty phone in the breadcrumb: the page header breadcrumb shows "Phone:" with a blank `tel:` link and no number.
- No reviews or testimonials on the page (none exist yet on Google or Yelp).
- Booking is through the corporate portal (booking.sparkledogcare.com login / founders membership signup), not a simple local booking form.
- Loads fine and fast (HTTP 200, ~0.4 s, HTTPS OK, mobile viewport present, mobile layout renders cleanly).

## Facebook page (from page scraper)
- Page link: https://www.facebook.com/sparkleplano
- Page name: Sparkle Grooming Co. (Plano)
- Category: Pet groomer
- Description: Not your average dog groomer. Wellness-focused hygiene + salon-style grooming, open 7 days a week✨
- Phone: (469) 557-2404
- Address: 3400 Preston Road, Suite 245, Plano, TX 75093
- Rating text: MISSING
- Logo source: fb-logo-source.jpg (1080px)
- Cover photo: fb-cover.jpg (1773px)

## Yelp business (from Yelp scrapers)
- Page link: https://www.yelp.com/biz/sparkle-grooming-co-plano
- Rating: MISSING (0 Yelp reviews)
- Categories: Pet Groomers, Pets, Pet Services
- Phone: (469) 557-2404
- Hours: Mon-Sat 8:00 AM-6:00 PM, Sun 9:00 AM-6:00 PM (special hours: Dec 24 8 AM-5 PM, Dec 25 closed, Dec 31 8 AM-5 PM). Likely planned hours, since the salon is not open yet.
- Services Offered: MISSING (not returned by the Yelp scrapers; direct fetch of the Yelp page got HTTP 403)
- Specialties: A better way to care for your dog's skin, coat, ears, nails, and teeth. (Yelp specialties text is brand copy about focusing on external health essentials and affordability)
- History: At Sparkle, we're not your average dog groomer. We believe quality grooming should be simple, affordable, and stress free, keeping your pup clean, healthy, and happy. Our wellness-focused, salon-style services are tailored to every breed and need, with flexible same or next-day appointments available seven days a week. We use safe, eco-friendly products that are gentle on your pup and kind to the planet, and we're proud to be AKC S.A.F.E Salon Certified, giving you peace of mind with every visit. Beyond grooming, we're committed to giving back. A portion of every membership supports local K9 service programs, rescues, and rehoming efforts, helping dogs and their families thrive in our community and beyond.
- Established in: 2026
- Owner: David F. (Business Owner, per Yelp). Bio: "At Sparkle, every day is about creating a great experience for both our pups and their people. We take pride in offering consistent, high-quality care in a positive, stress-free environment and it shows in every wagging tail."
- Service area: Dallas, TX 75248; Dallas, TX 75252; Dallas, TX 75287; Plano, TX 75024; Plano, TX 75075; Plano, TX 75093
- Search appearances: 2988 (within 15 mi for Pet Groomers) (pitch notes only, never on the page)
- Related search tags: MISSING (pitch notes only)
- Amenities / attributes: Accessible parking near entrance, ADA-compliant main entrance, No steps or stairs, Offers military discount, Open to All
- Menu / pricing: MISSING on Yelp (website: memberships The Essentials $45/mo (reg $55), Essentials+ $60/mo (reg $75), Unlimited $110/mo (reg $135); Salon-Style Haircut $60, Trim $35, Blow-Out $30; The Essentials non-member $65; A-La-Care add-ons $10-$25; Guest Pass $45)

## Reviews (Yelp, up to 10, 5-star with text only)
None (0 Yelp reviews).

## Photos
All saved photos are resized to max 2000px wide (JPEG ~85) to keep the repo light.
Google (photos/, up to 8):
- google-01.jpg - 2000px wide
- google-02.jpg - 2000px wide
- google-03.jpg - 1280px wide
- google-04.jpg - 2000px wide
- google-05.jpg - 2000px wide
- google-06.jpg - 2000px wide
- google-07.jpg - 2000px wide
- google-08.jpg - 2000px wide

Facebook (fb-photos/, up to 20):
- fb-01.jpg - 1280px wide
- fb-02.jpg - 1280px wide
- fb-03.jpg - 1365px wide
- fb-04.jpg - 2000px wide
- fb-05.jpg - 1365px wide
- fb-06.jpg - 1280px wide
- fb-07.jpg - 1365px wide
- fb-08.jpg - 1280px wide
- fb-09.jpg - 2000px wide

Yelp (yelp-photos/, up to 40 best work photos, capped at 1000px by Yelp):
- yelp-01.jpg - 666px wide
- yelp-02.jpg - 1000px wide
- yelp-03.jpg - 666px wide
- yelp-04.jpg - 1000px wide
- yelp-05.jpg - 1000px wide
- yelp-06.jpg - 667px wide
- yelp-07.jpg - 666px wide

## Research notes
- **Franchise / chain flag:** Sparkle Grooming Co. (sparkledogcare.com) is a national dog grooming franchise run by Sparkle Grooming Corp. (founded 2022; its April 2026 press story says it passed 500 licenses awarded across 25+ states). The Plano page is a corporate location microsite with its own Plano Facebook/Instagram/TikTok accounts (sparkleplano). CLAUDE.md does not say to skip franchises, so this was fully researched and set RESEARCHED, the same as petsuites-mckinney. The local operator is probably a franchisee (Yelp lists owner "David F."), and the website is corporate-managed, which matters for pitching. Morgan may want to decide whether franchise locations are worth a walk-in.
- **Not open yet:** Google shows "Opens Feb 15" (no year given; presumably Feb 15, 2027), the website hero says "Opening Soon", and the Plano Facebook page posted on Nov 21, 2026: "We're still under construction". No reviews on Google, Facebook or Yelp.
- **Phone conflict (three different numbers):** Google lists (469) 884-6828. Facebook (Plano), Yelp and directory listings (golocal247, iBegin) list (469) 557-2404. The website's "Call Us" link dials (469) 915-5110, while the website breadcrumb shows "Phone:" with no number. Google is primary for Identity, but the mismatch should be confirmed with the owner.
- **Hours:** Google lists none. Yelp lists Mon-Sat 8 AM-6 PM, Sun 9 AM-6 PM plus holiday special hours, and Facebook says "Open now", even though the salon is still under construction. Treat Yelp hours as planned hours.
- **Facebook match confirmed:** https://www.facebook.com/sparkleplano ("Sparkle Grooming Co. (Plano)") matches the street address (3400 Preston Road, Suite 245, Plano, TX 75093) and website (sparkledogcare.com/texas/plano/plano); it is also linked from the Plano website. 10 followers. Email 28003@sparkledogcare.com matches the website. The corporate brand page https://www.facebook.com/sparklegroomingco/ (website points to the Arizona SanTan Village salon, phone (480) 351-1800) is NOT the Plano page and was not used. Yelp's Facebook field links to that corporate page. The Facebook price range shows "££" (pounds symbol), a Facebook display error.
- **Yelp match confirmed:** https://www.yelp.com/biz/sparkle-grooming-co-plano ("Sparkle Grooming Co.") matches the name, address (3400 Preston Rd, Plano, TX 75093), phone (469) 557-2404 and website. Claimed listing, 0 reviews, 8 photos. Found by direct alias lookup; a keyword search for "Sparkle Grooming Co" in Plano, TX did not return it.
- **Website team section (hidden):** the HTML contains a hidden "Meet the Team" section (class hidden-sec, not shown on the page) listing Diana K., Tiffany C., Kortni S. and Shay M., but every bio is Diana's Colorado text ("Diana also see's clients at: Sparkle Grooming Co. (Boulder) / (Arvada)"). Placeholder content, not used.
- **Services:** none of the fallback sources has a services list (no Google Services, Yelp Services Offered not found, no reviews so no review tags). The website menu: K9 Hygiene memberships (wellness exam, bath, teeth brushing, ear cleaning, nail clipping, paw + sanitary cleanup, blow-dry + brush), Salon-Style Grooming (haircut, trim, blow-out), A-La-Care treatments (nail grind, nail painting, facials, moisturizers, etc.) and Bundles.
- **Photos:** all photos are brand-wide Sparkle stock/marketing shots of groomers and dogs in Sparkle salons, not photos of the Plano salon (still under construction). The same set repeats across Google, Facebook and Yelp. Google: 25 images returned (26 counted); skipped a "GUEST PASS 45" promo graphic, the Sparkle logo, a close-up scissors/nail crop, a Street View thumbnail of the shopping center, duplicates and near-duplicates; kept 8. Facebook: 23 photos returned; skipped 8 "Founders Sale" text graphics, 3 logo graphics, 2 cover images and 1 logo-overlay shot; kept 9. Yelp: 8 photos; skipped the logo; kept 7. Hero candidates: Google photos are 1280-2000px wide. The Facebook logo is the Sparkle wordmark on dark gray (1080px); the cover is a brand photo of a golden retriever with a "© 2025 Sparkle Grooming Corp." credit (1773px).
- **Apify runs:** compass/crawler-google-places, automation-lab/facebook-pages-scraper, memo23/facebook-photos-scraper and pro100chok/yelp-scraper succeeded. nice_dev/yelp-reviews-scraper succeeded but returned 0 items (0 Yelp reviews). The first Facebook page scraper call was rejected for a wrong input field name and rerun successfully. The Facebook logo/cover URLs from the page scraper were 200px/960px thumbnails; larger versions (1080px, 1773px) were fetched from the same Facebook CDN URLs by dropping the thumbnail size parameter.
- **Missing:** Google hours, Google rating/reviews, Google Services list, Yelp rating/reviews, Yelp Services Offered, Yelp related search tags, Facebook rating.

---

# PART 2: DESIGN (filled by designer, leave blank during research)

## Brand
- Status of brand: default (H1 B1 C1)
- Header font in use: Fustat 800 (hero headline, wordmark) and 600 (section headings, cards, FAQ), tracking -0.03em
- Body font in use: Geist 400, 500, 600
- Colors in use: primary #30323D (Sparkle logo slate), accent #2B44C8 (cobalt, from the bath sprayers in their photos), heading #1F2029, tint #F0F2F7. Source: palette C1
- Corner radius: 14px (cards 21px, hero photo 28px)
- Logo: none, use wordmark (manual/ is empty; fb-logo-source.jpg was used only as a color reference and is not on the page). The wordmark has a small four-point sparkle after it, drawn in CSS, as a nod to the stars in their logo.

## Style options (Morgan picks one of each on the review page)
- H1: Fustat 800/600 | A round, sturdy geometric sans in the spirit of the bold Sparkle logotype, so the page feels like the brand without borrowing the logo; heavy enough to carry a short headline.   H2: Hedvig Letters Serif 400 | A crisp, slightly quirky serif with one confident weight: the salon-and-spa direction, more like a boutique than a bath station.   H3: Coiny 400 | Plump, bubbly letters like soap suds: the playful bath-day direction, best with the Bubble bath palette.
- B1: Geist 600/500/400 | Clean, even and precise, like a well-kept salon: a calm grotesk that lets the rounder Fustat headings do the talking and stays crisp on a phone.   B2: IBM Plex Sans 600/500/400 | A little more character, with slightly squared curves and open letters; a crisp, modern partner for Hedvig Letters Serif.   B3: K2D 600/500/400 | Softly rounded and friendly with a hint of handwriting; pairs with Coiny without getting childish.
- C1 Slate and cobalt: primary #30323D (text on it #FFFFFF), accent #2B44C8 (text on it #FFFFFF), heading #1F2029, text #33353F, muted #565968, page #FFFFFF, tint #F0F2F7, line #D6DAE6, on-hero #1F2029, overlay transparent | The slate gray of the Sparkle logo with the cobalt blue of the bath sprayers in their own photos. Crisp and clinical in a good way: it reads clean, like a fresh tub, and keeps the page on-brand for a franchise.
- C2 Bubble bath: primary #45275F (text on it #FFFFFF), accent #C2306E (text on it #FFFFFF), heading #36194D, text #3A3040, muted #625869, page #FFFFFF, tint #F6F0FA, line #E4D8EE, on-hero #36194D, overlay transparent | Deep plum with a raspberry button and a pale lilac wash, like a lavender shampoo and a tub full of bubbles. The most playful and boutique of the three, and the one that leans into the "sparkle".
- C3 Eucalyptus spa: primary #1D453E (text on it #FFFFFF), accent #E3B565 (text on it #2A2116), heading #173A34, text #2E3634, muted #53605C, page #FFFFFF, tint #EDF3F0, line #D3E1DB, on-hero #173A34, overlay transparent | Eucalyptus green with a warm sand button, the colors of a day spa. Calm and grown up, it puts the wellness side (skin, coat, eco-friendly products) ahead of the bath-day fun.
- All three pass 4.5:1 on every pair in DESIGN-RULES.md (lowest: C2 on-accent/accent 5.33, C3 muted/tint 5.85). Hero text sits on the white page beside the photo, never on it, so the overlay is transparent in all three. C3's sand accent is only used behind dark text and for decoration (sparkles, focus ring).
- Suggested pairings: H1 + B1 + C1 (on-brand and clean), H2 + B2 + C3 (day spa), H3 + B3 + C2 (bath-day fun).
- Fonts were checked against every other pack and this run's shared claims list: none of the six is used by any other business. All six verified on npm under @fontsource/. Inclusive Sans was tried first for B1 and dropped because its slashed zeros made the address and phone number look like code.

## Hero
- Headline: Wellness-first dog grooming in Plano
- Subhead: Hygiene care and salon-style grooms at 3400 Preston Road, opening February 15. Same or next-day appointments, seven days a week.
- Hero image: web/hero-golden-retriever-on-table.jpg (from photos/google-06.jpg, 2000x3000, cropped 4:5, saved at 1280px). Composition: bright and clean like their salon photos: the copy sits on the white page and the photo stands beside it (above it on phones) in a tall rounded frame, with a pair of cobalt sparkles over its corner. No trust stats show (see Page copy), so the hero ends at the buttons.

## Page content
- Service areas: Plano, Dallas (Yelp service area: ZIPs 75024, 75075 and 75093 are Plano; 75248, 75252 and 75287 are Dallas. Only two cities, so only two show; confirm.)
- Testimonials on page (1 to 2): none. There are 0 Google reviews and 0 Yelp reviews, so the reviews section hides. The "Leave Us A Review" link is filled with the Google profile for when reviews arrive.

## Page copy
Leave a line blank or write MISSING and that piece disappears from the page. Never guess.

Facts, only if publicly verified (Google first, then Facebook / Yelp):
- Legal name: Sparkle Grooming Co. (display name; the franchisor Sparkle Grooming Corp. is not this operator)
- License line: MISSING
- Email: 28003@sparkledogcare.com (Facebook page, matches the website; Google has none)
- Thumbtack: none found
- Trust stat 1: MISSING (no Google rating, 0 Google reviews; Yelp rating not substituted because the business has a Google listing)
- Trust stat 2: MISSING (Yelp "Established in 2026" left off: the salon hasn't opened and Google says it opens Feb 15, presumably 2027, so "Since 2026" would mislead)
- Trust stat 3: MISSING (no Yelp rating)

Written by designer:
- Page title: Dog Grooming in Plano, TX | Sparkle Grooming Co.
- Page description: Wellness-focused dog hygiene and salon-style grooming on Preston Road in Plano, TX, opening February 15. Call (469) 884-6828.
- Services heading: Hygiene care and salon-style | grooming for every breed
- Service blurbs: 1. Dog Grooming: Wellness-focused care for your dog's skin, coat, ears, nails and teeth, plus salon-style grooming tailored to every breed and need, with safe, eco-friendly products. (One card only: Google has no Services list, Yelp Services Offered wasn't found and there are no review tags, so the only source in the fallback order is the Google category "Pet groomer". The website menu (K9 Hygiene, Salon-Style Grooming, A-La-Care, Bundles) isn't in the fallback order and stays off. Blurb facts: Yelp specialties and history, Facebook description. The single card is laid out wide (photo beside text) so it doesn't sit alone in a grid.)
- About heading: Not your average dog groomer (their own line, from the Facebook description and Yelp history)
- About body: Sparkle Grooming Co. is a wellness-focused dog grooming salon at 3400 Preston Road in Plano, opening February 15. We look after your dog's skin, coat, ears, nails and teeth, with salon-style services tailored to every breed and safe, eco-friendly products that are gentle on your pup. A portion of every membership supports local K9 service programs, rescues and rehoming efforts. (Google address and opening date; Yelp specialties and history. "AKC S.A.F.E. Salon Certified" from the Yelp history is left off: it is brand-wide copy and the Plano salon isn't open yet, so it can't be checked; see questions. Owner David F. kept to pitch notes.)
- Footer tagline: Wellness-focused hygiene and salon-style grooming, open seven days a week. (Facebook description)
- FAQ 1: When does the salon open? | We open on February 15 at 3400 Preston Rd, Suite 245, in Plano.
- FAQ 2: What are your hours? | Monday to Saturday 8 AM to 6 PM, and Sunday 9 AM to 6 PM. Same or next-day appointments are available seven days a week.
- FAQ 3: Do you offer a military discount? | Yes, we offer a military discount.
- FAQ 4: Is the salon easy to get into? | Yes. There's accessible parking near the entrance, an ADA-compliant main entrance and no steps or stairs.
- FAQ sources: 1. Google ("Opens Feb 15", no year, so none is given). 2. Yelp regular hours (Google has none; Research notes call them planned hours, not an error) and Yelp history (same or next-day, seven days). 3. Yelp amenities. 4. Yelp amenities.
- Hours on page: Mon-Sat 8 AM–6 PM, Sun 9 AM–6 PM (Yelp regular hours, shown as the planned hours with the opening date in the hero, about and FAQ). Yelp's holiday special hours (Dec 24, 25, 31) left off: they imply the salon is open now, and it is still under construction.
- Phone on page: (469) 884-6828 (Google). Facebook and Yelp list (469) 557-2404 and the website dials (469) 915-5110; Google wins per the conflict rule, see questions.
- Links on page: Google profile (footer icon; "Leave Us A Review" is hidden with the reviews section), Facebook (sparkleplano, the Plano page, not the corporate page), Yelp.

Photo picks (path + short description; a photo can be reused):
- Services: 1. web/service-grooming-bath.jpg (photos/google-01) | A groomer rinsing a happy black dog in a stainless steel bathtub
- About: web/about-groomer-with-doodle.jpg (fb-photos/fb-09) | A smiling groomer with long braided hair holding a black and white doodle in a stainless steel tub
- Gallery, up to 6: web/gallery-1-doodle-in-tub.jpg (photos/google-02), web/gallery-2-face-trim.jpg (fb-photos/fb-05), web/gallery-3-husky-on-table.jpg (photos/google-05), web/gallery-4-towel-dry.jpg (photos/google-04), web/gallery-5-mastiff-in-tub.jpg (yelp-photos/yelp-02, 1000px, gallery only), web/gallery-6-nail-trim.jpg (fb-photos/fb-03) | Dogs being bathed, towel-dried, trimmed and pampered by Sparkle groomers
- Hero image description: A golden retriever standing on a grooming table, looking at the camera, while a groomer in a black uniform steadies him
- Photo notes: every photo is a Sparkle brand marketing shot from other salons (the Plano salon is still under construction), and the same set repeats across Google, Facebook and Yelp (google-03 = fb-09 = yelp-05, google-04 = fb-04, google-05 = yelp-03, google-06 = fb-07, fb-02 = yelp-06, fb-03 = yelp-07, fb-05 = yelp-01). Picks avoid repeats. fb-cover.jpg left off (it carries a "© 2025 Sparkle Grooming Corp." credit). Gallery heading: "Fresh from the tub"; FAQ heading: "Good to know before your first visit".

## Pitch notes (not on the page)
- What their web presence is missing: The only site is the corporate franchise microsite (sparkledogcare.com/texas/plano/plano): brand-wide copy, national news and a franchise sales promo, with almost nothing about the Plano salon or its team. Its header breadcrumb shows "Phone:" with an empty link, its Call Us button dials (469) 915-5110, Google lists (469) 884-6828 and Facebook/Yelp list (469) 557-2404: three numbers for one salon. The hidden "Meet the Team" section is Colorado placeholder copy (Diana's Boulder/Arvada bio repeated four times). Booking goes through the corporate portal login. Not open yet (Google: "Opens Feb 15"), with 0 reviews on Google, Yelp and Facebook, no Google hours and no Google services list. Already 2,988 Yelp search appearances (within 15 mi for Pet Groomers) with no local page to land on. Every photo online is brand stock, not the Plano salon. This is a franchise, so the website may be controlled by corporate: confirm before pitching a full site.
- Hook to open with: "You've shown up in almost 3,000 Yelp searches before you've even opened, and right now those people find three different phone numbers for you. Here's a Plano page with one number, your hours and opening day, ready for February 15."
- Questions to ask in person:
  - Is David F. the franchise owner for Plano? Does the franchise agreement let you run your own local website, or does Sparkle corporate control it?
  - Which phone number is right: (469) 884-6828 (Google), (469) 557-2404 (Facebook and Yelp) or (469) 915-5110 (website Call Us)? The mockup uses the Google number.
  - Is February 15 (2027) still the opening date? Do you want the opening date front and center until then?
  - Are Mon-Sat 8 AM-6 PM and Sun 9 AM-6 PM the hours you'll open with? Yelp also shows holiday hours for this December; should those come off until you open? Google has no hours yet.
  - Google says "Sparkle Grooming Co." and Facebook says "Sparkle Grooming Co. (Plano)". Which name should the page use?
  - Confirm service areas: the mockup lists Plano and Dallas (from your Yelp ZIP codes). Add Richardson, Addison or Carrollton?
  - Will the Plano salon be AKC S.A.F.E. Salon Certified at opening? It's in your Yelp description; it would go on the page once confirmed.
  - Which services should get their own cards (K9 Hygiene memberships, salon-style haircut/trim/blow-out, A-La-Care add-ons, bundles)? Google has no services list yet, so the mockup shows a single grooming card. Want prices and the founding membership offer on the page?
  - Can you send photos of the Plano salon and team once it's built? Everything online now is brand stock from other salons.
  - Do you have the Sparkle logo as an SVG or large PNG, and is a franchisee allowed to use it on a local site?
  - Who should get the 28003@sparkledogcare.com emails, and should the quote form go to the corporate booking portal instead?
