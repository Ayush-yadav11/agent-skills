---
name: design-qa
description: "A pre-publish visual pass for a site or app built by an agent. Use when a page is about to ship, when something looks subtly wrong and you cannot name why, or when reviewing AI-generated UI. Seventeen atomic rules, each with the symptom it prevents and the fix."
---

# Design QA

Run this before anything ships. Each rule is one check. Most take under a minute and most are the difference between "an agent built this" and "a person built this".

Work top to bottom. For each, find the symptom, apply the fix, then look again.

## Layout

**1. Fewer alignment lines.**
Symptom: the page has several competing vertical edges, and one stray edge makes the whole thing read as off.
Fix: pick one set of edges and snap every element to it. Count the vertical lines on the screen; if it is more than a handful, remove some.

**5. Buttons stay on one line.**
Symptom: a long label like "Start free trial" wraps to two lines on a small phone and the button grows.
Fix: shorten the label, reduce the type size at that breakpoint, or let the button grow horizontally. Never let a primary button wrap.

**9. Highlights stick out.**
Symptom: a sidebar or list highlight is inset inside its row, so the active item looks narrower than the rest and the eye reads it as a jump.
Fix: the highlight spans the full row width. Pad the text inside it, not the box.

**12. Nothing scrolls sideways.**
Symptom: one long string, usually a URL or an email, overflows the phone edge and the whole page wiggles.
Fix: `overflow-wrap: anywhere` on the container, or `min-width: 0` on the flex child. Test with the longest real string you have.

**17. Hang the quote marks.**
Symptom: a pull quote has its opening quote inline, so the first line is indented and no two lines start on the same edge.
Fix: negative `text-indent` equal to the quote mark's width, so the mark sits in the margin and the text aligns.

## Colour

**4. All shades from the same hue.**
Symptom: the card is one grey, the button another, the border a third, and the result reads as AI-generated. Mixed neutral tints are the single most common tell.
Fix: one hue family for every neutral. Take the darkest and lightest you need and interpolate between them; do not mix warm and cool greys.

**10. Respect the design system.**
Symptom: success and error states arrive in default saturated green and red that belong to no palette.
Fix: keep the semantics, re-tint the shade to the palette. A muted green is still success.

**14. Urgency in words, not only colour.**
Symptom: a due date is red and nothing else, so anyone who cannot distinguish that red sees no urgency at all.
Fix: state it in words. "Past due" plus a "Pay now" button, with the colour as reinforcement rather than the message.

**16. Tint shadows to the surface.**
Symptom: a neutral grey shadow under a saturated card looks dirty, like a smudge.
Fix: tint the shadow to the surface hue. A shadow on orange is a dark orange, not black at low opacity.

## Type

**7. Slashed zeros.**
Symptom: an access code or an amount shows plain zeros and someone reads 0 as O.
Fix: use a font feature or a face with slashed zeros wherever digits are read aloud or typed: `font-feature-settings: "zero" 1`.

**13. No thin small text.**
Symptom: a caption set in Thin or Light at 11px disappears on a phone in daylight.
Fix: Regular at minimum for anything under about 14px. Thin weights are for display sizes only.

## Motion

**3. 24fps or more.**
Symptom: an animation below 24 frames per second reads as choppy and cheap.
Fix: measure it. If it is below 24, simplify the animation or animate a cheaper property. Aim for 60.

**8. Fade overlaps as a group.**
Symptom: a stack of avatars fades one by one and the overlaps show through, so the group looks broken while it animates.
Fix: apply opacity to the group, not to each child.

## Responsive

**15. Full screens in `svh`, not `dvh`.**
Symptom: a hero set to `100dvh` jumps when the mobile browser hides its address bar, so the next section slides.
Fix: `100svh` for full-height sections. The small viewport is the stable one.

## Semantics and access

**2. Meta tags and a preview image.**
Symptom: the tab and every shared link say "Create Next App" or a bare domain.
Fix: title, description and an OG image. This is what Google and every group chat show.

**6. Eased gradients.**
Symptom: a straight linear fade over a photo leaves a visible hard line where it ends.
Fix: ease the gradient, or stack two stops so the falloff is soft.

**11. Keep the focus ring.**
Symptom: someone removed the outline to make it look cleaner, and now keyboard users cannot see where they are.
Fix: never `outline: none` without a replacement. Style the ring to match the design instead.

## How to run it

1. Open the page at a phone width and a desktop width, side by side.
2. Walk the list. For each rule, note the element and the symptom, not just a pass or fail.
3. Fix in one pass, then re-check the layout rules, because a fix to one edge usually moves another.
4. Screenshot before and after for anything you changed.
