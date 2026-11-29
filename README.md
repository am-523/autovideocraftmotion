<p align="center">
  <img src="assets/icon.png" width="112" height="112" alt="AutoVideoCraftMotion play-button mark">
</p>

<h1 align="center">AutoVideoCraftMotion</h1>

<p align="center"><strong>Turn a reference, storyboard, or voice-over into an editable Remotion explainer.</strong></p>

<p align="center">
  <a href="skills/autovideocraftmotion/SKILL.md"><img src="https://img.shields.io/badge/Agent%20Skill-Codex-121827?style=flat-square" alt="Codex agent skill"></a>
  <a href="https://www.remotion.dev/"><img src="https://img.shields.io/badge/Render-Remotion-645DFF?style=flat-square" alt="Rendered with Remotion"></a>
  <a href="https://github.com/JuneYaooo/rea-video"><img src="https://img.shields.io/badge/Shot%20Analysis-rea--video-008575?style=flat-square" alt="Shot analysis with rea-video"></a>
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

Run from your project directory.

```bash
git clone https://github.com/am-523/autovideocraftmotion.git
mkdir -p .agents/skills
cp -R autovideocraftmotion/skills/autovideocraftmotion .agents/skills/
```

</details>

## Try it

Attach the media to your Codex chat or point the agent at its path in your project.

> `$autovideocraftmotion` Use the attached reference video and my voice-over to make a 30-second product explainer. Follow the cut rhythm and UI motion. Ask me about any important choices the files leave open.

For analysis only:

> `$autovideocraftmotion` Break down this video shot by shot. Give me timecodes, transitions, motion notes, and audio cues.

## How it works

| You provide | The agent starts with |
| --- | --- |
| Example video | A shot-by-shot breakdown of cuts, motion, text, and audio cues |
| Reference image | Visual direction and an original shot sequence |
| Storyboard or script | Scene timing, on-screen copy, transitions, and asset needs |
| Voice-over | Spoken beats, pauses, and edit points |
| Multiple inputs | One scene plan aligned to the actual narration |

The agent asks up to three focused questions when key decisions are missing, such as runtime, aspect ratio, or which traits to carry over. For full production, it animates editable layers in Remotion, mixes narration, music, and effects, then verifies the MP4. You can also request a timecoded storyboard, an animatic, or a reference breakdown on its own.

## Tooling

- **Production** uses a Remotion project with Node.js and its renderer.
- **Reference video analysis** uses [rea-video](https://github.com/JuneYaooo/rea-video), which requires Python 3.10+ and FFmpeg and produces a structured `VIDEO.md` breakdown. The skill can use local FFmpeg inspection as a fallback.
- **Handoff** includes the verified MP4 and editable source when you request a finished video.

<p align="center">
  <a href="skills/autovideocraftmotion/SKILL.md">Read the skill</a> ·
  <a href="skills/autovideocraftmotion/references/reference-video.md">Reference video guide</a> ·
  <a href="skills/autovideocraftmotion/references/production.md">Production guide</a>
</p>
