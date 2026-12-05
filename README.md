# W2 Term Banner Skill

> Make AI make sense. One term, one illustration, one punchy definition.

A Claude skill for **W2 (AI for the Curious)** that creates "term explainer" banners. Give it an AI term, and it designs a hand-drawn editorial illustration with a plain-English definition, in the W2 brand system, then exports the result as both **PNG** and **WEBP**.

The layout is inspired by the definition banners on Investopedia: an illustration on one side, and a stacked text block with the term, its pronunciation and a short definition on the other. Everything else (type, colour, tone, logo rules) is pure W2.

## What it does

- Builds a banner around a single term, such as *hallucination*, *token* or *context window*.
- Writes a one-sentence definition in the W2 voice: clear, a little witty, never a brochure.
- Designs one hand-drawn, editorial illustration that explains the term visually.
- Applies the W2 palette, fonts and logo rules automatically.
- Exports every banner as **PNG** (lossless master) and **WEBP** (fast web version), with matching filenames.

## Quick start

Type the command followed by the term:

    /w2-term hallucination

That creates a blog banner (1600 x 900 px) on W2 Ink and exports two files:

    w2-term-hallucination-blog.png
    w2-term-hallucination-blog.webp

## The `/w2-term` command

    /w2-term [term] [format] [mood] [definition]

| Part | Required | Options | Default |
|---|---|---|---|
| term | Yes | Any word or phrase | None, it asks if missing |
| format | No | `blog`, `square`, `reel`, `yt` | `blog` |
| mood | No | `ink`, `soft`, `red` | `ink` |
| definition | No | Your own custom line | Written for you |

### Examples

    /w2-term hallucination
    /w2-term token square
    /w2-term prompt reel soft
    /w2-term context window red
    /w2-term prompt, token, hallucination

Separate several terms with commas to get one banner per term.

## Formats

| Format | Size | Layout |
|---|---|---|
| `blog` | 1600 x 900 px (16:9) | Illustration left, text block right |
| `square` | 1080 x 1080 px | Illustration on top, text block below |
| `reel` | 1080 x 1920 px | Illustration upper half, text lower half, inside the safe area |
| `yt` | 2560 x 1440 px | Text kept inside the 1546 x 423 px safe area |

## Design system

### Layout formula

1. **Illustration:** one hand-drawn scene that explains the term literally.
2. **Text block:** the term, then the pronunciation (only if needed), then one definition sentence.
3. **Logo:** the right W2 variant for the background, small, never modified.

### Typography

- **Term:** Bricolage Grotesque, ExtraBold, ALL CAPS, tight tracking.
- **Pronunciation and definition:** DM Mono Regular.
- At most **one word** per banner may be Signal Red.

### Colour

| Mood | Surface | Text | Best for |
|---|---|---|---|
| `ink` | W2 Ink `#171615` | W2 White `#FFFFFF` | Explainers and deep dives (default) |
| `soft` | W2 Soft `#F4F4F2` | W2 Ink `#171615` | Friendly, practical terms |
| `red` | W2 Signal Red `#D40016` | W2 White `#FFFFFF` | Breaking or decisive takes, used sparingly |

No gradients, no extra accent colours, no photography.

### Illustration style

Hand-drawn, editorial, slightly textured. Ink black, white and soft grey, with red as a single accent on at most one element. One focal point, three or four objects at most, and no text inside the artwork.

## Writing the definition

- One sentence, plain English, ideally under 15 words.
- Translate, don't perform. Clarity beats jargon.
- A little wit is welcome, aimed at the tool or the hype, never at the learner.

Examples of the tone:

- **Prompt:** The instruction you give AI. Vague in, vague out.
- **Hallucination:** When AI confidently makes something up.

## Export rule

Every banner is exported twice from the same final artwork:

- `w2-term-[term-slug]-[format].png` is the lossless master.
- `w2-term-[term-slug]-[format].webp` is the compressed web version, quality around 90.

## Repository structure

    w2-term-banner-skill/
    |-- SKILL.md      The skill itself (instructions Claude follows)
    |-- README.md     This file
    |-- LICENSE       MIT
    |-- examples/     Sample banners (optional)

## Installing the skill

1. Copy the contents of the skill document into a file named `SKILL.md` in this repo.
2. Add the skill to Claude following the current skills setup for your Claude plan.
3. Type `/w2-term` followed by a term to test it.

## Quality checklist

Before a banner ships, it should pass this check:

1. One term, one illustration, one definition.
2. Bricolage Grotesque ExtraBold for the term, DM Mono for supporting text.
3. One dominant W2 surface and no more than one red emphasis.
4. Hand-drawn editorial illustration that explains the term at a glance.
5. Correct, unmodified logo variant.
6. Plenty of empty space, readable at thumbnail size.
7. Both PNG and WEBP exported with matching names.

## Brand notes

This skill encodes the W2 brand guidelines (v01.0). Keep the signal clean.

## Credits

Layout inspiration: Investopedia's definition banners. All brand assets, names and designs for W2 belong to their owner. Released under the [MIT License](LICENSE).
