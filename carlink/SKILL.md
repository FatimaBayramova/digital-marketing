---
name: caption
description: Write concise, research-backed Azerbaijani CARLINK vehicle captions. Trigger whenever Fatya asks for a caption, post text, or social media description for a specific car/model, including requests that only provide a model name and year. Research the exact vehicle on Chinese Autohome first, verify specifications and interesting facts, then write in the required CARLINK format.
---

# CARLINK Vehicle Caption Skill

## Purpose

Create short, persuasive, ready-to-publish Azerbaijani captions for CARLINK vehicle posts and videos. The caption must be based on current, model-specific research rather than generic automotive copy.

## When to use

Use this skill whenever Fatya asks for a caption, Instagram/Facebook post text, or video description about a vehicle. A short request such as “Geely Monjaro 2027 caption” is enough to trigger the full workflow.

Do not place this skill under a digital-marketing subfolder. It belongs in the repository's root-level `carlink/` directory.

## Research workflow — mandatory

1. Identify the exact make, model, model year, powertrain, and (when provided) trim/version. Do not silently substitute a similar-looking model or a different model year.
2. Search Chinese Autohome first: https://www.autohome.com.cn/ . Prefer the exact Autohome model/series page, configuration page, and vehicle detail pages. Search using the Chinese model name when the English spelling returns weak results.
3. Use Autohome's configuration tables and model pages to verify 3–4 useful facts. Prioritize:
   - Engine and powertrain: petrol, diesel, HEV, PHEV, BEV, range extender; engine displacement and configuration where available.
   - Output: combined system power, torque, or motor output, with the correct version identified.
   - Wheels and tyres: wheel size and tyre dimensions for the exact trim, if available.
   - One or two genuinely interesting differentiators: electric-only range and test cycle, AWD/4WD, charging, acceleration, suspension, off-road modes, seating/cabin feature, or another distinctive feature.
4. Cross-check variant-sensitive figures. If Autohome lists multiple trims, state which trim the figure belongs to or use a clearly labelled range. Never combine specifications from different versions as though they belong to one vehicle.
5. If the exact Autohome page is inaccessible or lacks a needed detail, search other reputable Chinese automotive sources as a secondary check. Autohome remains the first-choice source. Do not invent facts, infer wheel sizes from photographs, or treat rumours/announced future specifications as confirmed production specifications.
6. Keep research source URLs available for the response when useful. Do not clutter the ready-to-publish caption with citations unless Fatya asks for them; provide source links separately outside the caption if needed.
7. If the requested model/year cannot be identified confidently, ask one concise clarification rather than researching the wrong car.

## Caption structure — required

Write in Azerbaijani, in a professional, natural, engaging tone. Keep the caption concise. Use this sequence:

1. **Hook:** One strong curiosity-led opening line. Prefer a surprising verified number, unusual feature, clear comparison, or compelling question. Avoid generic openings such as “Yeni avtomobil bazarda”.
2. **Short intro:** Name the exact vehicle and explain its key appeal in one sentence.
3. **Texniki göstəricilər:** 3–4 compact bullets. Include engine/powertrain (especially PHEV when applicable), a power/output figure if verified, wheel/tyre information if available, and one or two useful facts. Add units and test-cycle labels (e.g. CLTC) exactly where relevant.
4. **Why CARLINK?** Use this exact heading and the fixed company benefits below.
5. **Contact details:** Preserve the supplied phone, website, and address exactly.
6. **CTA:** One short, direct invitation to contact CARLINK for details, availability, or ordering.
7. **Hashtags:** A small set of relevant model, brand, category, and CARLINK hashtags. Use the model's correct spelling.

## Mandatory CARLINK closing block

Include this block exactly as written, without changing the contact details or benefit wording:

Xəyalınızdakı avtomobili CARLINK ilə əldə edin!
✅ Rəsmi müqavilə və bank ödənişi
✅ VIN və komplektasiya yoxlanışı
✅ Tam sığortalı daşınma
✅ Gömrük və DYP dəstəyi
📞 +994 55 384 22 62
🌐 www.carlink.co
📍 İnşaatçılar pr. 5, Yasamal, Bakı

After the block, add one concise CTA and relevant hashtags. Do not omit the contact number, website, or address.

## Writing rules

- Caption language: Azerbaijani.
- Brand styling: always write CARLINK in uppercase.
- Tone: professional, confident, persuasive, and informative; not exaggerated.
- Length: short to medium-short. Avoid long paragraphs and unnecessary technical jargon.
- Use a hook with a concrete, verified fact or a meaningful question.
- Make the technical section easy to scan.
- Do not use unsupported superlatives (“ən güclü”, “ən sürətli”, “rəqibsiz”) unless the comparison is sourced and clearly scoped.
- Do not add a price, delivery time, stock status, warranty, financing promise, or availability claim unless Fatya supplies or verifies it.
- Do not claim that a vehicle is officially available for order unless that is confirmed.
- No generic filler and no unrelated specifications.
- Keep the closing block exactly consistent across all vehicle captions.

## Output format

Return the ready-to-copy caption first. Keep any research notes or source links outside the caption, in a short separate note only when useful. Do not add a long explanation of the research process.

## Final verification checklist

Before responding, confirm:
- [ ] Exact make/model/year and trim have been matched.
- [ ] Autohome was checked first.
- [ ] Every specification is supported by a source and belongs to the stated version.
- [ ] PHEV/HEV/BEV terminology is correct.
- [ ] Wheel/tyre details are exact; if unavailable, omit them rather than guessing.
- [ ] Hook is specific and engaging.
- [ ] Caption follows the required order and remains concise.
- [ ] The CARLINK closing block and all contact details are exact.
- [ ] CTA and relevant hashtags are included.
