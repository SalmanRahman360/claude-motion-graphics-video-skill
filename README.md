# Motion Graphics Video Generator Skill for Claude

**A Claude Agent Skill for creating professional motion graphics videos: kinetic typography, product promos, app videos, explainers, logo animation, lower thirds, animated charts and social media reels, built with Remotion, HyperFrames, GSAP and FFmpeg.**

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

```bash
git clone https://github.com/SalmanRahman360/claude-motion-graphics-video-skill.git ~/.claude/skills/motion-graphics-video-generator
```

The skill triggers automatically when you ask Claude to make a motion graphics video, animated text, promo, explainer, intro or reel, or to make a video look professional.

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
