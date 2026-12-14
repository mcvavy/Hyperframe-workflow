---
name: hyperframes-shot-direction
description: Plan or refine the visual direction of HyperFrames technical explainers, system diagrams, benchmark graphics, code walkthroughs, and presenter overlays. Use when a user wants a clean original visual, wants to adapt a reference clip, or needs a scene brief and style frames before animation.
---

# Direct a technical motion graphic

Read the current brief and the relevant notes in [the project editing vault](../../../editing-vault/README.md). Use the [worked cache brief](../../../CACHE-SHOT.md) when there is no shot brief yet. Read [the reference study](../../../editing-vault/TECHNICAL-EXPLAINER-REFERENCES.md) for an example of translating creator references into original direction.

## Decide what the viewer should see

1. Use the script or outline to identify where a visual would help. Mark script-based timing as provisional. Once narration or A-roll is cut in DaVinci Resolve, use the actual spoken cue in that cut. Locate it with Resolve markers, a timecoded transcript or playback. Record the episode timeline in/out and translate the cue to shot-relative animation time.
2. Identify the claim and check the evidence that the picture will imply. Look at the actual demo, code, trace, benchmark or relevant primary source. For a claim the viewer might mistake for observed behaviour, note the exact source file, trace or recording in the shot brief and identify what is inferred or staged. Mark illustrative values as such in the graphic. Write what the viewer should be able to explain after the shot.
3. When the visual approach is open, compare up to three different ways of explaining the same claim. A request simulation can show the mechanism, an annotated trace can show evidence, and a shared-axis comparison can show magnitude when measured timings exist. Keep the narration and available evidence constant. Show each approach as a rough hero frame or a short animatic and state what becomes clear, what detail is lost, and what asset is needed. Use the editor's selection when they want to choose. If the brief already specifies an approach or delegates the choice, proceed with it and give the reason.
4. Describe the selected setup and payoff. Keep objects in place across states when the differences matter. Define the visual priority, supporting evidence and actual presenter or caption space. For a new treatment, use one representative scene to establish the layout, type, line weights and motion before expanding it.

For a sequence of inserts, group the edited transcript by topic. Record the spoken anchor, viewer need and treatment for each span under review. Choose full-frame when evidence needs the space, an overlay when the footage supplies useful context, or A-roll alone when the speaker already carries the point. Re-anchor changed cues after a Resolve recut and check the affected duration, overlap and neighbouring handoffs in the cue sheet.

## Translate reference into direction

Use a specific timestamp and say what is observable. Record the visual hierarchy, what stays fixed, what changes, and where the viewer is meant to look. Use two or more samples when making a timing claim. Use narration or a transcript when tying motion to words. Label any timing that is only a proposal. If only text or a thumbnail is available, identify what that source actually supports and use the project's own style notes for visual decisions.

Transfer techniques to original assets and the user's own topic. For example, pair a diagram with the exact lines of real code that implement it. Use the viewer's reading order to decide which element gets contrast first. Treat a reference palette, font and layout as observations to evaluate against the project's style, facecam placement and playback size.

## Specify the motion

- For an animated system flow, define the actors and labelled routes first. Add each important transfer to the cue sheet with a source, destination, departure, arrival and the resulting state. Tie the state change to the same GSAP cue as the arrival unless the system behaviour calls for a delay. See the [cache example](../../../editing-vault/AMIGOSCODE-STUDY.md#2-plan-the-movement-as-events-on-a-stable-diagram).
- For a standalone technical explainer, sequence the question, mechanism, visible payoff and a real example when it adds value. Budget reading time for the payoff before adding supporting scenes. In an insert, use the surrounding narration to establish the question.
- Give each cue one dominant visual change. Add a second element when it directly supports the same claim, such as highlighting one source line as its matching route becomes active.
- Keep coordinates stable across comparisons. Keep a common axis when comparing values and label units and baseline as appropriate. Fade context just enough to give the current evidence priority.
- Choose an ease to describe the event. A packet can travel at constant speed. A cursor that arrives at a target can ease into the stop. Hold the outcome long enough to compare it. Use a plain cut when the next shot brings a new subject.
- Assign colour a meaning and back it up with text, a shape or position when a distinction matters. Use decoration only when it has an identifiable job. Remove widgets, gradients, glows, floating elements and kinetic text when they compete with the claim.

When presenting the plan, return the claim and source, the setup and payoff, the reference decision, and a cue sheet with shot times, visible changes and evidence. For requests to build, continue from the selected direction using the HyperFrames authoring skill when available. Keep the composition seekable and give its important elements stable IDs. For render critique, use the HyperFrames shot review skill.

## Upstream and updates

- The timed flow schedule and payoff-led sequence adapt [Amigoscode’s reviewed scene contract](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/flows-diagram/references/scene-contract.md) and [explainer skill](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/explainer-video/SKILL.md). Check the [current flow contract](https://github.com/amigoscode/skills/blob/main/skills/flows-diagram/references/scene-contract.md) and [current explainer skill](https://github.com/amigoscode/skills/blob/main/skills/explainer-video/SKILL.md) before revising the guidance.
- Transcript-led coverage and the choice between an insert, an overlay and A-roll alone were adapted from [Herk Edit Kit at the reviewed revision](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/.agents/skills/hyperframes-video-beats/SKILL.md). Check [the current skill](https://github.com/nateherkai/herk-edit-kit/blob/main/.agents/skills/hyperframes-video-beats/SKILL.md).
- Checking shot lengths and neighbouring edits after a revision was adapted from [Video Spec Builder at the reviewed revision](https://github.com/feicaiclub/video-spec-builder/blob/9e73275b35e827b8f7af4bca900790909d86e63e/references/workflow-iteration.md). Check [the current workflow](https://github.com/feicaiclub/video-spec-builder/blob/main/references/workflow-iteration.md).
- Claim provenance was adapted from [Tech to Motion at the reviewed revision](https://github.com/georgesmomo/tech-to-motion/tree/c59cfabf75650531aac5a27e7e79f6fc76e4d6ee/skills/tech-to-motion). Check [the upstream project](https://github.com/georgesmomo/tech-to-motion).
