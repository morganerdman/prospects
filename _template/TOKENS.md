# Tokens

`template.html` has 80 tokens. Every one maps to a field in `prospect-pack.md` (the copy in this folder, which adds the "Page copy" block).

## Filling rules
1. Copy `template.html` to the prospect's folder, with photos in `photos/` beside it. Image tokens take a path relative to the business folder, such as `web/hero.jpg` (or `.webp`/`.png` when the image needs transparency).
2. Replace every token. Nothing in double curly braces may remain.
3. For missing data, replace the token with nothing. `MISSING` also hides visible text and images, but blank is cleaner. Treat "none found" as blank.
4. Fill numbered tokens in order, with no gaps. Services, areas and gallery use item 1 to decide whether the section shows.
5. Escape special characters: `&` as `&amp;`, `"` as `&quot;`, `<` as `&lt;`.
6. Links need the full address, starting with `https://`.
7. Restyle in the BRAND BLOCK at the top of the file. Brand colors, fonts and radius come from the pack's Brand section. They are CSS values, not tokens.

"New" means the token did not exist in Framer.

## Identity

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `BUSINESS_NAME` | Identity: Display name | Framer token | **Required.** Shows as text when there is no logo |
| `LOGO_IMAGE` | Brand: Logo | New (Framer logo image) | Business name shows as text instead |
| `PHONE` | Identity: Phone | Framer token | Phone buttons, call bar and contact line hide |
| `PHONE_TEL` | Identity: Phone, as `+1` and 10 digits | Framer token | **Required whenever PHONE is filled**, or the buttons dial nothing |
| `EMAIL` | Page copy: Email | Framer token | Line hides |
| `ADDRESS` | Identity: Address. Blank for a "service area business" | New | Line hides |
| `MAP_QUERY` | Identity: Address, or City, State. URL-encoded, e.g. `Tucson%2C%20AZ` | New (Framer map slot) | Map hides |
| `BUSINESS_LEGAL_NAME` | Page copy: Legal name | Framer token | Business name is used instead |
| `COPYRIGHT_YEAR` | Year of the "pulled" date at the top of the pack | Framer token | Year is left out |

## Page meta

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `HOME_META_TITLE` | Page copy: Page title | Framer token | **Required.** Browser tab shows the file name |
| `HOME_META_DESCRIPTION` | Page copy: Page description | Framer token | Nothing visible changes |

## Hero and trust

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `HERO_HEADLINE` | Hero: Headline | Framer token | **Required.** Headline hides |
| `HERO_SUBHEAD` | Hero: Subhead | Framer token | Line hides |
| `HERO_IMAGE` | Hero: Hero image | New (Framer hero photo) | Solid primary color background |
| `HERO_IMAGE_ALT` | Page copy: Hero image description | Framer token | Nothing visible changes |
| `LICENSE_LINE` | Page copy: License line | Framer token | Line and its small rule hide |
| `TRUST_STAT_1_VALUE` | Reputation: Rating (the number) | Framer token | Stat hides with its star and label |
| `TRUST_STAT_1_LABEL` | Reputation: count, as "from N Google reviews" | Framer token | Number shows alone |
| `TRUST_STAT_2_VALUE` | Page copy: Trust stat 2, before the bar | Framer token | Stat hides with its label. If all three are blank, the divider hides too |
| `TRUST_STAT_2_LABEL` | Page copy: Trust stat 2, after the bar | Framer token | Value shows alone |
| `TRUST_STAT_3_VALUE` | Page copy: Trust stat 3, before the bar | Framer token | Stat hides with its label. If all three are blank, the divider hides too |
| `TRUST_STAT_3_LABEL` | Page copy: Trust stat 3, after the bar | Framer token | Value shows alone |

## Services

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `SERVICES_HEADING` | Page copy: Services heading, part 1 | Framer token | Part 2 shows alone. If both are blank, only "Our Services" shows |
| `SERVICES_HEADING_ACCENT` | Page copy: Services heading, part 2 | Framer token | Part 1 shows alone |
| `SERVICE_1_TITLE` | Services: service 1 | CMS: Services, Title | **Whole section hides**, with its nav and footer links |
| `SERVICE_1_CARD_BLURB` | Page copy: Service blurb 1 | CMS: Services, Card Blurb | Line hides |
| `SERVICE_1_IMAGE` | Page copy: Service photo 1 | New, from CMS: Services, Thumbnail Image | Card shows text only |
| `SERVICE_1_THUMBNAIL_ALT` | Page copy: Service photo 1 description | CMS: Services, Thumbnail Alt | Nothing visible changes |
| `SERVICE_2_TITLE` | Services: service 2 | CMS: Services, Title | Card and its nav and footer links hide |
| `SERVICE_2_CARD_BLURB` | Page copy: Service blurb 2 | CMS: Services, Card Blurb | Line hides |
| `SERVICE_2_IMAGE` | Page copy: Service photo 2 | New, from CMS: Services, Thumbnail Image | Card shows text only |
| `SERVICE_2_THUMBNAIL_ALT` | Page copy: Service photo 2 description | CMS: Services, Thumbnail Alt | Nothing visible changes |
| `SERVICE_3_TITLE` | Services: service 3 | CMS: Services, Title | Card and its nav and footer links hide |
| `SERVICE_3_CARD_BLURB` | Page copy: Service blurb 3 | CMS: Services, Card Blurb | Line hides |
| `SERVICE_3_IMAGE` | Page copy: Service photo 3 | New, from CMS: Services, Thumbnail Image | Card shows text only |
| `SERVICE_3_THUMBNAIL_ALT` | Page copy: Service photo 3 description | CMS: Services, Thumbnail Alt | Nothing visible changes |
| `SERVICE_4_TITLE` | Services: service 4 | CMS: Services, Title (4th slot added) | Card and its nav and footer links hide |
| `SERVICE_4_CARD_BLURB` | Page copy: Service blurb 4 | CMS: Services, Card Blurb (4th slot added) | Line hides |
| `SERVICE_4_IMAGE` | Page copy: Service photo 4 | New, from CMS: Services, Thumbnail Image (4th slot added) | Card shows text only |
| `SERVICE_4_THUMBNAIL_ALT` | Page copy: Service photo 4 description | CMS: Services, Thumbnail Alt (4th slot added) | Nothing visible changes |

## About

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `ABOUT_HEADING` | Page copy: About heading | Framer token | "About Us" and the paragraph remain |
| `ABOUT_BODY` | Page copy: About body | Framer token | **Whole section hides** |
| `ABOUT_IMAGE` | Page copy: About photo | New (Framer about image) | Text takes the full row |
| `ABOUT_IMAGE_ALT` | Page copy: About photo description | New | Nothing visible changes |

## Gallery

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `GALLERY_1_IMAGE` | Page copy: Gallery, photo 1 | New (Framer gallery photos) | **Whole section hides**, with its nav and footer links |
| `GALLERY_2_IMAGE` | Page copy: Gallery, photo 2 | New (Framer gallery photos) | Photo drops out and the grid closes up |
| `GALLERY_3_IMAGE` | Page copy: Gallery, photo 3 | New (Framer gallery photos) | Photo drops out and the grid closes up |
| `GALLERY_4_IMAGE` | Page copy: Gallery, photo 4 | New (Framer gallery photos) | Photo drops out and the grid closes up |
| `GALLERY_5_IMAGE` | Page copy: Gallery, photo 5 | New (Framer gallery photos) | Photo drops out and the grid closes up |
| `GALLERY_6_IMAGE` | Page copy: Gallery, photo 6 | New (Framer gallery photos) | Photo drops out and the grid closes up |
| `GALLERY_IMAGE_ALT` | Page copy: Gallery description | Framer token | Nothing visible changes |

## FAQ

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `FAQ_1_QUESTION` | Page copy: FAQ 1, question | New (hard-coded in Framer) | That item hides. If no item is complete, the section hides |
| `FAQ_1_ANSWER` | Page copy: FAQ 1, answer | Framer token | That item hides. If no item is complete, the section hides |
| `FAQ_2_QUESTION` | Page copy: FAQ 2, question | New (hard-coded in Framer) | That item hides. If no item is complete, the section hides |
| `FAQ_2_ANSWER` | Page copy: FAQ 2, answer | Framer token | That item hides. If no item is complete, the section hides |
| `FAQ_3_QUESTION` | Page copy: FAQ 3, question | New (hard-coded in Framer) | That item hides. If no item is complete, the section hides |
| `FAQ_3_ANSWER` | Page copy: FAQ 3, answer | Framer token | That item hides. If no item is complete, the section hides |
| `FAQ_4_QUESTION` | Page copy: FAQ 4, question | New (hard-coded in Framer) | That item hides. If no item is complete, the section hides |
| `FAQ_4_ANSWER` | Page copy: FAQ 4, answer | Framer token | That item hides. If no item is complete, the section hides |

## Reviews

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `REVIEW_1_TEXT` | Page content: Testimonials, pick 1 (quote from Reviews) | New (replaces the Elfsight widget) | Card hides. If both are blank, the section hides |
| `REVIEW_1_NAME` | Page content: Testimonials, pick 1 (First L.) | New (replaces the Elfsight widget) | Quote shows without a name |
| `REVIEW_2_TEXT` | Page content: Testimonials, pick 2 (quote from Reviews) | New (replaces the Elfsight widget) | Card hides. If both are blank, the section hides |
| `REVIEW_2_NAME` | Page content: Testimonials, pick 2 (First L.) | New (replaces the Elfsight widget) | Quote shows without a name |
| `REVIEW_FUNNEL_URL` | Identity: GBP link | Framer token | "Leave Us A Review" button hides |

## Service areas

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `AREA_1_TITLE` | Page content: Service areas, city 1 | CMS: Areas, Title | **Whole section hides**, with its nav and footer links |
| `AREA_2_TITLE` | Page content: Service areas, city 2 | CMS: Areas, Title | City hides everywhere |
| `AREA_3_TITLE` | Page content: Service areas, city 3 | CMS: Areas, Title | City hides everywhere |
| `AREA_4_TITLE` | Page content: Service areas, city 4 | CMS: Areas, Title (4th slot added) | City hides everywhere |

## Footer

| Token | Pack field | Came from | When empty |
|---|---|---|---|
| `FOOTER_TAGLINE` | Page copy: Footer tagline | Framer token | Line hides |
| `SOCIAL_FACEBOOK_URL` | Links: Facebook | Framer token | Icon hides |
| `SOCIAL_GOOGLE_URL` | Identity: GBP link | Framer token | Icon hides |
| `SOCIAL_YELP_URL` | Links: Yelp | Framer token | Icon hides |
| `SOCIAL_THUMBTACK_URL` | Page copy: Thumbtack | Framer token | Icon hides |
| `HOURS_SUN` | Hours: Sun | Framer token | Day hides. If all seven are blank, the column hides |
| `HOURS_MON` | Hours: Mon | Framer token | Day hides. If all seven are blank, the column hides |
| `HOURS_TUE` | Hours: Tue | Framer token | Day hides. If all seven are blank, the column hides |
| `HOURS_WED` | Hours: Wed | Framer token | Day hides. If all seven are blank, the column hides |
| `HOURS_THU` | Hours: Thu | Framer token | Day hides. If all seven are blank, the column hides |
| `HOURS_FRI` | Hours: Fri | Framer token | Day hides. If all seven are blank, the column hides |
| `HOURS_SAT` | Hours: Sat | Framer token | Day hides. If all seven are blank, the column hides |

## Framer items not carried over

| Framer item | Why |
|---|---|
| `ELFSIGHT_ID` | Live review widget, replaced by static review cards |
| `GHL_FORM_URL` | Live form embed, replaced by a preview form |
| CMS: Services and Areas, Slug | No detail pages in a mockup, so links jump to the section |
| CMS: Services, Active and Order; Areas, Order | Fill order and blanks do this job |
