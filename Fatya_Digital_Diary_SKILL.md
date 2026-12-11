---
name: fatya-digital-diary
description: Design, build, extend, and maintain Fatya's maximalist personal portfolio website. Use when creating or editing the Fatya's Digital Diary website, its scrapbook visuals, copy, sections, animations, interactions, responsive layout, or related portfolio assets.
---

# Fatya's Digital Diary — Website Design & Build Skill

## Purpose

Use this skill to create, extend, refine, or maintain **Fatya's Digital Diary**, a personal portfolio website that feels like entering a vivid, slightly chaotic, deeply personal scrapbook.

The website must communicate two sides at once:

1. **A capable digital marketer:** professional services, marketing experience, education, skills, writing, and contact details.
2. **A distinct creative personality:** playful humour, maximalist visuals, personal interests, automotive enthusiasm, astrology motifs, horror/anime references, and a warm scrapbook atmosphere.

The result should feel art-directed and intentional—not like a generic corporate portfolio template and not like a random collage with no hierarchy.

## Core creative direction

### Overall concept

- Working title / masthead: **FATYA'S WORLD**
- Website identity: **Fatya's Digital Diary**
- Mood: maximalist, feminine, editorial, playful, nostalgic, colourful, scrapbook-inspired, slightly surreal, and confidently personal.
- Visual references: personal scrapbook, vintage editorial layouts, polaroid photo walls, hand-written notes, ribbons, stickers, botanical illustration, fortune-cookie ephemera, and layered paper objects.
- The design can take inspiration from the broad feeling of a maximalist personal portfolio such as Valheria Rocha's site, but must not copy another creator's exact layout, artwork, or assets.
- Keep the page visually rich while maintaining readable typography, clear content hierarchy, functional navigation, and enough negative space.

### Personality and voice

Write in a first-person voice that is:
- witty, warm, curious, self-aware, playful, and a little mischievous;
- professional when discussing services, experience, education, and client work;
- never generic, over-corporate, or filled with empty marketing clichés;
- comfortable with unusual metaphors and unexpected humour.

A recurring idea: **marketing needs a little madness**. The site should make it clear that creativity and strategic thinking can coexist.

Do not invent career history, qualifications, metrics, client results, or personal facts. If information is missing, use a clearly marked placeholder or ask for it.

## Visual design system

### Palette

Use warm paper tones as the foundation, with expressive accents:

| Token | Suggested value | Use |
|---|---|---|
| Cream | `#f7ebdd` | Main page background |
| Paper | `#fff9f0` | Cards and Polaroid frames |
| Pink | `#f4b8c8` | Scrapbook and feminine accents |
| Deep red | `#c72d32` | Calls to action, labels, emphasis |
| Yellow | `#f6d66b` | Sun, stickers, highlights |
| Lavender | `#c9b6e4` | Section backgrounds and cards |
| Ink | `#382b2b` | Main text |
| Muted | `#786867` | Supporting text |
| Line | `#ddcbbd` | Borders and separators |

Use CSS custom properties for the palette so it can be adjusted centrally. New colours may be added for a specific section, but should harmonize with the warm paper base.

### Typography

Use a deliberate contrast between editorial, handwritten, and functional type:

- **Cinzel** — large metallic/gold masthead lettering.
- **DM Serif Display** — expressive editorial headlines and card titles.
- **DM Sans** — navigation, body text, labels, metadata, and controls.
- **Caveat** — handwritten captions, annotations, stickers, and playful notes.

Load fonts responsibly with a sensible system fallback. Do not use handwritten fonts for long body paragraphs.

### Texture and physicality

Create the scrapbook feeling with CSS rather than flattening the whole interface into one image:
- subtle paper grain/noise overlay;
- layered paper backgrounds;
- Polaroid frames with thick lower borders;
- masking tape, pins, threads, ribbons, paper shadows, and slightly rotated cards;
- small starbursts, doodles, stamps, botanical elements, and handwritten labels;
- tactile hover states and gentle movement.

Keep decoration behind or around content. Decorative overlays must not block buttons, links, text selection, or keyboard interaction.

## Page architecture and content

Maintain this narrative order unless the user explicitly asks to change it.

### 1. Hero / entrance — “FATYA'S WORLD”

The entrance is the most expressive part of the site.

Required elements:
- A large, centered, two-line **FATYA'S / WORLD** masthead.
- Metallic embossed gold lettering using a gold gradient, subtle stroke, layered text shadows, and a slow light-sheen animation.
- A gold sunburst button in the upper-left corner that opens the navigation menu; the word **MENU** appears inside the sun.
- A compact language toggle for English and Azerbaijani.
- A floral arch around the portrait group, built from botanical shapes/illustration.
- Three main Polaroid portraits: Fatya in the center, Ariana Grande / Eternal Sunshine-era imagery to one side, and Souichi from Junji Ito Collection to the other. Treat externally sourced media as replaceable assets; check rights and availability before publishing.
- Handwritten microcopy, decorative stickers, and a moving ticker ribbon.
- Top and bottom ticker ribbons with short phrases such as “FATYA'S WORLD”, “A LITTLE MAGIC, A LITTLE MAYHEM”, “MARKETING WITH A PULSE”, and the automotive quote.
- A clear call to action that leads into the portfolio.

The hero should be dramatic but still usable on mobile. On narrow screens, scale down and reposition decorative pieces so the name, face, and main action remain visible.

### 2. Hanging Polaroid photo roll

This is a signature feature and must not be replaced with a static tiled gallery.

Requirements:
- Use the 18 personal photos stored in the project's `images/` folder, conventionally named `fatya-photo-1.jpg` through `fatya-photo-18.jpg`.
- Display each photo as an individual Polaroid with a white paper frame and handwritten caption.
- Hang each Polaroid from a visible thread/string and small pin attached above it.
- Vary the string lengths, card rotation, and vertical offsets so the gallery feels physically hung rather than aligned in a rigid row.
- Animate the strip continuously from **right to left**.
- Duplicate the 18-card group in the track to create a seamless marquee loop. The track should move by exactly one group's width (50% of the duplicated track).
- Pause the movement on hover.
- Clip the moving track inside a horizontal viewport; do not let it cause page-wide horizontal overflow.
- Use `object-fit: cover`, but allow per-image `object-position` adjustments where a face or important subject needs better framing.
- Keep a reduced-motion fallback. If `prefers-reduced-motion: reduce` is active, disable automatic motion and preserve a usable way to browse the photos.
- Ensure the image filenames match the actual files. Never silently assume that an image exists: check the asset folder or use an explicit placeholder.

Do not use a simple flex row of touching images. Each image must read as a separate hanging keepsake.

### 3. About — “Meet the Mind”

The About section should feel like a personality spread in a magazine or scrapbook.

Content themes already established:
- Fatya works in marketing and enjoys turning ideas into stories and brand experiences.
- Interested in astrology and birth-chart themes.
- Music interests include Afro house, techno, funk, and jungle.
- If represented as an animal, the humorous answer is an anxious chihuahua: tiny alarm system, suspicious of everything, emotionally loud.
- Enjoys horror films, anime, manga, manhwa, writing, colouring, and reading.
- Favourite book: *I Have No Mouth, and I Must Scream*.
- Favourite anime reference: *Junji Ito Collection*; favourite character: Souichi, described as a troublemaker.
- The playful troublemaker personality is a long-running self-description, balanced with ambition and strong results.
- Use fun facts, small labels, colourful cards, and interest tags.

Treat these details as the site's creative brief, not as permission to add unverified personal claims. If the user updates a preference, use the latest user-provided version.

### 4. Services — “The Creative Menu”

Display six services as a consistent, aligned **3-column × 2-row grid** on desktop. All six cards must stay inside the same grid; do not let Influencer Marketing fall outside or drift below the intended row.

Services and current scope:

1. **Social Media Management**
   - Social media account audit
   - Content calendar
   - Page management
   - Community management

2. **Content Creation**
   - Creative content ideas
   - Reels concepts
   - Video scripts
   - Copywriting
   - Visual content creation

3. **Brand Presence & Growth**
   - Brand positioning
   - Brand voice development
   - Audience insights
   - Brand awareness and growth ideas

4. **Meta Ads & Campaigns**
   - Campaign planning
   - Ad creative ideas
   - Audience research
   - Campaign monitoring

5. **Research & Strategy**
   - Competitor analysis
   - Market research
   - Content strategy
   - Marketing reports

6. **Influencer Marketing**
   - Influencer research and selection
   - Campaign concepts and briefs
   - Creator communication support
   - Influencer content scripts and captions

Each service card:
- has a small numbered handwritten label;
- has a clear title;
- includes a “What's included” disclosure row with a plus icon;
- expands on click, Enter, or Space;
- exposes its state with `aria-expanded`;
- has a subtle hover lift, not excessive movement.

Responsive layout:
- Desktop: 3 columns × 2 rows.
- Tablet: 2 columns where space allows.
- Mobile: 1 column.
- Keep the six cards in a logical reading order at every breakpoint.

### 5. Automotive chapter / “WE DON'T PRAY FOR LOVE. WE JUST PRAY FOR CARS.”

This is a distinct personal-brand section, not a separate car dealership landing page.

- Use the exact quote as a bold editorial headline.
- Explain the connection between marketing, automotive content, car specs, model names, hooks, and horsepower in a playful but credible way.
- Use the local red vintage-car image (`images/red-vintage-car.jpg`) when available.
- Include a strong visual frame, sticker, and short contact CTA.
- Do not let the car visual overpower the portfolio's main identity.

### 6. Work experience — “The Work Chapters”

Present work history as a visual timeline with clear company names, role descriptions, dates, and relevant skills.

Current site content includes:
- **Ekobom Group** — Digital Marketing Experience; SEO and website management, influencer marketing, social media marketing, and brand positioning.
- **Carlink** — Social Media & Digital Marketing; social media marketing, content creation, copywriting, video scripts, Reels production, Meta Ads campaigns, market and competitor analysis, and marketing strategies.

Dates and job titles may change. Treat the latest CV or user instruction as the source of truth. Never infer dates or inflate responsibilities.

### 7. Education and learning — “The Learning Chapters”

Current content:
- Azerbaijan State Oil and Industry University.
- International Marketing Management.
- AI for Marketing course (the site draft shows November 2026–February 2027 and in-progress status).

Keep qualification names accurate. Do not fabricate institutions, awards, certificates, dates, or completion status.

### 8. Writing — “Between the Lines”

A small editorial collection for:
- brand copy;
- personal notes and observations;
- creative writing.

Use three paper cards with distinct pastel backgrounds. If no actual writing samples have been supplied, mark the content as a placeholder rather than presenting invented work as a real portfolio sample.

### 9. Fortune cookie — “The Lucky Bite”

A playful interactive section:
- yellow background;
- illustrated fortune cookie;
- button opens the cookie and reveals a random short message;
- clicking again can close it and reveal another message;
- messages exist in English and Azerbaijani;
- avoid repeating the immediately previous fortune;
- keep the tone absurd, cheeky, and light.

Example message style:
- “Your soulmate is a well-maintained car with a full tank.”
- “The universe has a plan for you. It is currently buffering.”
- “Do not trust a person who says ‘quick question’ and sends a paragraph.”

Keep the feature optional and non-essential to the professional portfolio.

### 10. Contact — “Thank You, Next.”

Include the contact methods the user has approved for publication:
- email;
- Instagram;
- LinkedIn;
- optional phone link if the user wants it public.

Use clear labels, large editorial heading, a warm paper card, and a concise invitation to discuss projects. Never invent contact details. Use actual URLs supplied by the user and validate them before publishing.

### 11. Footer

Use a short handwritten sign-off, a small heart motif, the site name, and a year that can be updated.

## Interaction and implementation requirements

### Technology

The established implementation is a lightweight static website:
- one main `index.html`;
- embedded CSS in `<style>`;
- embedded vanilla JavaScript in `<script>`;
- local media in an `images/` directory;
- no framework or build step required.

Keep this architecture unless the user explicitly requests a framework or more advanced deployment.

### Navigation

- Sunburst menu opens a full-screen dark overlay.
- Menu links jump to the relevant page sections.
- Close button, menu-link selection, and Escape key close the menu.
- Use semantic buttons and links.
- Keep menu state and `aria-hidden` in sync.

### Language toggle

- Support English and Azerbaijani.
- Store both language strings on translatable elements using `data-en` and `data-az`.
- Switching language updates the document language and all corresponding visible copy.
- Do not translate brand names, proper nouns, URLs, or book/title names unnecessarily.
- Keep interactive labels, cookie messages, and navigation language-aware.

### Scroll and reveal effects

- Use `IntersectionObserver` for reveal-on-scroll effects.
- Include a fallback that makes content visible if `IntersectionObserver` is unavailable.
- Use a subtle fixed page-progress bar at the top.
- Avoid hiding important content permanently if JavaScript fails.

### Accessibility

- Provide meaningful `alt` text for meaningful images.
- Mark decorative SVG and ornaments as hidden from assistive technology.
- Ensure interactive cards can be operated with keyboard.
- Use visible focus states.
- Use sufficient contrast for body text and controls.
- Respect `prefers-reduced-motion`.
- Avoid using colour alone to communicate state.

### Responsive design

Test at:
- wide desktop;
- laptop;
- tablet;
- narrow mobile.

At every width:
- prevent horizontal page overflow;
- keep headlines from clipping;
- keep the hero face and title visible;
- preserve the six-card service order;
- ensure the Polaroid strip remains scrollable/animated within its own clipped viewport;
- keep buttons and menu controls reachable.

### Asset management

Expected local assets may include:
- `images/fatya-hero.jpg` — main portrait;
- `images/fatya-photo-1.jpg` … `images/fatya-photo-18.jpg` — personal gallery;
- `images/red-vintage-car.jpg` — automotive chapter image.

Rules:
- Preserve filenames and folder structure when possible.
- Do not rename or delete user images without permission.
- Check exact filenames, file extensions, and case sensitivity.
- Prefer local assets for user-provided photos.
- External image URLs can fail or change; use local, licensed, or user-approved replacements for reliable publishing.
- Do not hotlink copyrighted imagery without checking rights and availability.
- If an expected image is missing, explain which asset is missing and ask for it or use a clearly identified placeholder.

## Editing workflow

When asked to modify the website:

1. **Start from the user's latest supplied project file.** Never rebuild from an older version if the user has already made edits.
2. Inspect the existing HTML, CSS, JavaScript, and asset references before changing anything.
3. Identify the smallest relevant section to edit.
4. Preserve all unrelated text, sections, links, styling, and interactions.
5. Make the change in the existing codebase rather than replacing the whole website with a fresh template.
6. Check whether the relevant images exist and whether filenames match.
7. Verify responsive styles and interaction states.
8. Run a syntax check on JavaScript when possible and inspect the edited HTML/CSS for malformed tags or duplicate IDs.
9. Provide the user with the updated file and concise replacement instructions.
10. If the user is not comfortable with code, explain the change in simple steps and avoid asking them to manually search through long code.

### Important preservation rule

**Do not overwrite the user's latest website with an older project copy.** The current working file is the source of truth. When delivering a replacement `index.html`, preserve all other project assets and tell the user to keep the existing `images/` folder.

## Quality checklist

Before considering a version complete, verify:

- [ ] Masthead reads “FATYA'S WORLD” and retains the gold embossed treatment.
- [ ] Sunburst menu opens and closes correctly.
- [ ] English/Azerbaijani toggle updates the page and interactive labels.
- [ ] Hero images load or have clear fallbacks.
- [ ] Floral arch and ticker ribbons do not obscure the main portrait or text.
- [ ] All 18 local photos are referenced correctly.
- [ ] Polaroids look like separate hanging prints with strings and pins.
- [ ] The gallery moves continuously from right to left and loops without a visible gap.
- [ ] Hover pauses the gallery and reduced-motion preferences are respected.
- [ ] Service cards form a clean 3×2 desktop grid, with Influencer Marketing in the sixth position.
- [ ] Service cards expand by mouse and keyboard.
- [ ] Automotive chapter quote and local image display correctly.
- [ ] Work, education, writing, fortune-cookie, and contact sections remain intact.
- [ ] Fortune cookie works in both languages and avoids immediate repeats.
- [ ] Contact links are real and user-approved.
- [ ] Mobile layout has no unintended horizontal overflow.
- [ ] Existing user edits and assets have been preserved.

## How to use this skill

When the user asks for a new website or an edit, first identify the task:
- **Create:** build the site using this creative direction and page architecture.
- **Extend:** add a new section while matching the existing design system.
- **Refine:** improve a specific section without disturbing the rest.
- **Debug:** diagnose the actual issue before changing code.
- **Document:** explain the site or its implementation in beginner-friendly language.

If the user supplies a current project file, inspect it and treat it as the source of truth. If a required design choice is not specified, make a coherent choice that follows this skill and explain it briefly. Ask only when a missing detail materially affects the result.

## Example prompts

- “Build a maximalist scrapbook-style portfolio using the Fatya's Digital Diary skill.”
- “Add a new section to Fatya's World but preserve all existing content and styling.”
- “Fix the hanging Polaroid strip so all 18 local photos loop smoothly from right to left.”
- “Make the six service cards a responsive 3-by-2 grid and keep Influencer Marketing in the last position.”
- “Review the website for broken image paths, mobile overflow, accessibility, and JavaScript errors.”
- “Translate the existing site copy into Azerbaijani without changing the design or brand voice.”
