---
name: character-reference-sheets
description: Use before making or changing any image that will be fed to a video model as a reference - character sheets, outfit or hairstyle changes, prop photos, scene masters, reverse shots, phone-screen images, first/last frame pairs. Covers neutral-light sheets, isolated props, scene cards with a fixed lighting sentence, asset layering, and a QA checklist.
---

# Reference sheets for consistent people, props and places

A reference image is an input to the video model, not finished art. Its job is to carry identity and structure while the video model does the acting and the final lighting. Everything below is our practice from several episodes of AI-video production. Where a claim is an observation rather than something a vendor states, it is marked "observed". Re-test on your own model.

Prompt wording, templates and examples are in [references/image-prompt-patterns.md](references/image-prompt-patterns.md).

## 1. Two lighting systems, never mixed

| | Characters and props | Scene masters and reverse shots |
|---|---|---|
| Goal | Clean identity, shape and material, so the video model can relight them for night, fire or cold interiors | Bake the look and mood of the scene into the asset |
| Background | Seamless 18 percent neutral grey | A complete real-looking space with fixed anchors |
| Light | Even, soft, front-facing neutral daylight, no heavy shadow, no colour cast, no blown highlights | One clearly named real light source with a colour temperature and a shadow direction |
| Style | Plain on purpose | Your series look, applied consistently |

## 2. Character sheets

- Layout: left, the approved face image untouched; right, a front full-body view and a back full-body view on neutral grey, all at one fixed height (pick a height such as 1536 px or more and never shrink a sheet to match a small face crop; small faces made whole sheets blurry in our runs).
- Make the front full-body view without the head and attach that headless view to video prompts (observed: a front view that includes a head competes with the face reference). Use a head-included version only for human review.
- The approved face is locked. Never pass the whole approved image through the generator repeatedly: observed, each full pass softens skin detail and drifts toward a symmetric, stiff face. To change hair, clothing or add a wound, edit locally and paste only the changed region back so the rest keeps its original pixels.
- Clothes: attach a real clothing photo as reference and say what each reference is for. Plain solid fabric on the chest; do not put name tags or logos on clothing unless the story needs them.
- Skin: real and even. Check cheeks and nose bridge at 200 percent zoom: faint freckles or smudges in a still became grey dirt marks once the video model rendered them in dark light.
- Do not make sheets for people who appear in one shot. Make them for recurring characters and for anyone who gets a close-up.
- The human chooses faces and looks. Produce candidates, number them, report facts (source, size), let the human pick.

## 3. Props

- Anything a person will hold, move, drop or pick up: one isolated product photo on seamless neutral grey, no hands, no fingers, no table or window ledge, no hook or stand. Observed: when a reference contains a hand or a background edge, multi-reference video models copy it into the video. State the size in the text prompt, not by a hand in the image.
- Fixed structures that never move (a window frame, a door) belong in the scene image state, not in separate prop images.
- Anything already filmed in an earlier episode: redraw from the clearest frame of the finished cut. Do not upload a low-resolution video frame itself.
- Scars and damage: write the body side, exact count and size in millimetres, and close the set ("this is the complete set"). Vague phrases like "many scars" made a pattern cover the whole hand.
- Do not attach reference images that already have the effect painted on (a glow, a light beam). Describe the effect in the video prompt and let the model grow it in the real scene; otherwise it pastes the painted effect.

## 4. Phone and computer screens

Readable text or an avatar on a screen: make an isolated device image on neutral grey, no hands, no room, with the screen content checked stroke by stroke. Let the video model place it in a character's own hand. Only when the text itself must change during the shot is a straight-on screen image or a post-production overlay appropriate.

## 5. Scenes

- One scene card per place: fixed layout anchors, one light source and colour temperature, a **standard lighting sentence** that every video prompt for that scene repeats word for word (this stopped shots in one place from drifting between different colour casts), and how doors and windows connect inside and outside.
- Respect physical size from the script: a thin partition wall is a few centimetres thick, a small closet is small. Otherwise the video model puts people in a space that does not exist.
- One empty image per camera direction. For a side or oblique angle, derive left and right oblique views from the master and name the direction in the file name; do not shoot a side angle from a front image.
- Position references contain no recognisable face. Never use a low-resolution video frame as a base.
- Same place at another time or weather: attach the approved master and relight it. Do not redraw from text. Check fixed furniture against the location notes.
- Reverse shot: write the camera's physical move and swap left and right explicitly (see the pattern page). For a new, complex room, make one 2 by 2 contact sheet (main view, reverse, outside in, inside out) to check the geometry before producing single images.

## 6. First/last frame pairs

When a shot should run from state A to state B without a person who must be recognised (a door opens, a light goes out, a bowl appears, text is typed):
1. Write three lines first: what the first frame shows, what the last frame shows, what happens between.
2. Draw the frame with more content first (usually the last one), at full resolution, and check detail.
3. Make the other frame by editing that single image to remove or change one thing only. Never redraw from a scene description: observed, that changes the camera and everything else.
4. Put the two side by side and check camera height, framing, horizon, light direction and colour temperature, fixed objects. Only the described change should differ.
5. This idea comes from a third-party creator's filmmaking workflow (second-hand, shown in a short video without a side-by-side result). Our own test supports the "remove one thing from one image" part: when a frame was edited to remove only a person, wording that said "redraw" changed the whole picture every time, and wording that said "remove only X, change nothing else" worked.
For shots that need people recognised by their sheets, do not attach first/last frames that contain people; use the pair only to make two empty "before" and "after" state images as references.

## 7. Asset layers

- Stable layer, made before the season: approved character sheets, recurring props, clean empty scene masters.
- Episode layer, made when that episode is next: damage states, special angles, screen images, effect particles, title cards. Pre-making dozens of such images for episodes that are later rewritten wastes them.
- Before drawing, search the asset index by modification date and reuse; do not redraw from memory. The same object drawn twice always differs: always edit the approved image.

## 8. QA before an image enters the library

1. Size and layout check: sheets at the fixed height, front view headless, back view not cropped, corners clean.
2. 200 percent look at faces and detail.
3. Stroke-by-stroke check of any text, in the language it will appear in.
4. Cross-check scene views against each other: doors, windows, street view, lighting.
5. Save the full prompt, reference list, actual pixel size and your observed facts next to the image in a text file of the same name.
6. Update the asset index and the handoff note.
