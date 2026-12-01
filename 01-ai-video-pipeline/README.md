# AI short-video pipeline: dialogue → first frame → video → edit → captions → sound

A media production website I designed and run. It turns a written dialogue into a vertical short video ready to post. Paid AI models draw the opening shot, animate it and speak the lines. Editing, captions, sound effects and mixing run on our own server with ffmpeg, so the edit adds $0 to the render cost and gives the same result every time.

![Pipeline diagram](pipeline.svg)

Live page: [`index.html`](index.html) (static, opens without a server; on GitHub Pages it plays the example clip in the browser).

## Goal

A content team or an AI agent writes the dialogue once and gets an edited, captioned video with sound. The cost is shown before anything is paid for.

## How a video is made

1. **Dialogue.** The script is saved once as a dialogue (up to 600 characters, 9 spoken languages including Mandarin and Cantonese variants). The caption look (style, font, color, position, hook line) is saved with it, so every video made from that dialogue looks the same. The prompt, the spoken text and every on-screen text are checked against a content policy before any paid call.
2. **First frame.** An image model draws the opening shot in 9:16 from the preset's image prompt, with up to 3 reference photos. It runs under the same request id and the same cost booking as the video, so one click is one charge.
3. **Video (raw take).** An image-to-video model animates that frame and speaks the dialogue. The video prompt ends with "No subtitles or on-screen text", because captions are added later and can then be changed without paying for a new render. The raw take is always kept.
4. **Edit plan.** Each video has an edit plan in JSON: the phrases, a hook line, words to emphasise, up to 2 B-roll clips, a slow zoom (punch-in), a freeze frame with a call to action, an on-screen counter for list videos, and up to 12 sound effects placed after a phrase. See [02-auto-edit-engine](../02-auto-edit-engine/) for the format and the rules.
5. **B-roll (optional, paid).** A clip is either reused from the library (free) or rendered as an image plus a 6-second video. The price and the waiting time are quoted first; the user confirms, then pays. A clip that fails is left out and the edit still finishes.
6. **Visual edit.** B-roll is scaled and cropped to cover the frame (no black bars), then punch-in, freeze and the text/logo layers are drawn, in that order.
7. **Captions.** Timing comes from whisper.cpp running on our server: the words it hears are aligned to the script (Needleman-Wunsch), so captions show the script's exact words at the moment they are spoken. If the audio cannot be read, it falls back to timing from silence detection. Captions are written as ASS subtitles and burned in by libass in the same encode.
8. **Sound and output.** Sound effects come from a 24-sound catalog. Each effect peaks 8 dB below the loudest speech, the mix goes through a limiter, and the speech level is not changed. The result is a new library item linked to its raw take, ready to schedule.

## Tools

- AI models through one API: image models for the first frame, and image-to-video models (Kling 2.5 Turbo, Kling 3 Pro, Seedance, MiniMax H3) chosen per preset.
- Node.js server, ffmpeg (filters: overlay, perspective zoom, tpad freeze, ass, amix, alimiter, silencedetect), libass, whisper.cpp.
- MCP server so an AI agent can run every step with the same rules as the web app (generate, apply edit plan, edit video, list sound effects, read caption times).
- Built and maintained with a team of 22 Claude Code agents (front end, back end, QA, security, release, content roles).

## What is automated

Steps 1–8 above run without manual editing. Besides them:

- Paid calls are idempotent: a double click or a reload does not pay twice.
- The cost and time quote for a paid edit comes from the live price catalog and the median render time of the last 7 days.
- Long Mandarin caption lines are split into balanced pieces of at most 12 characters.

## Numbers you can check

| What | Value | Where it comes from |
|---|---|---|
| Presets in the catalog | 58 (54 video, 4 image) | `server/presets/templates.json` |
| Video presets per model | Kling 2.5 Turbo 25, Kling 3 Pro 21, Seedance 2.0 Fast 3, MiniMax H3 3, Seedance 2.5 2 | same file, `kind` and `model` fields |
| Spoken languages per dialogue | 9 | `LANGS` in `server/dialogs.js` |
| Caption styles | 6 (words, lines, podcast, dynamic, phrase, comedy) | `CAP_STYLES` in `server/post.js` |
| Sound effects in the catalog | 24, of which 4 can be synthesised by ffmpeg (no file needed) | `server/sfx.js` |
| Edit plans written for the first content calendar | 84 videos, 27 B-roll clips, 159 sound-effect cues | seed files `server/seed/edit-plans/*.json` |
| Unit test files for captions, phrases, the edit encoder and sound effects | 9 | `tests/unit/` |

File paths refer to the private codebase (checkout of 25 Nov 2026). The source code is not public; the files in this folder show how the pipeline works.

## Example output

The three test renders in [03-preset-test-renders](../03-preset-test-renders/) show steps 2 and 3: the first frame drawn by the image model and the 5-second video animated from it.

| First frame | Video |
|---|---|
| <img src="../03-preset-test-renders/chef-action-first-frame.jpg" width="200"> | <img src="../03-preset-test-renders/chef-action.gif" width="200"> |
