# PS2 Character Sheet Prompt (locked)

One neutral prompt for everyone. Attach any photo of a person (selfie, gym mirror, tilted, close-up — doesn't matter), paste the prompt, generate.
Face identity, straight head, neutral outfit, and PS2 crunch are baked in. Works for male and female characters.

```
Character sheet of the person from the attached photo, rendered as a 3D character from a PlayStation 2 game (2002-2005). 16:9 landscape, three views of the same person side by side on one plain, seamless mid-grey background (#808080), with no borders or dividing lines, no text, no labels.

Face: keep their face exactly as it is in the attached photo, a one-to-one copy. Do not change, redesign, beautify or idealise any facial feature. Same face shape, jawline, forehead, cheekbones, eyes, eye shape, eye colour, eyebrows, nose, lips, ears, skin tone, facial hair, hairline, hairstyle and age, with the same proportions and spacing between features. Only the rendering changes to the PS2 style; the shapes of the face stay identical, and they must be instantly recognisable as the same person. Their face is sharp and detailed in every view where it is visible. No blur anywhere.

Head position rule: their head is straight and upright in every view, facing directly forward, level chin, no tilt, no angle, regardless of the head tilt or camera angle in the attached photo. Neutral expression, mouth closed, looking straight at the viewer.

Layout: left = large close-up portrait, head and shoulders. Middle = full-body front view. Right = full-body back view. Outfit in all views: plain black hoodie with the hood down and drawstrings, baggy dark cargo trousers, chunky white sneakers. Same neutral outfit for every character, male or female; do not feminise or masculinise the outfit or the body.

Authentic PS2 rendering, like a polished 2004-2005 PS2 character model: visibly low-poly geometry with slightly angular silhouette edges, chunky blocky hair made of flat textured planes instead of individual strands, low-resolution muddy textures with mild visible pixelation and light texture compression artifacts, flat vertex lighting with no soft shadows, no subsurface scattering, no modern PBR materials, slightly washed-out colours, mild hard aliasing on edges. Keep the face sharp, detailed and instantly recognisable; do not heavily pixelate, smear or blur it. No smooth realistic skin, no detailed fabric weave, no strand-by-strand hair, no soft studio lighting. Not PS3, not modern, not photorealistic, but not a degraded low-res screenshot either — a good-looking PS2 character model.
```

## Notes from testing (2026-12-29)

- **Photo quality matters more than the prompt.** Close-up wide-angle selfies make the face look puffy in the sheet because the sheet copies faithfully. A straighter photo taken further away gives a leaner, truer face.
- **Regenerating drifts the face — this is the big one.** Fresh generation from a photo can drift and puff the face even with this exact prompt (confirmed in testing: same prompt, tilted close-up selfie, bad result). Once you have a sheet you like, lock it and change outfits by editing that sheet ("keep the exact same person, face, style, layout; change only the outfit to..."). Treat fresh generation as a first draft to lock, not a repeatable exact output.
- **Shortening the prompt kills the PS2 style.** The long style paragraph is what stops it drifting into clean PS3/modern rendering. Keep it whole.
- To swap outfits, replace only the "Outfit in all views:" sentence. Example (tested, liked): "tailored black suit with no tie, white dress shirt with the top button open, black dress shoes."
- **Crunch level calibrated 2026-12-29 (evening).** First fresh run came out too clean; a heavy-crunch edit (heavy pixelation, smeared textures) was too much. Locked level is the balanced middle now in the style paragraph: blocky hair planes and muddy textures, face kept sharp. Fresh one-shot test of the updated prompt on a straight-on photo passed: face held, head straight, neutral hoodie outfit correct, balanced PS2 crunch without an edit pass. User approved that fresh test as "Perfect one" — this is the final locked version.
