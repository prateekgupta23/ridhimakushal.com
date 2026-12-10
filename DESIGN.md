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

<!-- impeccable:design-map -->
Name: Therapy With Ridhima
Colors: primary: moss #3d5a3e; secondary: sage #b8cbb9; tertiary: terracotta-deep #9c4f33; neutral: cream #f7f3ec; primary: moss-deep #2d4530
Fonts: Young Serif (display, headline, title); Albert Sans (body, label)
Type sizes: display 4.25rem, headline 3.25rem, title 1.4rem, body 1.0625rem, label 0.95rem
Spacing: page-pad clamp(1.25rem, 5vw, 4rem), section clamp(4.5rem, 9vw, 8rem), max-width 76rem
Radius: pill 100px, card 1.5rem, note 1rem
North Star: "The Quiet Conversation"
Rules:
- The One Warm Note Rule. Terracotta is a note, not a field.
- The Tinted Gray Rule. Secondary text on moss is tinted from sage or cream, never neutral gray.
- The One Serif Voice Rule. Quotes, headings and questions are serif; instructions and explanation are sans.
- The No Halo Rule. No drop shadows, glows or glass panels as decoration.
Don't:
- Don't add shadows, glows, glass panels, gradient text or sparkle.
- Don't fill a section with terracotta or use it for text on light grounds.
- Don't add urgency, countdowns, stock hands, pebbles or silhouettes.
- Don't use emoji or unicode glyphs as icons; use authored SVG in one stroke weight.
- Don't invent testimonials, credentials or ratings.
Do:
- Do keep one primary action with identical wording: "Reserve Your Intro Call".
- Do let moss fields carry whole sections and keep terracotta to one accent word or detail.
- Do keep body text at 4.5:1 contrast or better and test accent colors on their actual ground.
- Do keep motion to the hero rise and 0.9s fades, and honor reduced motion.
- Do use the existing copy, testimonials and logo exactly as supplied.
Components (11): Buttons, Navigation, Tags, FAQ, Process Steps, Testimonials, Primary Button, Light Button, Ghost Button, Approach Tag, FAQ Item
Full: .impeccable/design-full.md (read a section when you need its detail)
