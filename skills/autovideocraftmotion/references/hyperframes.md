# HyperFrames production

Use the project’s pinned HyperFrames CLI version when present. Otherwise select and pin a verified release for a new project. The [official CLI skill](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/SKILL.md) documents command availability. HyperFrames needs Node.js 22.19+ and FFmpeg.

## Build to the actual audio

1. Confirm canvas, fps, exact target length, and shot boundaries. Treat the measured VO, including meaningful pauses, as the timing source. Derive caption cues from the actual spoken words.
2. Author a root HTML composition and separate scenes where useful. Set the root duration and dimensions explicitly. Use seekable animations such as paused GSAP timelines and register each by its composition ID. Keep fonts and media portable. Use reference treatments as visual direction and combine them with supplied or original assets. [Composition format](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/references/format.md)
3. Keep VO, music, and SFX editable as individual tracks. Use the composition's audio clip start times, durations, and levels. For a clean standalone VO, −16 LUFS integrated is a working target if appropriate to the delivery. Measure the mix separately, check true peak, and reduce music or SFX where speech is masked. [HyperFrames media skill](https://github.com/heygen-com/hyperframes/tree/main/skills/media-use)

## Audit, render, and package

Run commands from the composition folder with the pinned CLI. With the CLI available as `hyperframes`, the production sequence is:

```sh
hyperframes lint
hyperframes check --json
hyperframes snapshot
hyperframes preview
hyperframes render --quality delivery -o explainer.mp4
```

- Inspect a frame at the midpoint of every shot and around important transitions. Confirm readable copy, visible assets, caption safe areas for the selected format, and visible hold on the final takeaway.
- Preview the edit with sound. Check the real VO in the mix, caption sync, and SFX timing. Verify the final file with ffprobe and inspect decoded frames. Check duration, dimensions, frame rate, and required audio. Report any check that could not be completed.
- Include editable HTML, scene files, local assets, brief and VO script when applicable, and pinned tooling instructions. Keep caches and installed dependencies out of the shared bundle.
