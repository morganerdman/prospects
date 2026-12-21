# Design rules

For anyone restyling `template.html` for a prospect. Locked items are what make the page convert and keep mockups fast. Free items are where each business gets its own look.

## Locked

**Section order**
1. Nav
2. Hero with trust stats
3. Services
4. About
5. Gallery
6. FAQ
7. Reviews
8. Service areas
9. Quote form
10. Footer

A section may hide when its data is missing. It never moves.

**CTAs**
- "Get Free Quote" is the main button in the nav, hero, services, about and footer. It opens the quote pop-up.
- The phone number sits next to the hero quote button and in the nav. It always dials.
- Wording, count and placement stay as they are.

**Mobile call bar**
- Fixed to the bottom, full width, on screens under 810px. Reads "Call (XXX) XXX-XXXX".
- The number must be easy to read against the button.

**Trust, reviews, services and areas**
- Trust stats: up to 3, under the hero buttons. Stat 1 is always the Google rating.
- Reviews: 1 or 2 real 5-star reviews from Google or Yelp (prefer Google), quoted exactly. Cards always show five stars.
- Services: up to 4 cards with photo, title and one line.
- Service areas: up to 4.

**Form**
- Name, phone, email, details. Name and phone are required.
- It sends nothing in a mockup, and the preview message stays.

**Mobile layout**
- One column, gallery two across, hamburger menu, tap targets at least 44px.
- Breakpoints stay at 810px and 1200px.

**Smooth scroll**
- Every menu and footer link glides to its section and stops just below the nav. Keep `scroll-behavior: smooth` and `scroll-padding-top` on `html`.
- Visitors whose device is set to reduce motion get an instant jump instead.

**Facts**
- Never invent stats, years, licenses, reviews or FAQ answers. Leave the token blank and the piece hides.
- Keep the `noindex` tag on every mockup.

## Free

**Colors:** every `--color-*` value and `--hero-overlay`. Check these pairs are readable (contrast of 4.5 or higher):
- on-primary on primary
- on-accent on accent
- text and muted on page and tint
- hero text on whatever it sits on (the photo with its overlay, or the page if the photo is beside the text; then `--hero-overlay` can be `transparent`)

**Fonts:** header, body, weights and letter spacing. Never Inter. Update the `@import` line with the font names.

**Radius:** one value, `--radius`. Cards and small tiles follow it.

**Hero composition:** text alignment, text width, height, photo crop, overlay strength, or photo beside the text instead of behind it. Keep the content order: license, headline, subhead, buttons, stats.

**Image treatment:** crops, aspect ratios, borders, tints, shadows.

**Small accent details:** dividers, eyebrow style, icon style, button arrow, star color, card shadows.

**Section heading wording:** headings like the gallery's "Our Work" can be rewritten to fit the business. The sections themselves and their order stay locked.

**Motion:** fades and rises only. Adjust timing and distance, or remove. Add nothing more complex.

Colors, fonts, radius and spacing live in the BRAND BLOCK at the top of the file. Hero composition, image treatment and accent details need small edits in the labelled CSS sections below it.
