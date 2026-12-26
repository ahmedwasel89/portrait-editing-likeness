---
name: portrait-editing-likeness
description: >-
  Preserve exact facial identity and likeness when editing photos of people,
  changing backgrounds, or turning mirror selfies into third-person shots.
  Use whenever the user asks to edit a portrait/person photo, change a photo's
  background, or adjust pose/framing (تعديل صورة، تغيير خلفية، تعديل صورة شخص).
---

# Portrait Editing & Facial Likeness Preservation

Follow these steps whenever the user asks to edit a photo of a person, change its background, or convert a selfie into a third-person photograph.

## Steps

1. **Inspect the source photo first**:
   - Use `view_file` to examine the attached photo before generating anything.
   - Check whether the person's face is clearly visible, well-lit, unoccluded, and angled cleanly enough to preserve exact likeness.

2. **Pause and ask for a clear face reference when needed**:
   - If the face is looking down/away, heavily shadowed, blurry, partially blocked (e.g., by a phone, hand, sunglasses, or mirror dirt), or at a difficult angle—**do not generate the edited image yet**.
   - Instead, politely ask the user to provide a second, clear reference photo of the face (front-facing or slight angle, good lighting, clear eyes and expression) so you can apply their exact features accurately onto the original photo.

3. **Preserve exact facial features during generation**:
   - Pass both the original photo (for body, outfit, accessories, and framing) and the clear face reference photo (if provided) in `ImagePaths`.
   - Explicitly instruct the image generator to keep the **exact same facial structure, eyes, eyebrows, nose, mouth, ears, jawline, cheeks, skin tone, hairline/head shape, and beard/hair details** with zero beautification, smoothing, or identity drift.
   - Keep the expression and head angle as faithful as possible to the reference photo(s) instead of inventing a new smile or gaze.
   - Match natural lighting, shadows, and camera realism seamlessly to the new background (and mirror-flip left/right accurately when converting from a mirror selfie to a third-person shot).

4. **Verify before replying**:
   - Visually compare the generated image against the reference face(s) for likeness drift, hand/finger artifacts, and outfit/accessory fidelity.
   - If the likeness noticeably shifted, flag it honestly to the user (or refine once with stricter identity instructions) rather than presenting it as an exact match.
