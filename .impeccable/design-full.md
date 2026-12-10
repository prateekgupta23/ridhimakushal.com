---
name: Therapy With Ridhima
description: A calm, unhurried therapy practice site in moss, sage and terracotta that makes one gentle ask.
colors:
  moss: "#3d5a3e"
  moss-deep: "#2d4530"
  moss-mid: "#5a7a5c"
  moss-light: "#8aab8c"
  sage: "#b8cbb9"
  sage-pale: "#e8f0e8"
  terracotta: "#c47a5a"
  terracotta-deep: "#9c4f33"
  terracotta-light: "#f1c9b8"
  cream: "#f7f3ec"
  warm: "#f0e9de"
  parchment: "#e8dfd0"
  ink: "#1a1f1a"
  ink-soft: "#3a3f3a"
  ink-muted: "#56655a"
typography:
  display:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "4.25rem"
    fontWeight: 400
    lineHeight: 1.06
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "3.25rem"
    fontWeight: 400
    lineHeight: 1.12
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "1.4rem"
    fontWeight: 400
    lineHeight: 1.3
  body:
    fontFamily: "Albert Sans, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "Albert Sans, system-ui, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 500
    lineHeight: 1.2
rounded:
  pill: "100px"
  card: "1.5rem"
  note: "1rem"
spacing:
  page-pad: "clamp(1.25rem, 5vw, 4rem)"
  section: "clamp(4.5rem, 9vw, 8rem)"
  max-width: "76rem"
components:
  button-primary:
    backgroundColor: "{colors.moss}"
    textColor: "{colors.cream}"
    rounded: "{rounded.pill}"
    padding: "0.8rem 1.8rem"
    height: "3.1rem"
  button-primary-hover:
    backgroundColor: "{colors.moss-deep}"
  button-light:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.moss-deep}"
    rounded: "{rounded.pill}"
    padding: "0.8rem 1.8rem"
    height: "3.1rem"
  tag:
    backgroundColor: "{colors.sage-pale}"
    textColor: "{colors.moss-deep}"
    rounded: "{rounded.pill}"
    padding: "0.35rem 0.95rem"
---

# Design System: Therapy With Ridhima

## Overview
**Creative North Star: "The Quiet Conversation"**

The site speaks the way Ridhima does in a first session: unhurried, one thought at a time, never raising its voice. Large moss fields hold the page the way a quiet room holds a talk. Serif headlines carry the human voice, a plain sans carries the explaining, and a single terracotta note marks the one thing the visitor might do next.

It refuses the usual wellness look: no stock hands or pebbles, no urgency, no countdowns, no scattered sparkle. Motion is one slow rise in the hero and soft fades afterward. Nothing competes with reading.

**Key Characteristics:**
- Moss and sage fields carry whole regions; terracotta appears only as a small accent word or a focus ring.
- One call to action, same words and same shape everywhere: "Reserve Your Intro Call".
- Flat and tonal: depth comes from color fields and hairlines, never shadows.
- Mobile first, since anxious visitors often read on a phone.

## Colors
A woodland palette: deep moss as the ground, sage as air, terracotta as a warm hand on the shoulder, cream as paper.

### Primary
- **Deep Moss** (#3d5a3e): hero and closing fields, primary buttons, headings on light grounds.
- **Night Moss** (#2d4530): testimonial band, button hover, small text on sage tints.

### Secondary
- **Sage Mist** (#b8cbb9) and **Pale Sage** (#e8f0e8): the Areas band, tags, hairline tints. Pale Sage is a ground, Sage Mist is for text on Night Moss only.
- **Fern** (#5a7a5c) and **Young Leaf** (#8aab8c): portrait ground and soft glows; never for text.

### Tertiary
- **Clay Deep** (#9c4f33): accent words in headings on light grounds, FAQ chevrons (passes AA on cream).
- **Clay Light** (#f1c9b8): accent words on moss grounds (passes AA on moss).
- **Terracotta** (#c47a5a): focus rings on light grounds and the decorative circle by the portrait. Never for text.

### Neutral
- **Cream** (#f7f3ec): page ground and light button fill.
- **Warm Linen** (#f0e9de): FAQ band. **Parchment** (#e8dfd0): image placeholder ground.
- **Ink** (#1a1f1a), **Soft Ink** (#3a3f3a), **Muted Ink** (#56655a): text, in descending emphasis; Muted Ink still passes AA on cream.

### Named Rules
**The One Warm Note Rule.** Terracotta is a note, not a field. It lives in one accent word per heading, a chevron, or a focus ring. It never fills a section.

**The Tinted Gray Rule.** Secondary text on moss is tinted from sage or cream, never neutral gray.

## Typography
**Display and Headline Font:** Young Serif (Georgia fallback). Soft, sturdy, and human, with enough weight to hold the page at the scale it is used.
**Body and Label Font:** Albert Sans (system sans fallback), a calm geometric sans that stays readable at small sizes.

### Hierarchy
- **Display** (400, clamp 2.4rem to 4.25rem, 1.06, -0.02em): hero headline only, set one phrase per line.
- **Headline** (400, clamp 2rem to 3.25rem, 1.12, -0.01em): section headings, balanced wrapping.
- **Title** (400, 1.25rem to 1.4rem, 1.3): FAQ questions, step names, area names (larger in the list).
- **Body** (400, 1.0625rem, 1.7): paragraphs, capped near 38rem measure.
- **Label** (500, 0.95rem): buttons, nav, captions. Never below 0.9rem.

### Named Rules
**The One Serif Voice Rule.** Quotes, headings and questions are serif; instructions and explanation are sans. Never mix them within one sentence.

## Layout
Single column page of full-bleed bands inside a 76rem container with fluid side padding. Sections alternate ground (moss, cream, pale sage, night moss, cream, linen, moss) to pace the scroll. Two-column splits (about, FAQ, contact) collapse to one column at 52rem, with sticky side columns released on mobile. Section spacing is fluid (4.5rem to 8rem); more space always sits above a heading than below it. Breakpoints: 62rem (nav collapses to menu), 52rem (stack), 30rem (full-width buttons).

## Elevation & Depth
Flat and tonal. There are no shadows anywhere. Separation comes from ground color changes and 1px hairlines (moss at 18% opacity). The nav is the only translucent surface (cream with a light blur) because it must stay legible over every band.

### Named Rules
**The No Halo Rule.** No drop shadows, glows or glass panels as decoration. If something needs to stand apart, change its ground or give it a hairline.

## Shapes
Pills for every interactive control (100px). Large soft radius (1.5rem) for photographs; an arch (full round top, 1.5rem bottom) for the hero portrait. Note and callout boxes use 1rem. Hairlines, not boxes, divide lists.

## Components

### Buttons
Quiet, rounded and always the same size (3.1rem tall, 0.8rem by 1.8rem padding, 500 weight).
- **Primary:** Deep Moss fill, cream text, hover to Night Moss with a 2px lift.
- **Light:** Cream fill, Night Moss text; used only on moss grounds.
- **Ghost:** 1.5px currentColor border, no fill; hover adds a faint white tint (on moss) or pale sage (on light, with a moss border).
- **Focus:** 3px terracotta ring offset 3px (cream ring on moss grounds).

### Navigation
Sticky cream bar with hairline bottom border. Text links with a terracotta underline on hover. Below 62rem it becomes a menu button with an expanding panel and serif links. On mobile a fixed bottom bar repeats the primary button.

### Tags
Pale Sage pill, Night Moss text, hairline border, 0.9rem. Used for therapeutic approaches.

### FAQ
Native details and summary. Serif question, a Clay Deep chevron that rotates when open, answer in Soft Ink. One open at a time.

### Process Steps
Four numbered circles on a hairline. The last circle is filled moss to mark arrival at ongoing work.

### Testimonials
Serif quotes separated by a sage hairline on Night Moss. The first quote is set larger. Attribution in Sage Mist at 0.95rem.

## Do's and Don'ts

### Do:
- **Do** keep one primary action with identical wording: "Reserve Your Intro Call".
- **Do** let moss fields carry whole sections and keep terracotta to one accent word or detail.
- **Do** keep body text at 4.5:1 contrast or better and test accent colors on their actual ground.
- **Do** keep motion to the hero rise and 0.9s fades, and honor reduced motion.
- **Do** use the existing copy, testimonials and logo exactly as supplied.

### Don't:
- **Don't** add shadows, glows, glass panels, gradient text or sparkle.
- **Don't** fill a section with terracotta or use it for text on light grounds.
- **Don't** add urgency, countdowns, stock hands, pebbles or silhouettes.
- **Don't** use emoji or unicode glyphs as icons; use authored SVG in one stroke weight.
- **Don't** invent testimonials, credentials or ratings.
