# Community additions for HyperFrames

The main workflow still starts with a technical claim and the edited Resolve narration. Use these additions when the shot needs their technique or the export needs an extra check.

| Source | What we use |
| --- | --- |
| [p5 Paint Animation](https://github.com/heygen-com/hyperframes-community-skills/tree/ba7a0bb6d3567d124c51f6074625043bfe0b32eb/skills/p5-paint-animation) | An optional write-on for a short handwritten heading or annotation. Use it where the act of drawing directs attention. Keep code, values and essential diagram labels legible with the project's normal typography. The pinned skill is [available in the lab](../.agents/skills/p5-paint-animation/SKILL.md). |
| [Vox Explainer](https://github.com/heygen-com/hyperframes-community-skills/tree/ba7a0bb6d3567d124c51f6074625043bfe0b32eb/skills/vox-explainer) | Follow a shared object across a cut when it helps the explanation. Inspect the overlap frames for a gap or an unintended background. Use the geometry that makes sense for our shot. |
| [Tech to Motion](https://github.com/georgesmomo/tech-to-motion/tree/c59cfabf75650531aac5a27e7e79f6fc76e4d6ee/skills/tech-to-motion) | Connect on-screen claims to actual evidence. In the brief, link non-obvious data, routes and failure states to the source and mark what is inferred or illustrative. |
| [Hyperframes Video Polish](https://github.com/rocksstarcode/hyperframes-video-polish/tree/6a17e1a82cfdc75e17bf1326bf3523b778790277) | Use its local export verifier for delivery checks. The review skill still judges whether the shot reads, plays at the right pace and works in the Resolve edit. |

The [community catalog](https://github.com/heygen-com/hyperframes-community-skills) also includes 3D speaker captions, session films, foldable-phone comparisons, Strudel music visuals and X profile cards. Those fit specific formats. The lab's standard technical insert uses the existing [direction skill](../.agents/skills/hyperframes-shot-direction/SKILL.md) and [review skill](../.agents/skills/hyperframes-shot-review/SKILL.md).

## Handwriting in a Resolve edit

Start with a short annotation. Decide whether it will sit on its own opaque plate or needs transparency. The supplied p5 write-on command renders an opaque MP4. If the design needs an annotation directly over footage, use a compatible transparent export or draw it in the shot's HyperFrames composition. Check the result over the actual background. The p5 renderer uses pinned npm dependencies and a compatible Chromium browser, as described in its setup notes.

## Check an export

The review skill includes the upstream verifier from Hyperframes Video Polish, with its [MIT license](../.agents/skills/hyperframes-shot-review/scripts/LICENSE-video-polish-qa). Run it from the lab root on a local export, using the shot brief's expected output settings. For the silent lab clip:

```bash
node .agents/skills/hyperframes-shot-review/scripts/verify-video.mjs \
  --video cache-hit.mp4 --expected-duration 14 --fps 30 \
  --width 1920 --height 1080 --no-audio
```

For a transparent overlay, add `--alpha` and check the actual composite in Resolve. For an export with narration or sound effects, omit `--no-audio`. The verifier checks stream properties and decoding. Use the Resolve playback check to judge the cue against the spoken line.
