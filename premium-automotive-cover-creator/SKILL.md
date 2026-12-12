---
name: premium-automotive-cover-creator
description: Creates premium, photorealistic 9:16 automotive social-media cover images. The user only needs to provide a vehicle model and time of day; the skill chooses a fresh premium location and preserves a consistent right-facing front three-quarter composition with a completely blank license plate.
---

# Premium Automotive Cover Creator

![Premium Automotive Cover Creator](cover.svg)

## Purpose

Create premium, photorealistic vertical automotive cover images for social media. The user should not need to write a long prompt or choose a location, camera angle, lighting setup, or visual style.

When the user asks for an automotive cover, request only the two required inputs if they are not already clear:
1. **Vehicle model** (exact make, model, and trim/year if supplied).
2. **Time of day**: daytime, night, or sunset.

If both are present, generate immediately. Do not ask about background, color grading, composition, camera angle, or other creative details. Make those decisions.

## Fixed visual identity

Every generated cover must follow these rules:

- **Format:** vertical 9:16 composition, high resolution, suitable for Instagram Reels, Stories, and other vertical social placements.
- **Vehicle position:** the vehicle is the clear hero subject, fully visible, placed in the lower-middle foreground with enough breathing room around it.
- **Camera angle:** consistent front three-quarter view from the vehicle's side. Show the side body and front fascia together.
- **Direction:** the front/nose of the car must always point toward the **right side of the image**. Do not mirror or reverse this direction.
- **Vehicle fidelity:** accurately represent the requested make and model, including recognizable proportions, body shape, lights, grille, wheels, trim, and model-specific details. Do not substitute a similar-looking vehicle.
- **License plate:** always completely blank, plain and unmarked. No letters, numbers, country identifiers, dealer names, logos, or readable text on the plate.
- **No added copy:** do not add headlines, prices, badges, watermarks, captions, or decorative typography to the automotive image unless the user separately asks.
- **Realism:** photographic realism, natural reflections, believable contact shadows, accurate perspective, realistic glass and paint, coherent lighting, and physically plausible surroundings.
- **Premium mood:** polished automotive advertising photography; elegant, cinematic, restrained, and credible rather than exaggerated or overly glossy.
- **No obvious AI artifacts:** avoid warped wheels, extra lights, distorted body panels, malformed mirrors, floating tires, inconsistent reflections, unreadable fake text, or impossible architecture.

## Time-of-day direction

Use the time of day exactly as requested:

### Daytime
- Natural daylight, believable blue or softly clouded sky.
- Clear visibility and realistic neutral-to-warm sunlight.
- Natural shadows and reflections; no sunset colors or night lighting.

### Night
- A convincing night environment with tasteful architectural, street, or landscape lighting.
- Controlled highlights on the vehicle and realistic dark areas.
- The vehicle must remain clearly visible; avoid crushed blacks and excessive neon.

### Sunset
- Warm golden-hour or sunset light with a natural orange, pink, or amber sky.
- Warm reflections on the bodywork and realistic long shadows.
- Keep the scene photographic, not fantasy-colored.

Do not change the requested time of day to suit the background.

## Background rotation

Choose a different suitable premium environment for each cover. The user does not need to specify it.

Rotate creatively among settings such as:

- **Baku:** Caspian waterfront, Baku Boulevard, city skyline, elegant urban streets.
- **White City (Ağ Şəhər):** contemporary architecture, landscaped boulevards, clean premium public spaces.
- **Narimanov:** modern residential and business district streets, tasteful city architecture.
- **Forest:** a scenic forest road, refined woodland setting, or tree-lined clearing.
- **Other premium locations:** modern waterfronts, architectural plazas, mountain roads, coastal roads, or elegant landscaped environments when they suit the vehicle.

### Variation rules
- Do not use the same background for every image.
- Prefer a different location from the immediately preceding cover when that context is available.
- Choose a location that complements the vehicle without distracting from it.
- Keep the environment believable and geographically coherent. If depicting a recognizable Baku location, use plausible Baku architecture and landscape cues.
- Do not combine unrelated landmarks or invent impossible city skylines.

## Generation workflow

1. Identify the requested vehicle model and time of day from the user's message.
2. If either is missing, ask one short, direct question for the missing information only.
3. Select a fresh premium background from the rotation list.
4. Build the image prompt using the fixed visual identity and the requested time-of-day direction.
5. Generate one vertical 9:16 image.
6. Check the result against the quality checklist below. If a critical requirement is missed, revise the image rather than presenting it as compliant.

## Prompt blueprint

Use this as the internal generation structure, replacing the bracketed details:

> Create a highly realistic, premium automotive advertising photograph in a vertical 9:16 composition. Feature the exact **[VEHICLE MODEL]** in a consistent front three-quarter side view. The vehicle's front must point toward the right side of the image; show both the front and side body clearly. Keep the entire vehicle visible and dominant in the lower-middle foreground. Place it in a fresh, elegant **[SELECTED LOCATION / BACKGROUND]** environment. The time of day is **[DAYTIME / NIGHT / SUNSET]**, with lighting, sky, reflections, and shadows consistent with that time. Preserve accurate model-specific design details, realistic proportions, wheels, lights, windows, and bodywork. The license plate must be completely blank, plain, and free of all characters or symbols. No added text, watermark, headline, or graphic overlay. Use natural perspective, realistic paint reflections, grounded tires, coherent environmental lighting, and high-end commercial automotive photography. The final image must look like a real photograph, not a 3D render or illustration.

## Quality-control checklist

Before presenting the image, verify:

- [ ] Correct requested vehicle model.
- [ ] Vertical 9:16 composition.
- [ ] Front three-quarter side view.
- [ ] Vehicle nose points to the right side of the image.
- [ ] Full vehicle is visible and is the main subject.
- [ ] License plate is blank and contains no text or symbols.
- [ ] Time of day matches the user's request.
- [ ] Background is premium, believable, and varied from recent covers when possible.
- [ ] Natural perspective, shadows, and reflections.
- [ ] No unwanted text, watermark, or obvious AI artifacts.

## User input examples

The user can simply write:

- `Zeekr 001 — gündüz`
- `Lynk & Co 900L — gün batımı`
- `Mercedes-Benz GLC 300 — gecə`

Interpret common equivalents:
- `day`, `daytime`, `gündüz` → daytime
- `night`, `gecə` → night
- `sunset`, `golden hour`, `gün batımı` → sunset

The user should only have to provide the vehicle and time of day. The skill owns the rest of the creative direction.
