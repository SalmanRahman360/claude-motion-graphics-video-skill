---
name: motion-graphics-video-generator
description: "Designs and builds professional motion graphics videos with Remotion, HyperFrames, GSAP or FFmpeg: kinetic typography, promos, explainers, product and app videos, logo animation, lower thirds, charts and social reels. Use when the user asks for a motion graphics video, animated text, promo, explainer, intro, or asks to make a video look professional."
---

# Motion Graphics Video Generator

Premium motion feels calm, deliberate and alive. Cheap motion bounces, pops,
crowds the frame, repeats the voice in text, and freezes. Code quality is
not the bottleneck, motion design craft is.

## Order of work, always

1. **Persona.** Name the one viewer: who they are, where they watch
   (phone, sound off), what they scroll past.
2. **Last frame first.** Write what the viewer should feel, believe or do
   at the last frame, as one sentence.
3. **Hook.** What stops the thumb in the first 1.5 seconds? Design it for
   the viewer, not the client. Something must move in the first 15 frames.
4. **Arc.** Hook, tension, turn, payoff, sign-off, with planned calm
   moments so the peaks land. One visual idea per beat.
5. **Script and voice first.** Lock the script, record or generate the
   voiceover, get word timings from the final audio, then time every
   graphic to those words and beats. Never type seconds by hand.
   Narration pace about 140 to 160 words per minute.
6. **Style frames.** Design 3 to 6 key stills and approve the look before
   animating. Design the static frame first: hierarchy, focal point,
   reading order, grid, margins. In motion the viewer gets fractions of
   a second, not minutes.
7. **Animate, render, look, fix, re-render.** Extract frames at key
   moments and inspect them. Never deliver an unverified render.

## Non-negotiable motion rules

1. **Never linear interpolation.** Every move gets an easing curve.
   Ease-out for entering, ease-in for leaving, ease both ends between
   points. Make the curve noticeably steep, a gentle default barely reads.
   Entrances prefer spring physics where the renderer supports it.
2. **Entrances animate 2 to 3 properties together**: opacity, translate,
   scale. A lone fade is forbidden.
3. **Stagger everything.** Lists, words, cards: 2 to 6 frame offsets.
   Nothing enters simultaneously. Letters 1 to 2 frames, words 2 to 4.
4. **Exits exist and are faster than entrances**, about 10 frames out
   against 20 in. The eye has already read it.
5. **Five-layer stack in every scene**, bottom to top: background mesh or
   rich varied background, assets, graphics and type, color grade,
   grain and vignette. Never a flat solid background.
6. **Nothing perfectly still.** Anything on screen over 2 seconds breathes:
   slow drift, 1 to 2 percent push still moving at the cut, or fine grain.
   Still images get a slow Ken Burns move, scale 1 to 1.08 with pan,
   as part of a designed scene, never as the whole video.
7. **Scene rhythm: hit, hold, build, hit.** Hold 15 to 20 still frames
   after a hit so it lands. Never over 90 frames without a new visual
   element in social video. Explainer scenes land one idea in 4 to 8
   seconds.
8. **One theme object** at the top of the project: colors, easings, spring
   presets, fonts. Never inline a hex color or easing in a component.
   All timing derives from fps, no magic frame numbers.
9. **Anticipation, overshoot, follow-through.** A small move opposite
   before the main move. Overshoot about 5 to 15 percent past target,
   settle in 4 to 8 frames. Secondary parts drag and arrive 2 to 5
   frames after the main shape. Nothing stops all at once.
10. **Weight.** Light things are snappy and bouncy, heavy things slower,
    squash more, bounce less. Match easing to intent: functional UI fast
    and clear, brand motion holds longer, playful overshoots more.
    At most one shake in a whole piece, on the single biggest impact.
    Avoid bounce, elastic and jitter in premium work.

## Typography and kinetic type

- Kinetic typography selects, it does not transcribe. Fewer words on
  screen than in the voice. If a graphic only repeats the voice, cut it.
  The piece must still read with the sound off, the mute test.
- 3 to 4 words per line, two lines at most, 2 to 6 words per moment.
  Break at natural pauses, never end a line on a small word.
- Reading time about 0.33 seconds per word. Hold a finished line long
  enough to read aloud twice. Music-led hold rule at 30 fps: 18 frames
  plus 6 frames per word.
- One emphasis per phrase: one accent color, weight or scale change.
  Two emphasized words cancel each other out. Numbers as numerals.
- Word entrance 6 to 10 frames for punchy social type, 12 to 20 for calm
  brand type. Reveal with a mask where it reads cleaner. Sync each word's
  landing to the spoken word.
- At most 2 display sizes on screen, key line about 1.6 times the lead.
  Wide typeface, never condensed for display. The brand font wins.
- Direction carries meaning: rising suggests growth, dropping a fall,
  opposite sides a comparison.
- Text readable at phone size: bold, high contrast against the actual
  background, dark backing over light scenes, card padded to its text.
  Verify on the lightest frame.

## Layout, color, brand

- Consistent system per brand: palette, icon style, line weight,
  transitions. Vary palette, layout and design language between brands
  and between videos. Never the same template recolored.
- Hierarchy: the most important element is biggest and moves first.
  Move only what the viewer should look at, staging and eye-tracing.
- Rich varied backgrounds, not merely changing color: gradients, mesh,
  shapes, texture, depth, parallax layers.
- Safe zones: 9:16 reserve top 220 px, right 160 px, bottom 420 to
  480 px for platform UI. 16:9 keep inside 90 percent title-safe.
- Accessibility: no rapid flashing, captions present and accurate,
  contrast checked.

## Renderer routing

| Job | Renderer |
|-----|----------|
| React compositions, data-driven, templated, captions, maps | Remotion, interpolate and spring |
| HTML/CSS video, catalog blocks, fast iteration | HyperFrames with GSAP, paused seekable timelines |
| Existing footage, trim, captions, encode | FFmpeg |
| 3D props, depth, parallax | three.js, Depth-Anything |
| Charts and diagrams | Remotion or HyperFrames, count-ups with settle-soft landing |

Determinism rule: every pixel at time t is a pure function of t.
Paused timelines only, no wall-clock playback, no randomness, no state
accumulating across frames. In HyperFrames register timelines on
window.__timelines keyed by composition id and never call play for
render-critical motion. In GSAP prefer transform aliases and autoAlpha,
never animate layout properties when transforms suffice, finite repeats.

## Sound

- Voice first, music bed ducked under it, SFX on hits and transitions.
- Cuts land on words or beats, at least 2 music beats between picture cuts.
- Loudness normalized, no clipping, voice intelligible over everything.
- Voiceover promos usually carry no music unless the brief asks.

## Deliverables and verification

- Versions per platform: 9:16 1080x1920, 16:9 1920x1080, 1:1 1080x1080,
  H.264/AAC MP4 with faststart, 30 fps unless fast motion needs 60.
- Render, extract frames at key moments, look at them, fix in order:
  text overflow or edge touching, spacing bugs, contrast on lightest
  frame, safe-zone violations, timing against voice, frozen holds.
- Check with ffprobe: duration, resolution, fps, audio present.
- Preview approved before posting, post at the agreed slot, report link.
- Turn every client note into a measurable rule, pixels, percent, frames,
  beats, easing, so it never needs saying twice.

## References

- Easing anchors and timing defaults: references/motion-taste.md
- Scene patterns and components: references/patterns.md
