# Motion Graphics Video Generator Skill for Claude

**A Claude Agent Skill for creating professional motion graphics videos: kinetic typography, product promos, app videos, explainers, logo animation, lower thirds, animated charts and social media reels, built with Remotion, HyperFrames, GSAP and FFmpeg.**

[![Download ZIP](https://img.shields.io/badge/Download-ZIP-2ea44f?style=for-the-badge&logo=github)](https://github.com/SalmanRahman360/claude-motion-graphics-video-skill/archive/refs/heads/main.zip) [![Star this repo](https://img.shields.io/github/stars/SalmanRahman360/claude-motion-graphics-video-skill?style=for-the-badge&logo=github&label=Star)](https://github.com/SalmanRahman360/claude-motion-graphics-video-skill)

Most AI-generated motion graphics look cheap: linear easing, opacity-only fades, everything entering at once, flat backgrounds, frozen holds. This skill teaches the agent the craft that fixes that, timing, easing, stagger, staging, typography choreography and a mandatory render, look, fix, re-render loop.

## What this motion graphics skill does

- Plans the video in the right order: viewer, last frame, hook, arc, script and voice first, style frames, then animation
- Kinetic typography synced to voiceover, 3 to 4 words per line, one accent word, reading-time rules
- Professional easing and timing defaults in frames, with named easing anchors for entrances, settling and kinetic words
- Five-layer scene stack: rich background, assets, type, color grade, grain and vignette, never a flat solid background
- Safe zones for TikTok, Reels and YouTube Shorts, readable type at phone size, mute test
- Renderer routing: Remotion for React video, HyperFrames with GSAP for HTML video, FFmpeg for footage
- Deterministic rendering rules so every frame is a pure function of time
- Verification checklist: extract frames, inspect, fix, re-render before delivery

## Install

No coding experience needed. Follow these steps:

1. **Download the skill.** Click the green **Download ZIP** button near the top of this page, then unzip the file. Or, if you use Git, clone it instead:

   ```bash
   git clone https://github.com/SalmanRahman360/claude-motion-graphics-video-skill.git ~/.claude/skills/motion-graphics-video-generator
   ```

2. **Put it where Claude looks for skills.** For Claude Code, move the unzipped folder into `~/.claude/skills/` so that `SKILL.md` sits inside it, for example `~/.claude/skills/claude-motion-graphics-video-skill/SKILL.md`. If your agent accepts skill uploads instead, upload the ZIP file there.
3. **Restart Claude** (close and reopen Claude Code, or start a new session) so it picks up the new skill.
4. **Just ask in plain words.** You do not need to name the skill or use any special command; it triggers automatically when you ask Claude to make a motion graphics video, animated text, promo, explainer, intro or reel, or to make a video look professional. For example:
   - "Make a 15-second kinetic typography reel for my app launch, vertical 9:16."
   - "Create a product promo video with animated text and a logo outro."
   - "Turn this script into an explainer video with motion graphics."

## How to use

Describe the video you want in plain words: what it is for, how long it should be, the format (for example 9:16 for Reels and Shorts, 16:9 for YouTube), any text, script or voiceover, and the style you like. Claude will plan the hook and scenes, build the animation, render it, check the frames and fix problems before delivering the video.

Copy-ready example prompts for promos, reels, explainers and more are in [examples/prompts.md](examples/prompts.md).

## Works well with

- [Remotion Agent Skills](https://github.com/remotion-dev/skills)
- [HyperFrames](https://github.com/heygen-com/hyperframes)
- GSAP, FFmpeg, three.js

## Structure

```
claude-motion-graphics-video-skill/
├── SKILL.md
└── references/
    ├── motion-taste.md   # easing anchors and timing defaults
    ├── patterns.md       # reusable scene components
└── examples/prompts.md   # copy-ready prompts
```

## Author

Made by **Salman Rahman** ([@SalmanRahman360](https://github.com/SalmanRahman360)), Android app developer and tech creator, Salman Digital Tech.

If this skill helps you make better motion graphics, a star is appreciated.

## Licence

MIT
