# Preset test renders: first frame → 5-second video

Three test renders from the preset library of the media production website (see [01-ai-video-pipeline](../01-ai-video-pipeline/)). Each preset is a reusable prompt template with placeholders. A user fills in the brackets, the image model draws the first frame, and the video model animates it. Gallery page with playable videos: [`index.html`](index.html). Everyone in these clips is AI-generated, not a real person, and the product label is generated text, not a real brand.

| 3D cartoon presenter | Chef in action | UGC product review |
|---|---|---|
| <img src="cartoon-presenter.gif" width="220"> | <img src="chef-action.gif" width="220"> | <img src="ugc-review.gif" width="220"> |
| [first frame](cartoon-presenter-first-frame.jpg) · [MP4](cartoon-presenter.mp4) | [first frame](chef-action-first-frame.jpg) · [MP4](chef-action.mp4) | [first frame](ugc-review-first-frame.jpg) · [MP4](ugc-review.mp4) |

## Purpose

These renders tested three styles the content team needs: a stylised 3D explainer, a cinematic food shot and a handheld selfie review. In all three the face, the set and the hands stay consistent from the first frame to the end of the clip.

## The presets behind them

The template is what users see; the brackets are filled per brand. The sample is the filled-in version used to test the preset.

**3D cartoon presenter** (configured model: Kling 2.5 Turbo, 9:16)
- Template: `A cheerful original 3D cartoon presenter (soft stylized features, not a real person) stands next to [your board, screen or product] and explains [your topic] with big hand gestures, bright pastel set. Big title: "[your headline]".`
- Sample: `A cheerful original 3D cartoon presenter with soft stylized features stands next to a big whiteboard and explains with big hand gestures, bright pastel studio set, vertical 9:16.`

**Chef in action** (configured model: Kling 3 Pro, 9:16)
- Template: `A chef plates [your dish] in a busy open kitchen, flames in the background, steam rising, close-up of hands then a proud look to camera. End text: "[your menu or offer]".`
- Sample: `A chef in a white apron plates a steaming bowl of noodles in a busy open kitchen, flames in the background, steam rising, close-up of hands then a proud smile to camera, vertical 9:16.`

**UGC product review** (configured model: Kling 2.5 Turbo, 9:16)
- Template: `Selfie-style video of a friendly [age and look] creator holding [your product] up to the phone camera in a cozy bedroom, talking excitedly, natural window light, slight handheld shake. Ends with the product close to the lens and the text "[your offer]".`
- Sample: `Selfie-style video of a friendly young woman with a hijab holding a pastel skincare tube up to the phone camera in a cozy bedroom, talking excitedly, natural window light, slight handheld shake, vertical 9:16.`

The renders were made on 16 Nov 2026 while the presets were being written; the request log for these three takes was not kept. Today's chef sample asks for noodles and the take shows a rice dish, so either the sample was changed after this render or the model did not follow it. I show the presets as they are now and do not claim which exact prompt or model produced each file.

## Production steps

1. Write the template and a filled-in sample (prompt writing, framing, light, camera).
2. Image model draws the 9:16 first frame from the sample (source: 1728 × 3072).
3. Image-to-video model animates it (source: 1080 × 1920, 24 fps, 5.04 s, no audio track).

In the full pipeline, steps 2 and 3 run as one request with one cost booking, and the clip then goes to the automated editor for captions, zoom and sound ([02-auto-edit-engine](../02-auto-edit-engine/)). These three are raw takes without that edit.

## Files in this folder

| File | Format | Size |
|---|---|---|
| `*.mp4` | H.264, 720 × 1280, 24 fps, 5.04 s, re-encoded from the source with macOS `avconvert` (metadata removed) | 4.0–4.3 MB each |
| `*.gif` | 270 px wide, 10 fps, 50 frames, made from the MP4 with AVFoundation + ImageIO | 2.2–3.7 MB each |
| `*-first-frame.jpg` | 720 × 1280, resized from the source first frame | 125–167 KB each |
| `index.html` | gallery page, plays the three MP4s next to their first frames | static |
| `screenshots/page.png` | screenshot of the gallery page from the test | |

## Numbers you can check

| What | Value | Where it comes from |
|---|---|---|
| Presets in the library | 58 (54 video, 4 image) | `server/presets/templates.json` in the private codebase |
| Video presets on Kling 2.5 Turbo / Kling 3 Pro | 25 / 21 | same file |
| Duration, frame rate, resolution of these files | see the table above | read from the files with AVFoundation |
