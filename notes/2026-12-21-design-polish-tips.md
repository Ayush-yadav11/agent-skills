# 17 design polish tips to give a coding agent

**Source:** Instagram reel by Charles Liu (@charles.unemployed), posted around 12 December 2026.
https://www.instagram.com/reel/Dg2mDu4Rx75/
Title on screen: "17 Design Polish Tips to Give Claude (Before you publish)".

## What it is

A pre-publish visual checklist for sites built with an agent. Seventeen atomic rules, each shown as a before-and-after with a one-line caption naming the gotcha. It is not about agent architecture or prompting; it is a design QA pass.

The reel's own format is worth copying for any checklist: a numbered list that fills in as you speak, and for each item one rule, one symptom, one visual proof.

## The seventeen

1. **Fewer alignment lines** — one stray edge is what looks off.
2. **Meta tags and a preview image** — it is what Google and group chats show.
3. **24fps or more** — below that, motion looks choppy.
4. **All shades the same hue** — mixed greys are a common AI tell.
5. **Buttons on one line** — long labels break on small phones.
6. **Eased gradients** — straight fades leave a hard line.
7. **Slashed zeros** — so nobody mixes up 0 and O.
8. **Fade overlaps as a group** — fading each one reveals the overlaps.
9. **Highlights stick out** — or the active row jumps sideways.
10. **Use the design system** — keep the meaning, change the shade.
11. **Keep the focus ring** — keyboard users lose their place.
12. **Nothing scrolls sideways** — otherwise the page wiggles on phones.
13. **No thin small text** — thin strokes vanish at small sizes.
14. **Urgency in words** — not everyone can see red.
15. **Full screens in svh** — hiding the address bar moves nothing.
16. **Tint shadows on colour** — grey shadows look dirty on colour.
17. **Hang the quote marks** — then every line starts on one edge.

## What is worth keeping

Most of the value is in seven items that carry real implementation detail:

- **Meta tags and OG image** (2): title, description, preview image.
- **Slashed zeros** (7): `font-feature-settings: "zero" 1`.
- **No horizontal scroll** (12): `overflow-wrap: anywhere`, `min-width: 0` on flex children.
- **Urgency in words** (14): colour as reinforcement, never as the message.
- **`svh` not `dvh`** (15): the mobile address bar moves `dvh` and shifts the layout.
- **Tinted shadows** (16): shadow colour follows the surface hue.
- **Hanging punctuation** (17): negative `text-indent`.

## What to drop

- Item 10 only means "re-tint semantic colours to your palette" and is useless without a palette. Keep the principle, drop the wording.
- The comment-to-DM funnel and the before/after mockup style are presentation, not method.

## Promoted

The repeatable version of this lives in [skills/design-qa/SKILL.md](../../skills/design-qa/SKILL.md).
