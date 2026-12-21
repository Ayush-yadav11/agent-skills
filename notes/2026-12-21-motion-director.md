# Motion director: four rules, packaged as a skill

**Source:** Instagram reel by Pawan Joshi (@b.w.pawan, "Brand_With_Pawan"), posted 19 December 2026.
https://www.instagram.com/reel/DhKOD1chwxw/
42 seconds, Hindi and Hinglish voiceover, screen-recorded motion graphics.

## What it is

An argument about why AI-generated motion looks cheap, and a fix: package four directing rules into a skill so a one-line prompt behaves like a director rather than a default.

The diagnosis: a one-line prompt leaves speed, light, camera, colour, easing and sound to the model. The model picks the safest option for each, and the safest option is the middle. Linear motion, no easing, one speed. That is what "cheap" looks like.

## The four rules

In the order the reel gives them:

1. **Movement.** Ease in and out, and carry follow-through. A real fish never swims in a straight line: the head turns first and the tail lags behind it. The tail's path is delayed secondary motion.
2. **Light.** One key source, everything else shadow. A single light from one direction, a lit surface, a soft shadow.
3. **Camera.** Slow push-in, and separate the subject from the background. Not a camera move plus a subject move at the same time.
4. **Sound.** Every beat gets a hit, and the hits land on the frames where the motion peaks. Without sound the movement has no life.

Packaged form, as the reel's SKILL.md card shows it:

- movement — ease, follow-through
- light — one key source
- camera — slow push, depth
- sound — hits on every beat

Then the claim: all of it lives in one skill, so the prompt is one line ("a koi in a lotus pond") and the output is directed.

## What is worth keeping

- **The diagnosis is the useful part.** Defaults cluster at the safe middle, and the safe middle reads as cheap. Naming that is more valuable than any single rule.
- **Head-leads-tail follow-through** and **single key light** are real craft, not vibes.
- **The workflow shape** is sound: put the directing rules in the skill, keep the prompt short. The rules belong in the skill precisely because a user should not have to type them.

## What to drop

- The 79 to 526 "decisions" counter is motion design for the argument, not a measurement. Do not cite the number.
- The REC HUD, the mixer panel, the koi art and the comment-to-DM gate are presentation.

## The honest caveat

The reel's skill is four headings and four sub-clauses. No numbers, no review loop, no output format, no medium. That is a paragraph, not a spec, and it will not reliably produce a directed animation on its own.

There is a public, MIT-licensed skill making the identical argument with far more substance: https://github.com/LEVYJOHAN/motion-director

Its SKILL.md carries a seven-step process (intake, direction card, shot plan, style frames, build, review loop, deliver), a bundled motion kit and render scripts, and 25 numbered laws with real numbers: entrances 300-700ms, exits at about 70% of entrance, stagger 40-110ms, hold after landing 0.25 to 0.9s, text readable for 0.3s per word plus 0.5s, accent colour under 10% of frame, one transition family per piece.

There is no evidence that the reel's version is that repo. The four rules differ: the repo has no lighting chapter, and it covers pacing, typography and colour that the reel never mentions. Same name, same thesis, likely the same family, not proven identical.

**If the goal is a skill to actually use, start from the public repo.** It is inspectable today and the reel's version sits behind a comment gate.
