# Project: Headhunter Hairstyling — Website Redesign (v2, fresh start)

## The goal
Redesign https://www.headhunterhairstyling.com/ (a salon in downtown Pensacola, FL, open since 1978) so it looks and feels like a real, professionally built, premium business website: modern, aesthetic, luxurious, calm and confident. A visitor should be impressed within the first three seconds and always know what to do next (call the salon).

The old site is a bland Wix template: weak hierarchy, no clear call to action, small images, cluttered pages. Version 1 of our redesign was also bland and template-like. This version must clearly be better: stronger typography, generous spacing, confident photography, smooth motion, and a consistent premium feel on every page.

This is a school final project and may also be shown to the owner as a concept. Keep ALL real business information and ALL original images. Rewrite the copy and the presentation.

## Non-negotiable rules

### Stack and structure
- HTML + ONE CSS file. ZERO JavaScript: no <script> tags, no inline event handlers, no js folder. All interaction and motion is HTML/CSS only.
- Folder structure (do not change it):

      /views/        index.html, services.html, stylists.html, contact.html
      /css/          styles.css   (the only stylesheet)
      /images/       original images (+ /images/screenshots = reference only, never shown on the site)
      /files/        hair-removal-price.pdf
      /content-source.md   working notes (source of truth for content; created in Prompt 0)

- From a file in /views, paths are: ../css/styles.css, ../images/<name>, ../files/<name>. Links between pages stay in the same folder (index.html, services.html, stylists.html, contact.html). Never use absolute paths.
- css/styles.css: all reusable values live in :root at the top (colors, fonts, type scale, spacing scale, radii, shadows, easing, durations, container width, header height). Below that, organized sections with clear comment headers: reset, base, layout, header/nav, buttons, components, then one section per page, then motion, then reduced-motion.
- Mobile-first: base styles are for phones; use only min-width media queries (about 640px, 900px, 1200px). Must work from 320px to 1920px+ with no horizontal scroll.
- On small screens the nav becomes a hamburger menu, built with CSS only (a visually hidden checkbox + label). It must be keyboard accessible with a visible focus state, have an accessible label, and open a compact menu that expands from the floating pill with a smooth transition. Keep the page scrollable while open.
- Every page has: <html lang="en">, a unique <title> and meta description, one <h1>, a skip link, header/nav/main/footer landmarks.

### Truth rules (no fake content)
- Allowed: rewriting wording, restructuring sections, writing new headings and short microcopy, fixing spelling.
- Every business fact must come from /content-source.md (built from the old site's screenshots, live pages and the PDF). Prices, names, phone numbers, address and email must match exactly.
- NEVER invent: reviews, testimonials, star ratings, statistics, awards, certifications, years-of-experience numbers, business hours, prices, services, staff roles, "online booking", or anything the salon does not actually have. Where hours would go, use "Call us for current hours".
- Appointments are by phone only. The contact form is a plain HTML form that opens a Gmail compose window (GET to mail.google.com), no JavaScript.
- The note that all stylists are private contractors and prices may vary must stay visible on the Services page.
- Safe derived claims: "since 1978", "over four decades", "downtown Pensacola", "barbers and hairstylists on staff".

### Design system
- Palette: EXACTLY THREE colors on the whole site, defined once in :root. Start from these values and nudge only if needed for contrast:
  --cream: #F7F2E8 (warm ivory, page background and light text on dark)
  --deep: #0D3B3A (deep teal-ink, text, dark sections, header, footer)
  --gold: #CBB27A (champagne, accents, buttons, lines, highlights)
  This keeps the feel of the original teal-and-yellow brand, but luxurious. Any extra tint or shade must be derived from these three with color-mix() or alpha. No pure white, no pure black, no other hues anywhere. Never use gold as small text on cream (low contrast); gold is for buttons with deep text, lines, ornaments and text on deep.
- Typography: two families maximum, loaded with Google Fonts <link> tags (preconnect + display=swap) in each page's <head>:
  Display serif: "Cormorant Garamond" (headings; large, elegant; small uppercase labels with wide letter-spacing)
  Body/UI sans: "Inter"
  Use a fluid type scale with clamp(). Headings should be large and confident. Generous line-height for body text.
- Spacing: an 8px-based scale and generous section padding (about clamp(4rem, 10vw, 8rem)). Lots of white space. Consistent container width (about 1200-1280px) with side gutters.
- Shapes: pill buttons; cards with one consistent radius; arch-shaped or rounded photo frames; thin gold hairlines as dividers.
- Icons: crisp inline SVG icons for UI (menu, arrow, phone, pin, mail, check, social). Do not use emoji.
- Imagery: use ONLY the original files in /images. Never edit, recolor or overwrite them. Harmonize photos with the palette in CSS (a deep gradient overlay, optional grayscale/duotone with mix-blend-mode). Use aspect-ratio + object-fit: cover, width/height attributes, loading="lazy" below the fold, and meaningful alt text.
- Respect image resolution: never display an image wider than about 1.3x its natural pixel width. Design around what each image can handle (small stylist photos are used as small portraits, not big banners).
- Optional extra photos: only if truly needed, and only free-to-use images (Unsplash/Pexels/Pixabay), stored in /images/extra/ with the source noted in an HTML comment. Never required. The site must look great using only the originals.
- Motion (CSS only, everything inside @media (prefers-reduced-motion: no-preference)):
  page-load entrance animations with staggered delays; scroll-triggered reveals with animation-timeline: view() inside @supports so content is ALWAYS visible in browsers without support; a header that goes from transparent to solid deep as you scroll (animation-timeline: scroll(), with a solid fallback); smooth hover and focus transitions on links, buttons and cards (underline slides, button fill slides, card lift, image zoom inside overflow-hidden frames); a slow hero image zoom; a CSS-only marquee ticker. Animate transform and opacity only. Use the easing and duration tokens from :root. Disable everything when the user prefers reduced motion.
- Accessibility: contrast at least 4.5:1 for body text (3:1 for large text), visible :focus-visible styles, tap targets at least 44px, alt text on all images, logical heading order, labels on all form fields.

### Quality bar and references
The site should feel agency-built. Mood references the owner of this project likes:
- Silverclip salon: warm neutral palette, photo hero with dark overlay, pill buttons, soft icon cards.
- Salon Studio: very clean spacing, numbered service cards with "from $" prices.
- The Blonde Salon: editorial serif headings, bold full-width bands, marquee strip, strong portrait row, dark footer.
- Cleaning Canines: slim top info bar, photo hero with overlay and a row of small trust facts.
Borrow the polish, not the content. Do NOT copy their stats, reviews, packages or text.

Avoid the generic AI look: purple/blue gradients, emoji icons, everything centered, identical shadowed card grids, lorem ipsum, stock-template feel, cramped spacing, tiny text.

### Skills and tools
Before designing, check which Codex skills are installed (for example frontend-design, impeccable, anti-vibe-coding, web-design-guidelines) and follow the relevant ones. You may install other reputable, widely used skills that clearly help (official or well-known sources only) and report what you installed and from where.

## Working style
- Do only the scope of the current prompt. Do not touch pages or sections that the prompt does not mention.
- After each prompt, summarize in 5 lines or fewer and list any assumptions or open questions.
- If this folder is a git repo, commit at the end of every prompt with a message like "Prompt 2: home page". Never delete the user's images or the PDF.
- If you can run a browser or screenshot tool, check your work at 390px, 768px and 1440px wide before finishing.