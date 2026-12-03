---
name: autovideocraftmotion
description: Create voice-over-led short explainers about science, mysteries, knowledge, apps, and products from a title, reference, storyboard, or recorded voice-over. Analyze reference videos shot by shot, match them to Lemo Opuscar styles, or route requested remakes to HyperFrames Reverse. Recommend or randomly choose a catalog style, write a timed brief and ElevenLabs-ready script, then build and verify an editable HyperFrames project and MP4 after the voice-over arrives.
---

# AutoVideoCraftMotion

Start from whatever the user provides, including a title by itself. Reply in the user's language. A default short is 30 seconds, 1080 × 1920 (9:16), 30 fps, with the narration in the language of the request. Honor explicit overrides and preserve supplied copy or a storyboard the user wants to keep.

## 1. Choose the style

Use only entries from the [Lemo Opuscar style catalog](references/style-catalog.md) for named styles, recommendations, and random picks. Give the official style name and link when presenting options or committing to a choice.

- If the user gives a title and no catalog style, offer up to three matching options. Name one recommendation and explain what each style does for the specific story. Offer **Random** in the same choice. Use this turn for the style choice and any genuinely blocking input.
- If the user names a catalog entry, delegates the decision, or selects Random, proceed immediately. For Random, sample once from the catalog entries that fit the content and supplied constraints. Name the selected style and use it without a second approval.
- For a video example, read [the reference video workflow](references/reference-video.md) and inspect the footage before recommending a style. Route a request for analysis or a direct remake there immediately. For a new video based on an example, offer the closest catalog styles and explain which observed traits match. Use an editable FigCraft storyboard only when the user requests FigCraft.

## 2. Deliver the brief and VO script

- Verify factual premises before committing to the storyline. For mysteries, distinguish evidence and proposed explanations. For science, identify what the visuals need to demonstrate. For knowledge explainers, center one takeaway. When a title assumes an inaccurate or uncertain claim, adjust the framing and flag the change.
- After style selection, produce a concise production brief with audience, format, runtime, language, and style, plus a timecoded shot plan. Give each shot a narrative beat, visible action, short screen copy or captions, narration, and SFX cue as appropriate. Include sources for factual claims. Save `SPEC.md` in the project if working in a shared workspace.
- Give the user a clean VO script and a copy-ready version with light ElevenLabs audio tags. Design it to fit the planned runtime and use the shot plan to identify intended pauses. Keep timestamps and production notes outside the copy block. Save `VO.md` if working in a shared workspace.
- End this stage with a concrete handoff in the user's language. For example, “Generate VO-nya di ElevenLabs, terus drag file MP3 atau WAV ke chat ini. Gue pakai durasi dan jeda rekaman itu buat ngunci timing visual.” Wait for the audio before building the full edit. If the user asks the agent to generate audio and an authorized voice tool is available, generate and use that take directly. If the user asks for script or brief only, finish at that deliverable.

## 3. Build after the VO arrives

- When the user attaches audio in a follow-up to a prepared brief, treat it as the handoff. Reuse the agreed title, style, spec, and script from the conversation or workspace. Continue without asking for the same brief or a production confirmation.
- Measure the take and identify phrase boundaries from playback or a timestamped transcript. Adapt cut points and captions to the actual recording. If the runtime is flexible, let the narration and payoff set its length. For a fixed target, use available pauses or modest pitch-preserving retiming. Ask for a decision if a natural fit would require removing words or changing the requested runtime.
- If a usable VO is supplied at the start, skip the request for another take. Groom the brief around the actual audio. If the user requests an animatic, a silent video, or an SFX-only video, proceed with the timing that deliverable needs.
- For new videos, read [HyperFrames production](references/hyperframes.md). Use [Remotion production](references/production.md) for an existing Remotion project or when that renderer is explicitly requested.

## 4. Check and deliver

Audit the editable project, inspect representative frames, verify the rendered duration, dimensions, frame rate, and audio, and fix blocking issues before handoff. Deliver the MP4 and editable project with its assets and replay or render instructions. Give sources and any material deviations or verification limits. Publish externally only if the user asks for that action.
