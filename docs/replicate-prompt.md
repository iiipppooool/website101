# Prompt for rebuilding this website for a new brand

There are two versions. Use **Version A** if the new session can see this GitHub repository: it copies the real code, so the result matches exactly. Use **Version B** only if it can't: it describes the site from scratch, so expect it to be close, not identical.

Before pasting either one, fill in everything in `[SQUARE BRACKETS]` in the brief at the top.

---

## Version A (recommended): copy the real code

Start a new Claude Code session with the repository `iiipppooool/website101`, branch `claude/focused-tesla-fwrlow`, attached. Then paste:

```
This repository is a finished multi-page marketing website for a fictional company called Engramyx. I want a new website for a different brand that copies it exactly: same structure, same design system, same animations, same loading screen and page transitions, same interactive diagrams, same forms and backend. Only the brand, product and words change.

THE NEW BRAND
- Name: [BRAND NAME]
- Domain: [DOMAIN, e.g. brand.com]
- What the product is, in one sentence: [ONE SENTENCE]
- Tagline for the home page hero: [TAGLINE]
- The 6 product capabilities, in escalating order: [1] [2] [3] [4] [5] [6]
- Tone: [e.g. calm, premium, slightly unsettling / friendly / luxury]
- Accent colour: [HEX, or "keep the pale cyan #a5eef8"]
- Warning colour: [HEX, or "keep the red #ff4034"]
- What the hero particle shape should form: [e.g. a human head / a car / a planet / keep the head]
- Pages to keep: [list, or "all of them"]
- Pages to drop: [list, or "none"]

HOW TO DO IT
1. First read the whole codebase: every HTML page, assets/css/style.css, assets/css/pages.css, every file in assets/js, the api folder, vercel.json and README.md. Tell me in a short list what each page and script does before you change anything.
2. Create a new branch called [BRANCH NAME]. Do not change the original Engramyx content on its own branch.
3. Keep, unchanged in behaviour:
   - the shared engine in assets/js/main.js: nav with "More" dropdown, mobile menu, footer, waitlist modal, Lenis smooth scroll, the page-wipe loading screen and route transitions, custom cursor with synapse trail, split-text reveals, scroll reveals, counters, live ticker, one-frame glitch words, magnetic buttons, card glow, accordions, form validation and saving, reduced-motion support
   - the design tokens in style.css (only swap colours if I gave new ones), fonts, spacing, easing curves and every micro-interaction
   - the home page structure: particle canvas hero that assembles into a shape and reacts to the mouse, marquee, scroll-scrubbed manifesto, stats, pinned horizontal capabilities section with mini animated visuals, pinned exploded 3D product reveal, testimonials, explore grid, closing call to action
   - the scroll-telling page with the pinned SVG camera that follows one object along a path with a progress rail
   - the interactive phone mockups with working toggles, waveform player and settings screens
   - the canvas wireframe 3D body/object rig with highlightable regions and a joystick-driven remote console
   - the products page with interactive technical drawings, hotspots, a placement diagram and a comparison table
   - the quiz with a downloadable 1080x1920 result card, pricing toggle, partners advert player, login page, admin page, legal page, 404
   - the api folder: form saving to Upstash Redis, the key-protected admin list with lockout, Stripe Checkout donations
   - SEO: canonical URLs, Open Graph and Twitter tags, share image, JSON-LD, sitemap.xml, robots.txt
4. Change: every brand name, product name, tagline, piece of copy, number, testimonial, person, place, date, form option, email address, domain, the hero particle shape, the share image, the favicon and the README. Write all new copy yourself in the tone I gave. Nothing from Engramyx (memory, Lattice, Guardian, Motor Link, Dr Voss, Site 4 and so on) may be left anywhere unless I asked to keep it. When you finish, search the whole project for every old name and show me there are no matches left.
5. Adapt the diagrams to the new product rather than deleting them: the particle shape, the exploded product layers, the scroll-telling journey, the 3D rig and the technical drawings should all show [BRAND]'s product.
6. Test it like the original was tested: run a local server, load every page at 1440x900, at 390x780 on a mobile viewport, and with reduced motion on. Report any console error and any horizontal overflow, fix them, and show me screenshots of the home hero, the product reveal, the scroll-telling page and the 3D rig.
7. Commit and push to the new branch. Then tell me exactly what to set in Vercel: the Upstash database, ADMIN_KEY or admin code, STRIPE_SECRET_KEY, Analytics, and the domain.

Keep one rule from the original: every form must say plainly how the visitor's details are used, and the login page must never ask for a password.
```

---

## Version B: rebuild from a description (no access to the code)

Paste this into a new session with an empty repository:

```
Build a multi-page marketing website for a company called [BRAND NAME] ([DOMAIN]). [ONE SENTENCE ABOUT THE PRODUCT]. Tone: [TONE]. It should feel like a real, premium, Apple-level company site. Plain HTML, CSS and vanilla JavaScript with no build step, deployable to Vercel as-is, with Vercel serverless functions in /api.

PAGES (separate HTML files, clean URLs via vercel.json "cleanUrls": true, shared nav and footer injected by one main.js)
Home, How it works, Products, The App, [FEATURE PAGE], Pricing, Safety, About/Careers, Quiz, Partners (for advertisers), Login, Contact, Support (donations), Legal (privacy and terms), Admin (hidden), 404.
Nav: logo, 5 main links, a "More" dropdown with the rest, "Log in" text link, a solid "Join the waitlist" button. On mobile, a two-line burger that animates to an X and opens a full-screen menu that clips down from the top.

DESIGN SYSTEM
- Near-black background #060809, panels #0a0d0f and #101416, text #e8eef0, muted #86939a, faint #4d575c, hairlines rgba(255,255,255,0.09) and 0.16.
- One cold accent [ACCENT, default #a5eef8] and one warning colour [WARNING, default #ff4034] used rarely.
- One page uses a clinical light theme: background #f5f6f6, white cards, text #0a0d0f.
- Headings in Space Grotesk 500 with tight negative letter-spacing; body in Inter; small labels in a monospace font, 10 to 11px, uppercase, wide letter-spacing, with a small glowing dot before eyebrows.
- Huge display headings using clamp(), lots of whitespace, thin 1px lines, 16px card radius, 100px pill buttons.
- Easing: cubic-bezier(0.22,1,0.36,1) for most motion, cubic-bezier(0.65,0,0.35,1) for wipes.
- No emoji, no stock photos of faces, no gradient blobs.

LOADING SCREEN AND PAGE TRANSITIONS
- The html element starts with class "is-loading": a full-screen near-black panel covers the page with the brand name in small spaced monospace capitals in the centre. When fonts are ready (or after 900ms at most) the panel scales away vertically.
- Clicking any internal link plays the same panel wiping in from the bottom (0.6s), then navigates. Same-page anchors smooth-scroll instead. Handle the browser back cache (pageshow).

GLOBAL INTERACTIONS
- Lenis 1.1.14 smooth scrolling, one requestAnimationFrame loop that other scripts subscribe to.
- Custom cursor on fine pointers: a small dot plus a lagging ring (mix-blend-mode difference) that grows over links, and a canvas trail that leaves faint lines with short branching "synapse" lines and dots that fade out.
- Headings split into words that slide up from a mask with staggered delays when they enter the viewport; other blocks fade and rise.
- Counters that count up with an ease-out when visible; a live "[THING] today" ticker that keeps increasing.
- Chosen unsettling words glitch for a single frame every few seconds (colour split, skew, swapped text).
- Buttons: a fill that slides up from the bottom on hover, an arrow that slides out and back in, a magnetic pull towards the cursor, a press scale. Cards: a radial glow that follows the cursor and a small lift.
- Nav hides on scroll down, returns on scroll up, gets a blurred background after scrolling.
- Full prefers-reduced-motion support: every animation has a static fallback.

HOME PAGE
1. Full-screen hero: a canvas of 800 to 1,500 particles that drift, then slowly assemble into [SHAPE] on the right, connected by faint lines to near neighbours (use a spatial grid). Particles push away from the mouse. A pulsing marker with a labelled call-out appears on one point of the shape. Scrolling dissolves it. Headline "[TAGLINE]" with the second half muted, a short lede, two buttons, and a live ticker plus a "Scroll" cue at the bottom.
2. A marquee strip of short facts.
3. A manifesto paragraph whose words light up one by one as you scroll, then four animated stats.
4. A pinned horizontal-scroll section: an intro card then six capability cards, each with its own small animated visual, a counter "01 / 06" and a progress bar.
5. A pinned product reveal: the product drawn as four stacked SVG layers that tilt into 3D, separate into an exploded view, highlight one layer at a time in sync with a list of parts, then close back up.
6. Testimonials, an Explore grid of cards linking to the other pages, and a closing call to action with an inline email form.

OTHER SIGNATURE PIECES
- How it works: a 700vh pinned section with a full-screen SVG world; a glowing dot travels along one long path through four scenes ([SCENE 1] to [SCENE 4]) while the viewBox "camera" follows it, step text swaps, a clickable side rail fills, and a timer counts up. A final step runs the path in reverse in the warning colour.
- The App: four phone mockups (notch, status bar, scrollable screens) with a searchable timeline whose rows expand, working toggles with limits and locked items, a canvas waveform player with scrubbing and an intensity slider, and a settings screen with a confirmation sheet and toasts.
- [FEATURE PAGE]: a canvas-drawn wireframe 3D figure built from rings around bones, rotating slowly and draggable, with selectable regions that light up and a call-out label; plus a remote console with a draggable joystick (keyboard accessible), preset programmes that animate the figure, live vitals and a scrolling command log.
- Products: tabs for four models, each with an animated technical drawing (top view and section, dimension lines, numbered hotspots that explain parts), a cutaway placement diagram with flowing dashed lines, accessory cards and a comparison table.
- Quiz: ten questions with timed answers and short replies, a progress bar, an "analysing" step with shimmer skeletons, a result with a counted-up percentage, and a downloadable 1080x1920 result card drawn on a canvas.
- Pricing: a monthly/annual/lifetime pill toggle that slides and animates the prices, four plan cards, a comparison table, an FAQ accordion.
- Partners: an auto-advancing advert player with progress bar and controls, ad formats and an enquiry form. Real sponsors are listed in one array in main.js and are always labelled "Sponsored".
- Login: no password field ever; an "authenticate" scan animation and a separate tab linking to the portal.

FORMS AND BACKEND
- Waitlist modal, inline waitlist, newsletter, contact, partner enquiry, job application. Inline validation with red underline and message, a shimmer while sending, an animated tick on success. A hidden honeypot field for bots. Under every form, one line saying how the details are used, linking to the privacy notice.
- /api/submit saves each submission to Upstash Redis over its REST API (env KV_REST_API_URL and KV_REST_API_TOKEN), validates the email, trims every field, and counts per form.
- /api/submissions returns totals and the latest 1,000 entries only with the correct admin key in a header, compared in constant time, and locks out an address after 10 wrong tries for 15 minutes.
- /admin is a plain page (noindex) with a password box, totals per form, a filterable table and a CSV download that escapes formula characters.
- /api/checkout creates a Stripe Checkout Session for a one-off donation (env STRIPE_SECRET_KEY, amount 1 to 500), used by /support.

SEO
Unique title and description per page, canonical URLs on [DOMAIN], Open Graph and Twitter tags with a 1200x630 share image, Organization JSON-LD on the home page, sitemap.xml and robots.txt that exclude /admin and /api.

HOW TO WORK
Build the shared engine and design system first, then the home page, then each other page. After each page, run a local server and use Playwright to load it at 1440x900, at 390x780 on mobile, and with reduced motion; fix every console error and any horizontal overflow; look at screenshots of the key animations before moving on. Write a README covering the routes, how to run it, how to deploy to Vercel and which environment variables to set.
```

---

## Tips

- **Version A will be far more faithful.** Version B describes about 3,000 lines of code in a page of text, so the result will be in the same style but not pixel-identical.
- **Fill in the brief properly.** The more specific the product, capabilities and hero shape, the better the diagrams will fit the new brand.
- **Ask for one page at a time if it starts cutting corners.** A whole site in one go is a lot; "now do only the home page, then stop" keeps quality up.
- **Keep the copy honest if it's a real business.** If the new brand is real rather than fictional, tell it not to invent statistics, testimonials or clinical results.
