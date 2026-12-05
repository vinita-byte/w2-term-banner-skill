---
name: w2-term
description: Create W2 (AI for the Curious) term explainer banners with a hand-drawn illustration and a one-line definition, exported as PNG and WEBP. Use when the user types /w2-term or asks for a term banner, definition banner or explainer cover.
---

# W2 Term Banner Skill

**Purpose:** Create "term explainer" banners for W2 (AI for the Curious) that simplify one term with an illustration and a punchy definition. Inspired by the Investopedia definition-banner format, rebuilt in the W2 brand system.

**When to use:** Whenever the user asks for a term banner, definition banner, explainer cover, or "define X as a banner" for blog covers or social posts.

---

## Command: /w2-term

**Trigger:** When the user types `/w2-term`, run this skill straight away. No setup questions unless the term is missing.

**Syntax:** `/w2-term [term]` followed by optional settings.

| Part | Required | Options | Default |
| --- | --- | --- | --- |
| term | Yes | Any word or phrase to define | None. Ask for it if missing. |
| format | No | `blog`, `square`, `reel`, `yt` | `blog` (1600 × 900 px) |
| mood | No | `ink`, `soft`, `red` | `ink` |
| definition | No | Any custom line the user wants to use | Written by Claude, one punchy sentence |

**Examples:**

- `/w2-term hallucination` makes a blog banner on W2 Ink.
- `/w2-term token square` makes a 1080 × 1080 square post.
- `/w2-term prompt reel soft` makes a 1080 × 1920 Reels cover on W2 Soft.
- `/w2-term context window red` makes a blog banner on Signal Red.

**What the command always does:**

1. Writes the pronunciation (only if the term needs one) and a one-sentence definition in the W2 voice.
2. Designs one hand-drawn illustration for the term and builds the banner using sections 01 to 06 below.
3. Exports both a PNG and a WEBP file with matching names, as set out in the export rule.
4. Replies with the two filenames and the dimensions, and nothing more.

**Several terms at once:** `/w2-term` with terms separated by commas makes one banner per term, each exported as PNG and WEBP.

---

## 01 / The formula

Every banner has the same three parts, in this order:

1. **Illustration (left, about half the frame).** A single hand-drawn, editorial illustration that explains the term literally and visually. One idea, one scene. Example logic: for "Prompt", show a hand writing a note to a robot; for "Hallucination", show a confident robot pointing at a map that does not exist.
2. **Text block (right, left-aligned, vertically centred).** Stacked in this exact order:
   - **The term** in large type.
   - **The pronunciation** in small type, in brackets, only when the term is hard to say or is jargon. Skip it for obvious words.
   - **The definition** in one punchy sentence.
3. **Logo (bottom centre or bottom right, small).** Use the correct W2 logo variant for the background. Never recolour, stretch, outline or add effects to the mark.

Keep generous empty space around everything. Nothing should feel crowded.

---

## 02 / Typography

- **Term:** Bricolage Grotesque, ExtraBold, ALL CAPS, tight tracking. Keep it to 1 to 3 words where possible.
- **Pronunciation and definition:** DM Mono Regular. Pronunciation is smaller and can be italic or lighter. Definition is larger and calm.
- **Hierarchy:** the term must be readable at a glance, even at thumbnail size. Definition second, pronunciation third.
- **Red emphasis:** at most one word in the whole banner may be Signal Red. Usually that is one key word in the term or definition.

---

## 03 / Colour

Use one dominant surface per banner. Pick the surface to match the mood.

| Mood | Surface | Text colour | Use |
| --- | --- | --- | --- |
| Research Mode | W2 Ink `#171615` | W2 White `#FFFFFF` | Deep dives, tutorials, explainers. Default choice. |
| Human Tech | W2 Soft `#F4F4F2` | W2 Ink `#171615` | Practical, creator-led, friendly terms. |
| Core Signal | W2 Signal Red `#D40016` | W2 White `#FFFFFF` | Breaking updates, decisive takes. Use sparingly. |

- **Signal Red `#D40016`** is the only attention colour. One red emphasis per banner, no more.
- No gradients on the background. No extra accent colours.
- Photography is not used in this format.

---

## 04 / Illustration style

- **Hand-drawn, editorial, slightly textured,** in the spirit of the Investopedia definition banners: clean linework, flat fills, subtle grain.
- **Palette:** ink black, white and soft grey only, with red used as a single accent on one element at most. The illustration must sit comfortably on the chosen surface, so invert line and fill colours on dark backgrounds.
- **Literal over abstract:** the viewer should half-understand the term from the picture alone. Use hands, objects and simple metaphors, not stock icons.
- **One focal point.** No busy scenes, no more than three or four objects.
- **No text inside the illustration** unless it is one or two characters that are essential to the idea.

---

## 05 / Writing the definition

- **One sentence, plain English,** ideally under 15 words.
- **Translate, don't perform.** Clarity beats jargon. If a beginner would need another definition to understand it, rewrite it.
- **A little wit is welcome** when it fits, aimed at the tool or the hype, never at the learner.
- **Do not sound like a brochure.** If it could sit on a SaaS landing page, make it more specific.
- Examples of the tone:
  - Prompt: "The instruction you give AI. Vague in, vague out."
  - Hallucination: "When AI confidently makes something up."
  - Token: "A small chunk of text that AI reads and counts, roughly three quarters of a word."

---

## 06 / Formats and sizes

Unless the user says otherwise, produce the banner in the format that matches the channel:

- **Blog cover:** 1600 × 900 px (16:9), text block on the right as described above.
- **Social post, square:** 1080 × 1080 px. Stack illustration on top and text block below, keeping the same order and styling.
- **Reels, Shorts, Stories:** 1080 × 1920 px. Illustration upper half, text block lower half, keep text inside the central safe area.
- **YouTube channel banner:** 2560 × 1440 px canvas with a 1546 × 423 px safe area. Keep text central. Not usually used for term banners.

If the user does not name a channel, default to the blog cover.

---

## 07 / Export rule (always)

**Every banner must be exported in two formats: PNG and WEBP.**

- Produce both files every time, from the same final artwork, with the same filename apart from the extension.
- **PNG:** lossless master, for editing and for platforms that do not accept WEBP.
- **WEBP:** compressed version, for the blog and fast-loading web use. Use high quality, around 90, and keep text edges sharp.
- **Filename pattern:** `w2-term-[term-slug]-[format].png` and `w2-term-[term-slug]-[format].webp`, for example `w2-term-hallucination-blog.png` and `w2-term-hallucination-blog.webp`.
- Before delivering, confirm both files exist and tell the user the names and dimensions.

---

## 08 / Quality checklist

Before delivering, check every banner against this list:

1. One term, one illustration, one definition.
2. Term is Bricolage Grotesque ExtraBold, all caps. Supporting text is DM Mono.
3. One dominant surface from the W2 palette, and no more than one red emphasis.
4. Illustration is hand-drawn editorial, in ink, white and grey, and it explains the term visually.
5. Logo is the right variant for the background, unmodified.
6. Plenty of empty space. Readable at thumbnail size.
7. Definition is one plain-English sentence.
8. Both PNG and WEBP files exported with matching names.

---

## 09 / Do and don't

**Do:** keep it calm, clear and a little unexpected. Make the viewer feel smart, not behind. Leave the viewer with one thought to keep.

**Don't:** add gradients, drop shadows, extra colours, more than one red word, stock-style icons, long definitions, or crowded layouts.

Footer line for the brand: *Keep the signal clean.*
