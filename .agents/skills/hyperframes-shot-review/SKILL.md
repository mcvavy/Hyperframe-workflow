---
name: hyperframes-shot-review
description: Review a HyperFrames preview or export for technical clarity, art direction, readable pacing, and render defects. Use when an existing shot feels generic, a revision needs a before-and-after check, or a technical explainer is ready for editorial review.
---

# Review a technical motion graphic

Read the shot brief, cue sheet and selected style notes. Identify the exact export or preview, aspect ratio and frame rate when available. Use the [render-review workflow](../../../WORKFLOW.md#5-review-the-rendered-video) for technical verification. Use available HyperFrames checks and snapshots when the editable source is present.

## Inspect the actual evidence

- For a system flow, sample the active route and step across the arrival frame. Check that the packet takes the intended route and the destination changes at the intended moment. After a Resolve recut, compare the visible change and any captions with the spoken cue in the new cut.
- Inspect the setup, one frame during the explaining move, and the settled payoff. Check both sides of edits, state changes or loop joins that could create flashes or jumps. Watch at normal speed to judge timing. If a transition carries the same object across a cut, compare its position and size before and after the cut and inspect the overlap for flashes or gaps. A sampled frame can support a layout note. Use a sequence or playback for a motion claim, and the track or timing marks for spoken sync.
- Watch the shot muted and ask what a viewer can tell from the pictures. Verify factual values, directional arrows, causal order, labelled assumptions and consistent chart scales against the brief or source. Check that a source snippet is legible and actually proves the adjacent claim.
- Inspect at intended viewing size and, when available, in the DaVinci Resolve cut against the actual narration and neighbouring shots. Check the presenter and caption areas and whether the eye goes to the key evidence first. Compare successive states for unwanted layout shifts. Flag badges, extra copy or animated effects when they make a specific cue harder to read.
- Identify what caused a weak beat before prescribing a fix. Change the composition if the setup and payoff look too similar. Change timing when the design reads in stills but lands late. Change the evidence when the graphic looks polished but the claim is unsupported.
- For a motion defect, step through the decoded frames around it and compare them with the expected cue. If the export has the intended poses and spacing but live preview drops frames, use [GSAP Performance](../gsap-performance/SKILL.md) to investigate rendering cost.

## Check the delivery file

For final delivery, use the [local export verifier](scripts/verify-video.mjs) on the actual project export. Pass the expected duration, dimensions and frame rate from the brief, plus `--alpha` or `--no-audio` when appropriate. See the [example command](../../../editing-vault/COMMUNITY-SKILLS.md#check-an-export). Judge the actual composite and narration cues in Resolve if available.

## Upstream and updates

- The arrival check adapts [Amigoscode’s flow example at the reviewed revision](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/flows-diagram/assets/template/example-scene.jsx). Check [the current example](https://github.com/amigoscode/skills/blob/main/skills/flows-diagram/assets/template/example-scene.jsx). The [local study](../../../editing-vault/AMIGOSCODE-STUDY.md) explains how it maps to HyperFrames and Resolve.
- The export verifier comes from [HyperFrames Video Polish at the vendored revision](https://github.com/rocksstarcode/hyperframes-video-polish/tree/6a17e1a82cfdc75e17bf1326bf3523b778790277). Check [the upstream project](https://github.com/rocksstarcode/hyperframes-video-polish) before replacing the script. Its [MIT license](scripts/LICENSE-video-polish-qa) is bundled.
- The shared-object seam check was adapted from [Vox Explainer at the reviewed revision](https://github.com/heygen-com/hyperframes-community-skills/tree/ba7a0bb6d3567d124c51f6074625043bfe0b32eb/skills/vox-explainer). Check [the current community skill](https://github.com/heygen-com/hyperframes-community-skills/tree/main/skills/vox-explainer).

## Report and verify changes

Report the few findings that affect comprehension, presentation or delivery. Name the version, timestamp or range, visible element, observed defect, viewer impact and smallest useful change. Mark taste decisions and unverified observations as such. Examples:

- At 06.80 s, the database-facing route draws equal attention during the cache hit. Start receding the rail at the label change. Compare the frames immediately before the cut, at the cut and once the emphasis settles.
- At the benchmark payoff, two series use the same colour and have similar heights. Direct-label the tested cases and keep the axis and data unchanged.

When asked to fix a finding, compare the same moments in the revised output and check for unintended changes nearby. Report the evidence used and any meaningful unverified pass. Propose a vault note when a verified revision transfers beyond the current shot. Use the [vault closeout notes](../../../editing-vault/README.md#save-a-lesson-from-a-revision) to record its scope.
