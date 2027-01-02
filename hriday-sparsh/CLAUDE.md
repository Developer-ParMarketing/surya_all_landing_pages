# Surya Hriday Sparsh: cardiac landing page

A single landing page for the cardiac department of Surya Hospitals, Santacruz, Mumbai.
Main goal: visitors fill in the enquiry form.

## Files
- `index.html`: page structure and all copy
- `hriday-sparsh-logo.png`: logo used in the navbar. Do not recolour it
- `hriday-sparsh-logo-light.png`: same logo with white lettering, for the black footer
- `style.css`: full responsive styles. Colours, fonts and spacing are variables at the top

## How we work
- Plain HTML and CSS only. No frameworks. Ask before adding JavaScript.
- The user gives design changes one prompt at a time. Make only the change asked for.
- Do not rewrite the copy unless asked. It came from the content writer.

## Current design
Light, photo-led hospital page. Moderate heading sizes, compact spacing (`--section-space`). White page with gold as the lead colour. The user rejected abstract hero art (a wireframe heart, then a sun ring with lines), so keep real photography in the hero.

- Floating white header with scroll progress line and the button (no phone number, client request)
1. Hero: white with a gold glow; message left, tall rounded photo with a gold outline and 2 floating labels in the middle, form right, details strip below. The photo is hidden from 961px to 1180px and moves below the form on smaller screens
2. About: photo left; a conversation (`.talk`) right, with the 3 questions as visitor speech bubbles and the cardiac team reply
3. Services: three matching heart test cards (ECG, 2D echo, TMT), each an ivory `.test-screen` with a fine grid and a gold line drawing, then `.test-text`; then 2 cards side by side (Angioplasty, TAVI): title and text on top, `.stage` screen below. They stack only on phones (700px and below). The 3 steps play in a 14s CSS loop (`.play-*` classes, pale gold = body, gold lines = device). The pause button is a checkbox read with `:has()`. People who prefer reduced motion see the finished state
4. Family: heading and 3 points left, photo right opens up on scroll
5. Mid-page form: ivory panel with golden brush wave and gold ECG line, white form card
6. Doctors: 3 rounded cards with circular photo, corner circle, reg. no. pill and a bottom bar that grows on hover
7. Facilities: photo and 2 tiles in one row
8. First visit: one white panel with 3 line drawings (phone, calendar, heart with stethoscope) joined by one continuous line that draws itself on scroll
9. FAQs: open on click; the emergency answer always stays visible
10. Closing form: white glass panel over a gold glow
11. Footer: ivory panel with golden brush wave, closing form, 4 columns; disclaimer and copyright below

## Animation rules
- CSS only, no JavaScript: `animation-timeline: view()` inside `@supports` (section 6 of `style.css`). Browsers without support show the finished page.
- Add class `reveal` to make an element rise in on scroll.
- Use `overflow: clip`, never `overflow: hidden`, on parents of animated or sticky elements.
- Everything switches off for people who prefer reduced motion.

## Images
Photos are temporary Unsplash stock, loaded from images.unsplash.com. Replace with real hospital photos in an `images/` folder before going live. Never use stock faces for the named doctors.
Icons are SVG symbols at the top of `index.html`, viewBox 0 0 96 96, white shapes only; the tile is `.icon` in style.css. Designer's icons, do not redraw: `i-phone`, `i-emergency`, `i-chat` (doctor explains), `i-notes` (explained in simple words), `i-family`, `i-pin`, `i-clock`. Made to match: `i-visitor`, `i-care`, `i-ecg`, `i-medicine`, `i-mail`. New icons follow the same style: solid white, few details, thin cut lines, no outlines.

Reference site used earlier: https://surya-fertility.vercel.app/. Do not copy "24/7", reviews, ratings, years-of-experience stats or "free consultation" from it, because they break the content rules.

## Colour system
- White `#FFFFFF`: background of every section and card.
- Gold `#B8860B` (`--gold`): the only design colour (client request). Icon tiles, drawings, heartbeat lines, brand ring and waves, bullets, buttons, step numbers, headline accent, thin borders, soft glows. Button text on gold is white, as the client asked (contrast 3.25:1, so keep it semibold and never smaller than now). All text on gold is white.
- Icon tiles are flat gold with a thin frame (`--frame` is the gap) and a faint shadow. Button hover stays gold: it lifts and the glow grows. The logo and photos keep their own colours.
- Black `#1B1B1B`: text only. There are no dark areas on the page; the client rejected them.
- Ivory `--ivory`: only the mid-page form and footer panels, with the brand wave (`.brand-wave`). The client rejected black panels with blurry gradients. Softer shades are the brand gold with transparency (`--gold-soft`, `--gold-line`).
- Glow: blurred gold circles in `section::before`, low opacity. Glass: `--glass` with `backdrop-filter`, used on forms, hero labels, facility cards and the closing panel.

## Fonts
- Cormorant (`--font-heading`): titles only, weight 600 to 700. It looks small, so keep titles large (never below about 1.5rem).
- Poppins (`--font-body`): everything else, weights 400, 500 and 600.
- Both are loaded from the `fonts/` folder, not from Google.

## Content rules (from the content writer's NMC check)
- No superlatives, rankings, success rates, testimonials, offers, "24/7" or fear-led copy.
- Doctors in directory format only.
- Every button says "Request a consultation" (client request). Links go to the banner form, `#enquiry-form`.
- Show NABH only with certificate number and validity.

## Waiting for confirmation (never invent these)
- Registration numbers of Dr. Mehta, Dr. Siodia and Dr. Choksi
- Cardiologists: Dr. Haresh Mehta, Dr. Kayan Siodia, Dr. Nishit Choksi. The menu says "Cardiologists" (short, so it stays on one line)
- Cath lab, cardiac ICU and NABH details; full list of procedures
- Cardiac enquiry number, Clinical Establishment Registration No.
- Consent wording and privacy policy link
- Photos
- Where form entries are sent (forms currently use `action="#"` and send nothing useful)

Replace every `[TBC]`, `[Consent wording to be confirmed]` and `TODO` before going live.

## Manager's review (applied)
- Titles: the banner headline and "Have questions..." titles stay on two lines at most, at every size. Banner bullets stay on one line each.
- Brand assets, cut from the official logo, flyer and golden heart files: `images/brand-ring.webp` (ring and pulse, `--brand-ring`), `images/brand-wave.webp` (`.brand-wave`), `images/golden-heart.webp`. Use these, never invented hearts or waves. The old `#panel-wave` drawing is gone.
- Logo: `images/hriday-sparsh-logo-no-tagline.png`. The only tagline allowed by the brand book is the banner headline.
- Phone numbers are written `+91 22 6153 8999`. Never mix +91 and 022.
- Procedure illustrations play by themselves; steps 1, 2, 3 are radio buttons you can click, and the round button pauses and plays (CSS only).
- The closing form is the top part of the footer panel. The round Contact Us button is gone.
- Copy is short: one idea per line, a small title above each step.
- About photo: `images/doctor-listening.webp`, because the section is about listening. Family section: an open patient file (`.file`). The case number is crossed out by a heartbeat, and a photo (`.family-art`) is clipped to the page. It is `family-consultation.webp`; a spare drawn portrait is saved as `images/family-portrait.svg`. The golden heart is used only in the footer panel. Never use the same photo twice.
- Doctor cards: bold designation, bulleted qualifications, then the OPD schedule (`.opd`). To change timings, edit the words, the `is-open` days and `--from` / `--to` (24-hour clock, between 8 and 18).
- Spacing is compact on purpose (client request): `--section-space` is half the gap between sections. Fill a half-empty card by changing its layout, not by adding height. Facilities: photo with two slim cards beside it. Between 701 and 1080px the third doctor card runs the full width.
- One button style, `.btn`, everywhere. In forms it is as wide as the fields; in the header on phones it takes two lines.
- One corner radius, `--radius` (20px), for cards, photos, fields and buttons. Exceptions: circles, the designer's icon tiles, the small tail corner of speech bubbles, and the folder's tab corner.
- The Our Cardiologists section has no button (client request).
- Signature detail, from the brand ring and pulse: banner bullets are an open ring with a heartbeat tick; qualification bullets are one small heartbeat. Buttons stay plain gold (client request). The bullets are SVGs inside style.css, so their gold is written there as %23b8860b.
- General OPD timings: Monday to Saturday, 9 am to 5 pm (banner strip and footer).
