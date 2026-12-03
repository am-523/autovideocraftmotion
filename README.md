<p align="center">
  <img src="assets/icon.png" width="112" height="112" alt="AutoVideoCraftMotion play-button mark">
</p>

<h1 align="center">AutoVideoCraftMotion</h1>

<p align="center"><strong>From a title to a voice-over-led video explainer.</strong></p>

<p align="center">
  Pick a Lemo Opuscar style, write the brief and ElevenLabs-ready script, then edit to the recorded take in HyperFrames. Start from a title or bring a video reference for shot-by-shot analysis with rea-video.
</p>

<p align="center">
  <a href="skills/autovideocraftmotion/SKILL.md"><img src="https://img.shields.io/badge/Agent%20Skill-Codex-121827?style=flat-square" alt="Codex agent skill"></a>
  <a href="https://github.com/heygen-com/hyperframes"><img src="https://img.shields.io/badge/Render-HyperFrames-645DFF?style=flat-square" alt="Render with HyperFrames"></a>
  <a href="skills/autovideocraftmotion/references/style-catalog.md"><img src="https://img.shields.io/badge/Style%20Catalog-99%20References-008575?style=flat-square" alt="99 style references"></a>
  <a href="skills/autovideocraftmotion/references/reference-video.md"><img src="https://img.shields.io/badge/Shot%20Analysis-rea--video-364563?style=flat-square" alt="Shot analysis with rea-video"></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#try-it">Try it</a> ·
  <a href="#how-it-works">How it works</a>
</p>

## Install

From your project directory, install the skill for Codex. The installer requires Node.js 22.20 or newer.

```bash
npx skills add am-523/autovideocraftmotion --skill autovideocraftmotion -a codex
```

<details>
<summary>Manual install for the current project</summary>

```bash
git clone https://github.com/am-523/autovideocraftmotion.git
mkdir -p .agents/skills
cp -R autovideocraftmotion/skills/autovideocraftmotion .agents/skills/
```

</details>

## Try it

> `$autovideocraftmotion` Bikin explainer “Kenapa Kita Ga Bisa Bersin Sambil Melek?”

The agent offers Lemo Opuscar style options with a recommendation and links to their demos. Reply with a catalog style name or **Random**. Reference images and clips help the agent find matching entries. The next handoff includes a brief, a timed scene plan, and an ElevenLabs-ready voice-over script. Generate or record the take, then drag the MP3 or WAV into the same chat. The agent uses that audio to time, build, audit, and render the video.

You can give the agent a head start:

> `$autovideocraftmotion` Make a 30-second science explainer about why the sky is blue. Pick a suitable style at random. Give me the brief and VO script first.

## How it works

| Stage | Output |
| --- | --- |
| **Choose a style** | Up to three options from the catalog, one recommendation, or a random fit |
| **Write the brief and VO** | Story beats, timecoded shots, on-screen copy, audio cues, and a tagged script |
| **Receive the recorded take** | Actual VO timing for the cuts, captions, and audio mix |
| **Produce and verify** | Editable HyperFrames project and render-ready media, plus the verified MP4 |

The default is a **30-second vertical short**. Use it for science and knowledge explainers, mysteries, or product videos. A supplied VO can go straight into timing. Attach a video reference for a shot-by-shot [rea-video](https://github.com/JuneYaooo/rea-video) breakdown and a match to the closest Lemo Opuscar styles. Ask for FigCraft when you want an editable visual storyboard. Remotion remains supported for existing projects and by request.

## Reference video workflow

> `$autovideocraftmotion` Bedah video yang gue lampirin, kasih style Lemo Opuscar yang paling dekat, terus adaptasi pacing-nya buat explainer gue.

Use [HyperFrames Reverse Any Video](https://github.com/heygen-com/hyperframes/tree/main/skills/reverse-any-video) when you ask for an editable rebuild of the source video. Native Reverse requires HyperFrames Pro. The skill also supports local breakdown and manual reconstruction in HyperFrames.

The [style catalog](skills/autovideocraftmotion/references/style-catalog.md) links to the 99 Lemo Opuscar references across 15 categories. [Lemo Opuscar by Lemomo (LemoLab)](https://github.com/lemomo-ai/lemo-opuscar)

<p align="center">
  <a href="skills/autovideocraftmotion/SKILL.md">Read the skill</a> ·
  <a href="skills/autovideocraftmotion/references/hyperframes.md">HyperFrames production</a> ·
  <a href="skills/autovideocraftmotion/references/reference-video.md">Reference video analysis</a>
</p>
