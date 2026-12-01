# AI video production pipeline

Short-video work from a media production website I designed and run. AI models draw the first frame of a vertical video and animate it. Our own server then edits it with ffmpeg (B-roll, zoom, freeze frame, call to action, counter, captions, sound effects) for $0 extra per video; only the AI render is paid, and its price is shown before Generate.

Live pages: https://chunandika90.github.io/ai-video-production-pipeline/

| # | Work | Demo | Write-up |
|---|---|---|---|
| 1 | AI short-video pipeline: dialogue → first frame → video → edit → captions → sound | [page](01-ai-video-pipeline/index.html) | [README](01-ai-video-pipeline/README.md) |
| 2 | Automated short-video editor: one JSON plan in, an edited video out | [playground](02-auto-edit-engine/index.html) | [README](02-auto-edit-engine/README.md) |
| 3 | Preset test renders: AI-drawn first frame → 5-second video | [gallery](03-preset-test-renders/index.html) | [README](03-preset-test-renders/README.md) |

All pages are static HTML with no backend. The playground in work 2 runs a JavaScript port of the editing engine's validator and timeline; the engine itself and the app source are private. Everyone in the videos is AI-generated, not a real person.

Numbers in the write-ups come from the private codebase (checkout of 25 Nov 2026); each one names the file it was read from. Test screenshots are in the `screenshots/` folder of each work.
