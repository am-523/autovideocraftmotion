# Remotion production

## Timing

Use the existing Remotion project when available. Otherwise create a local, lockfile-backed project. Check that Node.js and a compatible Remotion renderer are available. FFmpeg and ffprobe are useful for audio prep and media checks.

Pick composition dimensions, frame rate, and duration before laying out shots. Use the user’s delivery brief. As a fallback for an unspecified landscape explainer, 1920 × 1080 at 30 fps is a practical starting point. A vertical brief needs its own layout. Derive runtime from the actual narration when the target is flexible.

When ffprobe is available, measure the supplied audio with:

```sh
ffprobe -v error -show_entries format=duration -of csv=p=0 input.mp3
```

Plan timing from the final VO take, including any leading silence or padding introduced during prep. Convert absolute scene boundaries to frames using the composition FPS. Keep a single timeline with inclusive starts and exclusive ends. Adjacent scenes should meet at the same boundary unless a gap or overlap is intentional. Check that the last end equals the composition duration in frames. For example, 40 seconds at 30 fps is 1,200 frames.

Rough out that timeline with scratch timing if the final voice is pending. When it arrives, align the cuts again before rendering. Leave room for the final CTA to be read. When retiming is necessary, use pitch-preserving time stretch, keep the original take intact, and listen to the result.

## Picture and sound

- Use the same palette, typography, UI components, and spacing across related scenes. Use supplied screens directly where they are the main subject. Rebuild selected elements as separate layers when they need independent animation. Use an available image generation tool for supporting photos or illustrations when it serves the brief, or use suitable supplied assets. Keep files needed for rendering local to the project.
- Give each shot a readable focal action. Time cursor movement, taps, zooms, labels, and transitions around that action and the corresponding VO beat. Use deterministic frame-based animation so Studio and exported frames agree. Preview critical text at the intended display size.
- Keep narration, music, and sound effects separate and editable. Place click, pop, and transition sounds on visible actions. Lower music under narration and check that the mix avoids clipping and abrupt ends. Use an available voice tool when the user requests generated narration and the tool is authorized for the job. If the final voice cannot be created in the environment, deliver whatever the brief supports with a timed script or a clearly identified scratch track.
- Include Studio and render commands in the project handoff. Bundle the source, lockfile, and assets needed for rendering. Exclude installed dependencies, caches, and unrelated scratch files.

## Validate before handoff

1. Play the MP4 with sound. Inspect scene cuts, opening and closing frames, CTA hold, readability, missing assets, and audible sync. If playback is unavailable, inspect representative frames, inspect or measure available audio, and disclose the verification limit.
2. Check the rendered media metadata against the composition and requested output. When available, use:
   ```sh
   ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,avg_frame_rate,nb_frames -of json explainer.mp4
   ```
   Confirm video dimensions, frame rate, runtime, frame count when reported, and an audio stream when required.
3. Check the packaged project resolves its assets without absolute paths to the original workspace. Give the user the final media and editable source, plus a preview sheet only when it helps review the shots.
