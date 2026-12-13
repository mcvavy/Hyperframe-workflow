# Community additions for HyperFrames

The main workflow still starts with a technical claim and the edited Resolve narration. Use these additions when the shot needs their technique or the export needs an extra check.

| Source | What we use |
| --- | --- |
| [p5 Paint Animation](https://github.com/heygen-com/hyperframes-community-skills/tree/ba7a0bb6d3567d124c51f6074625043bfe0b32eb/skills/p5-paint-animation) | An optional write-on for a short handwritten heading or annotation. Use it where the act of drawing directs attention. Keep code, values and essential diagram labels legible with the project's normal typography. The pinned skill is [available in the lab](../.agents/skills/p5-paint-animation/SKILL.md). |
| [Vox Explainer](https://github.com/heygen-com/hyperframes-community-skills/tree/ba7a0bb6d3567d124c51f6074625043bfe0b32eb/skills/vox-explainer) | Follow a shared object across a cut when it helps the explanation. Inspect the overlap frames for a gap or an unintended background. Use the geometry that makes sense for our shot. |
| [Tech to Motion](https://github.com/georgesmomo/tech-to-motion/tree/c59cfabf75650531aac5a27e7e79f6fc76e4d6ee/skills/tech-to-motion) | Connect on-screen claims to actual evidence. In the brief, link non-obvious data, routes and failure states to the source and mark what is inferred or illustrative. |
| [Hyperframes Video Polish](https://github.com/rocksstarcode/hyperframes-video-polish/tree/6a17e1a82cfdc75e17bf1326bf3523b778790277) | Use its local export verifier for delivery checks. The review skill still judges whether the shot reads, plays at the right pace and works in the Resolve edit. |

The [community catalog](https://github.com/heygen-com/hyperframes-community-skills) also includes 3D speaker captions, session films, foldable-phone comparisons, Strudel music visuals and X profile cards. Those fit specific formats. The lab's standard technical insert uses the existing [direction skill](../.agents/skills/hyperframes-shot-direction/SKILL.md) and [review skill](../.agents/skills/hyperframes-shot-review/SKILL.md).

## GitHub shortlist

These are repository counts from the GitHub API on 13 December 2026. Relevance is judged against edited narration in Resolve, original technical graphics and a seekable render.

| Repository | Stars | Forks | Lab use |
| --- | ---: | ---: | --- |
| [HeyGen HyperFrames](https://github.com/heygen-com/hyperframes) | 101,862 | 9,666 | Existing authoring and render workflow. |
| [GreenSock GSAP Skills](https://github.com/greensock/gsap-skills) | 19,909 | 1,307 | Installed [Core](../.agents/skills/gsap-core/SKILL.md), [Timeline](../.agents/skills/gsap-timeline/SKILL.md) and [Performance](../.agents/skills/gsap-performance/SKILL.md). These cover tween mechanics, timing labels and preview cost. |
| [Herk Edit Kit](https://github.com/nateherkai/herk-edit-kit) | 3,565 | 790 | Adapted topic-based coverage to choose where a graphic helps, using our own art direction. |
| [Video Spec Builder](https://github.com/feicaiclub/video-spec-builder) | 1,101 | 129 | Adapted the revision check for cue lengths, handoffs and overlaps after a recut. |
| [HeyGen HyperFrames Launches](https://github.com/heygen-com/hyperframes-launches) | 770 | 82 | Reference source. Compare the [PR-to-video storyboard and composition](https://github.com/heygen-com/hyperframes-launches/tree/d7ac35069d74a3a437780579b3b7fe2f3eeace5f/pr-to-video-launch) to study how the source evidence gets staged. |
| [MotionClone](https://github.com/blixvip/MotionClone) | 722 | 77 | Reviewed as a reconstruction workflow. The lab's timed reference breakdown covers technique study for original shots. |
| [HyperFrames Motion Library](https://github.com/nutllwhy/hyperframes-motion-library) | 363 | 39 | Optional reference for charts and flows. Start with the lab's evidence and design system. |

For the installed GSAP skills, each manifest links to the exact upstream source, the current file and the GitHub comparison. Open the changed files and review the license and any new instructions before updating. The files from Herk Edit Kit and Video Spec Builder are referenced in the [shot direction skill](../.agents/skills/hyperframes-shot-direction/SKILL.md), beside the techniques adapted from them.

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
