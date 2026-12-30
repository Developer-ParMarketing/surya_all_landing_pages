# Surya Hriday Sparsh: cardiac landing page

A single landing page for the cardiac department of Surya Hospitals, Santacruz, Mumbai.
Main goal: visitors fill in the enquiry form.

## Files
- `index.html`: page structure and all copy
- `hriday-sparsh-logo.png`: logo used in the navbar. Do not recolour it
- `style.css`: full responsive styles. Colours, fonts and spacing are variables at the top

## How we work
- Plain HTML and CSS only. No frameworks. Ask before adding JavaScript.
- The user gives design changes one prompt at a time. Make only the change asked for.
- Do not rewrite the copy unless asked. It came from the content writer.

## Current design
Light, photo-led hospital page. Moderate heading sizes, compact spacing (`--section-space`). White page with gold as the lead colour. The user rejected abstract hero art (a wireframe heart, then a sun ring with lines), so keep real photography in the hero.

- Floating white header with scroll progress line, emergency number and Contact Us
1. Hero: white with a gold glow; message left, tall rounded photo with a gold outline and 2 floating labels in the middle, form right, details strip below. The photo is hidden from 961px to 1180px and moves below the form on smaller screens
2. About: arched photo left; three questions light up on scroll
3. Services: ECG, 2D echo and TMT tiles in one row, then 2 cards side by side (angioplasty, TAVI). Hidden radio buttons (`.step-1` to `.step-3`) switch the illustration steps. Keep the inputs before the `<svg>` in each `.stage`, because the CSS depends on that order
4. Family: heading and 3 points left, photo right opens up on scroll
5. Mid-page form: rounded black panel with gold and maroon glow, dark glass form, glowing ECG line
6. Doctors: 3 rounded cards with circular photo, corner circle, reg. no. pill and a bottom bar that grows on hover
7. Facilities: photo and 2 tiles in one row
8. First visit: one white panel with 3 line drawings (phone, calendar, heart with stethoscope) joined by one continuous line that draws itself on scroll
9. FAQs: open on click; the emergency answer always stays visible
10. Closing form: white glass panel over a gold glow
11. Footer: rounded black panel with heading, round "Contact Us" button with rotating text, 4 columns; disclaimer and copyright below the panel

## Animation rules
- CSS only, no JavaScript: `animation-timeline: view()` inside `@supports` (section 6 of `style.css`). Browsers without support show the finished page.
- Add class `reveal` to make an element rise in on scroll.
- Use `overflow: clip`, never `overflow: hidden`, on parents of animated or sticky elements.
- Everything switches off for people who prefer reduced motion.

## Images
Photos are temporary Unsplash stock, loaded from images.unsplash.com. Replace with real hospital photos in an `images/` folder before going live. Never use stock faces for the named doctors.
Icons are SVG symbols at the top of `index.html`.

Reference site used earlier: https://surya-fertility.vercel.app/. Do not copy "24/7", reviews, ratings, years-of-experience stats or "free consultation" from it, because they break the content rules.

## Colour system
- White `#FFFFFF`: background of every section and card.
- Gold `#B8860B`: the main design colour. Buttons, icons, step numbers, headline accent, thin borders, soft glows. Button text on gold is white, as the client asked (contrast 3.25:1, so keep it semibold and never smaller than now). All text and icons on gold are white, across the whole site.
- Black `#1B1B1B`: text, and only these dark areas: the two procedure illustrations, the mid-page form panel, the footer panel.
- Maroon `#8B1538`: only the ECG lines, the emergency number in the navbar, the emergency icon under the hero, and a faint glow in the dark panels. The emergency FAQ card, facility icons and first-visit drawings are gold.
- No cream, grey or pink section backgrounds. Softer shades are the brand gold with transparency (`--gold-soft`, `--gold-line`).
- Glow: blurred gold circles in `section::before`, low opacity. Glass: `--glass` with `backdrop-filter`, used on forms, hero labels, facility cards and the closing panel.

## Fonts
- Cormorant (`--font-heading`): titles only, weight 600 to 700. It looks small, so keep titles large (never below about 1.5rem).
- Poppins (`--font-body`): everything else, weights 400, 500 and 600.
- Both are loaded from the `fonts/` folder, not from Google.

## Content rules (from the content writer's NMC check)
- No superlatives, rankings, success rates, testimonials, offers, "24/7" or fear-led copy.
- Doctors in directory format only.
- Button text is only: Get Information, Contact Us, View OPD Timings.
- Show NABH only with certificate number and validity.

## Waiting for confirmation (never invent these)
- Doctors' designations, qualifications, reg. nos. and OPD timings; spelling of Dr. Siodia's name
- Cath lab, cardiac ICU and NABH details; full list of procedures
- Cardiac enquiry number, general OPD timings, Clinical Establishment Registration No.
- Consent wording and privacy policy link
- White version of the logo for the black footer, and photos
- Where form entries are sent (forms currently use `action="#"` and send nothing useful)

Replace every `[TBC]`, `[Consent wording to be confirmed]` and `TODO` before going live.
