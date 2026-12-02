# X article extract: Motion Design With Fable 5.2, the 12 Rules

## Capture details

- Article by wluha (`@cryptowluha`), published on X on 2026-11-25. Captured 2026-11-28. It is listed as a 12-minute read. [src-2026-11-28-003]
- This is a structured extract, not a full verbatim transcript. It preserves the 12-rule table and the article's main production workflow. [src-2026-11-28-003]
- The article presents the rules as an adaptation of the 12 principles from *The Illusion of Life*. Its definitions, prompt examples, film examples, and workflow are the author's own. The article says that naming a rule does not guarantee Fable follows it. [src-2026-11-28-003]
- This article is linked from the 15-repository post in [src-2026-11-28-002].

## The 12 rules

| Rule | Meaning in the article | Example instruction from the article |
| --- | --- | --- |
| Squash and stretch | Soft things change shape when they move or land. | “Squash 20% on landing, stretch on the way up, keep the volume the same.” |
| Anticipation | A small move in the opposite direction comes before the main move. | “Before every jump, a short crouch first.” |
| Staging | Each moment has one clear thing to look at. | “One focal point per shot, everything else darker or still.” |
| Straight ahead vs pose to pose | Simulate motion frame by frame, or set key poses and fill the gaps. | “Simulate the cloth, keyframe the character.” |
| Follow-through and overlap | Parts keep moving after the body stops, and they do not all move at once. | “Ears and tail settle 4 to 8 frames after the body.” |
| Slow in and slow out | Motion speeds up and slows down instead of starting or stopping instantly. | “Ease in and out of every move, no linear motion.” |
| Arcs | Living things move on curves, not straight lines. | “Hands, heads and thrown objects travel on arcs.” |
| Secondary action | A small extra movement supports the main action. | “While he types, his foot taps.” |
| Timing | The number of frames in a move affects its weight. | “The heavy box takes twice as long to land as the ball.” |
| Exaggeration | Push motion beyond realism so it reads on a phone screen. | “Exaggerate the reaction 30% past realistic.” |
| Solid drawing | Shapes keep volume and perspective across poses. | “Keep consistent volume and perspective in every pose.” |
| Appeal | The viewer wants to keep looking at the character. | “Simple readable silhouette, clear eyes, one strong colour.” |

The article calls the example instructions its wording, not a guaranteed formula. It recommends picking three to five rules for a piece and checking whether the render follows them. [src-2026-11-28-003]

## Main design guidance

- For weight, the article groups squash and stretch, anticipation, arcs, slow in and slow out, and timing. [src-2026-11-28-003]
- For code-driven animation, it distinguishes simulation from keyframing. Simulate cloth, hair, water, or particles. Use key poses for deliberate character movement. [src-2026-11-28-003]
- For interface motion, stagger elements so they do not move together. Let smaller parts settle after the main shape. The article gives 40 ms as one example stagger. [src-2026-11-28-003]
- For staging, choose one focal point and keep other motion still or subdued. The article suggests making two things stop moving when a shot feels busy. [src-2026-11-28-003]
- Use secondary motion to support the main action. Use exaggeration in timing and movement so the action reads on a phone. Use a clear silhouette, consistent volume, and a defined visual style. [src-2026-11-28-003]

## Article's suggested workflow

1. Set up Claude Code with Fable 5.2, FFmpeg, and Blender if the piece needs 3D. The article lists LottieFiles motion-design and Remotion skills as optional. These are the author's setup suggestions; nothing was installed. [src-2026-11-28-003]
2. Choose the format before the idea. The article gives starting formats for logo stings, UI promos, character loops, 3D scenes, and short stories. It maps each format to a size, length, and a small subset of the rules. The author says these are starting points, not laws. [src-2026-11-28-003]
3. Choose an engine. One route uses HTML, canvas, or Three.js in a browser. Another uses Python to drive Blender. For browser work, the article suggests rendering frames to PNG, such as with Playwright, instead of recording the screen. [src-2026-11-28-003]
4. Write a motion brief. Include the format, dimensions, length, frame rate, engine, story, timed beats, three to five selected rules, staging, camera, and style references. Ask for a timeline first. Approve it, then render a three-second test of the hardest beat before building the full piece. [src-2026-11-28-003]
5. Review frames in three passes: weight, overlap, then staging. Use a contact sheet for the full piece and a frame grid around the most important motion. Send one pass of notes at a time. [src-2026-11-28-003]
6. Render the full piece after the test passes review. Check the contact sheet again. Watch once with sound off and once on a phone. [src-2026-11-28-003]

The article's examples, view counts, production times, and claims about Fable 5.2 are author-reported. I did not reproduce the workflow or test the prompts. [src-2026-11-28-003]

## Sources

See [src-2026-11-28-003] for the original post, article link, and evidence boundaries.
