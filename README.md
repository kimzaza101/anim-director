# anim-director

Antigravity (agy) skill: an animation director that interviews you first, pitches 3 visual
styles, then builds a short video with HyperFrames — preview before the final render.
Thai-safe captions (karaoke), free voice-over (edge-tts), 9:16 by default.

## Install

Needs Node.js 22+, FFmpeg, and the HyperFrames skills (`npx hyperframes update`).
Optional for free voice: `pip install edge-tts`.

```powershell
git clone https://github.com/kimzaza101/anim-director "$HOME\.gemini\antigravity-cli\skills\anim-director"
```

For the Antigravity IDE, clone (or copy) into `~/.gemini/antigravity/skills/anim-director` too.

## Use

In agy, from the folder where the video should go:

```
/anim-director ทำคลิปโปรโมตร้านหม่าล่า 30 วิ
```

Steps: interview → pick style → approve script + shot list → build → preview → final render + QA.
Styles live in `references/styles.md`; add your own there.
