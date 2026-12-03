# Analyze a reference video

## Decide the deliverable

If the user asks how a clip was made, analyze it and deliver the breakdown. If they ask for an explainer inspired by the clip, use the breakdown to plan the new scenes and continue with the selected renderer. For a bare attachment with ambiguous intent, include one question in intake about the desired outcome or which traits to carry over. Inspect accessible footage while waiting. A clip supplied as footage for the edit only can go straight into the production workflow.

Use a readable local attachment or an accessible video URL. If a link is gated or the video cannot be retrieved, request the source file or a usable excerpt while working with any available storyboard, stills, or VO. Keep scratch frames and analysis in the workspace.

## Use rea-video when available

Use the [rea-video project](https://github.com/JuneYaooo/rea-video) as the shot analysis tool. It takes a local video and produces a linked `VIDEO.md` breakdown, a human-readable report, and visual evidence. Check `rea-video --help` and the installed version's command help. If missing and dependency installation is possible, use an isolated Python environment in the workspace. Upstream requires Python 3.10+ and FFmpeg. Use the environment's executable or activate it before running the CLI.

```sh
python3 -m venv work/rea-video-env
work/rea-video-env/bin/python -m pip install 'rea-video @ git+https://github.com/JuneYaooo/rea-video'
. work/rea-video-env/bin/activate
rea-video decompose "reference.mp4" -o "work/reference-breakdown" --no-vlm --lang en
rea-video summary "work/reference-breakdown/breakdown.json"
```

The project documents platform-specific installation and optional OCR and speech recognition in its [setup guide](https://github.com/JuneYaooo/rea-video/blob/main/skills/rea-video/references/setup.md). The base install is enough for shot analysis. Add OCR only when useful, or read visible text from frames. Stem separation can download models on first use. Use `--no-stems` when audio separation is unnecessary or downloads are unavailable. Use `--no-vlm` for local analysis, including when upstream preferences already enable external analysis. Sending clips to an external vision provider requires the user's authorization for that service.

Open `VIDEO.md` first and follow its links to the timeline and relevant shot notes. Check the clips or keyframes around important and low-confidence cuts. When image inspection is available, use upstream's `review` and `apply-review` workflow to put supported corrections in the report before sharing it. Check audio where available. Treat production-method labels and audio-source guesses as inferences, and say what evidence supports them. Leave undecidable items open. For languages the CLI does not support, write the user-facing breakdown in the user's language.

## Fallback with FFmpeg

If rea-video cannot run, measure the source with ffprobe and use FFmpeg to find candidate cuts. For example:

```sh
ffmpeg -hide_banner -i "reference.mp4" -vf "select='gt(scene,0.30)',showinfo" -an -f null -
```

Use the selected frames' `pts_time` as candidate boundaries, including time zero as the initial shot start. The threshold is a starting point. Verify against interval frames and closer samples around fades, match cuts, and rapid edits. Listen to available audio or use a timestamped transcript for important cues. Deliver a plain Markdown shot breakdown and disclose limits such as approximate cut points or unverified audio. Reserve the structured `VIDEO.md` handoff for real rea-video output.

## Map the reference to an editable production plan

For consequential shots, record the time range, narrative purpose, visible layers or framing, motion and transition, typography or caption treatment, audio cue, and assets needed. Note the observed traits separately from any inference about how the shot was built. For a breakdown-only request, link the shot summary and, when useful, the accompanying report or structured breakdown. If sharing `VIDEO.md`, include the linked report files as a bundle and check that their relative links resolve.

For a new video, translate each relevant technique into a shot for the user's product. Use editable composition layers for UI, type, layout motion, and graphic transitions. Use supplied or suitable newly created footage for shots that need it. Preserve the reference traits the user selected, such as cut rhythm or push-ins, while using the new video's brand, story, and assets. Align the new cuts to the user's VO and target runtime. Continue with [HyperFrames production](hyperframes.md) or [Remotion production](production.md), according to the selected renderer.
