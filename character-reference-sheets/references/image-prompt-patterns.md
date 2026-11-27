# Image prompt patterns for reference images

Written for current image models that read natural language (Nano Banana class). Test on your model; none of this is an official vendor rule unless stated.

## Six-part order

Write one paragraph per image in this order:
1. Kind of picture and camera: a real photograph, shot size, angle, camera height.
2. Subject and role of each reference image.
3. Clothing and materials: cut, fabric weave, wear, exact counts and sizes.
4. Layout: foreground, middle, background, position relative to fixed anchors.
5. Light: what object is the source, which side, colour temperature, where shadows fall.
6. Lens and surface texture: focal length, depth of field, skin and fabric texture.

Skip quality-word soup ("masterpiece, 8k, hyper-detailed") and parameters from other tools.

## Say what is there, not what is absent

Observed by us and widely reported by practitioners (not documented by a vendor): writing "no freckles", "no people", "no text", "no name tag" tends to produce those very things. Describe what the picture contains instead.

| Instead of | Write |
|---|---|
| no people | an empty street in still air |
| no text, no logo, no name tag | plain unmarked solid-colour fabric with a continuous weave across the chest |
| no plastic skin, no airbrushing | unretouched living skin with fine pores and fine downy hair along cheek and jaw |
| no freckles, no blemishes | clear, even-toned cheek and nose skin with fine realistic pores |
| no harsh shadows | soft, even, diffused neutral daylight lighting the subject uniformly from the front |
| not anime, not 3D render | a candid live-action photograph taken with a real camera |
| no props, empty hands | both arms relaxed at the sides, open fingers, bare empty hands |
| no hat, no scarf | an uncovered head and bare neck against a seamless mid-grey backdrop |
| no border, no labels | a full-bleed edge-to-edge photograph |

## Several reference images: assign roles in the first sentence

"Image 1 is only for the woman's facial bone structure, eye shape, nose, lips, hair and skin tone. Image 2 is only for the garment silhouette, fabric texture and colour, translated into real wearable clothing."

## Reverse shot: write the camera move and the swaps

Not "reverse angle of Image 1". Write: "The camera moves 180 degrees to the opposite corner of the same room as Image 1, at eye level. The tall window and desk that were back-left in Image 1 are now behind the camera; the sofa that was on the left wall now sits on the right wall; the door and kitchenette now face the camera. Keep the same floor, wall condition and the same light."

## Edit-only prompt (remove one thing)

```
Edit Image 1. Remove only: <the thing, and where it is in the frame>.
Do not change anything else. Keep exactly the same camera position, camera height, lens, framing, horizon line, light direction and colour temperature as Image 1.
Keep these exactly where they are: <fixed object one: where>; <fixed object two: where>.
Where <the thing> was, continue the <wall / floor / table surface> that is already around it in Image 1.
```

Change-one-state version: "Edit Image 1. Change only: <the thing> from <now> to <wanted>. Do not change anything else. Keep exactly the same camera ..." Do not use the words redraw, recreate or regenerate, and do not paste a whole scene description. Make a fix that needs three removals in three steps, comparing after each.

## Damage example

"Exactly two small round healed scars, each 4 to 5 millimetres across, faint pale matte skin, near the knuckles on the back of his left hand. This is the complete set of scars; the rest of the hand shows normal weathered skin." State sides in the person's own left and right, and say which side of the picture it appears on in front and back views.

## Character close-up pattern

"A candid head-and-shoulders photograph taken with a full-frame digital camera and an 85mm prime lens. Image 1 is the exact face reference: keep the bone structure, eye shape, nose bridge, lip curve and jawline. Subject: [age, background] [man or woman], natural bare-faced look, [hair], visible neckline of [garment]. Relaxed expression, lips softly closed, eyes toward the camera with one clean catch-light in each pupil. Clear, even-toned skin with fine pores and fine downy hair along the jaw. Soft diffused 5500K window light from 45 degrees to the side, balanced exposure that keeps texture on forehead and cheeks, softly blurred modern interior behind. A full-bleed single photograph."

## Dark scenes: avoid a hard black band

Observed once: a prompt line like "fill the lower 15 percent of the foreground edge with dark shadow" produced a literal hard black bar at the bottom. Ask for "full-bleed, edge-to-edge" content that fades smoothly toward the bottom edge, and check the last 40 pixel rows of the result.
