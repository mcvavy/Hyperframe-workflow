# HyperFrames production playbook

Use this for original technical explainers, especially a 5–15-second insert in a longer edit. The workflow combines Maciej Dziuba’s asset, reference, revision and memory practices with studio-style development of the message, style frames and animatic. [Maciej’s chapter notes](MACIEJ-VIDEO-NOTES.md) · [Professional sources and HyperFrames tutorial](README.md)

## Choose the workflow for the deliverable

Create a [production folder](projects/README.md) for the standalone graphic or episode. Pick the format, open the relevant notes in the [local editing vault](editing-vault/README.md), and put episode-specific choices in the shot brief.

| Workflow | What to approve first | What to build and review |
| --- | --- | --- |
| Technical insert or presenter overlay | One claim, its spoken cue, a representative frame from the edit, and the payoff still | One HyperFrames shot placed against the actual narration in DaVinci Resolve. For an overlay, reserve the presenter and caption regions and review over the footage. |
| Standalone explainer | The thesis, hero image, visual treatment, approximate duration, and sequence of ideas | One representative scene as a style and pacing test. Once accepted, build the remaining scenes against the same direction. |
| Reference or effect study | One technique and the relevant timestamp or range | A small original prototype, compared at the setup, action and payoff. A fidelity study on footage we have permission to recreate can use a side-by-side and a sheet of the largest differences. |
| Audio-reactive graphic | The actual track, the chosen excerpt, and what feature drives the motion | Derive the animation from the audio, then check quiet sections, obvious hits, and the start and end against the track. |

The first two routes are for channel production. A reference or effect study builds a reusable technique. The audio route applies when sound is the source of the graphic’s motion. [Setup lesson](https://whop.com/editingevolution/exp_vOWpOXYgiJtTHm/app/courses/cors_Z6mkWzkjt5wNY/lessons/lesn_wnJxzvX68vgog/) · [Reference rebuild lesson](https://whop.com/editingevolution/exp_vOWpOXYgiJtTHm/app/courses/cors_Z6mkWzkjt5wNY/lessons/lesn_1vVpVDO9qQ0qp/) · [Bonus explainer and visualizer lesson](https://whop.com/editingevolution/exp_vOWpOXYgiJtTHm/app/courses/cors_Z6mkWzkjt5wNY/lessons/lesn_M8swtLShBoUVo/)

## 1. Cut the story and mark the shot

Write the script or outline and mark the phrases where a graphic would help the viewer see a mechanism, compare states, or understand evidence. Use those phrases to sketch the visual before recording. A scratch narration gives you a first pass at the pacing.

Record the narration or A-roll and make a rough cut in DaVinci Resolve. For timing the graphic, work from that cut. A timecoded transcript helps when the delivery differs from the script, the speaker improvises, or there are many cues to find. For a short scripted passage, you can keep the script and mark the actual spoken words by ear in Resolve. If you transcribe raw footage, locate the cue again in the edited timeline before handing it off.

Put the Resolve timeline in/out, insert duration, exact spoken cue, and a little context on either side in the shot brief. Record the cut version if timing may change. Keep the shot clock separate from the episode clock. For example, if the insert starts at 01:12.00 and you say “stores a copy” at 01:16.50, the HyperFrames cue lands at 4.50 seconds within the shot. Write who watches it and what they should understand after one watch.

For a standalone technical explainer, plan the question, mechanism, payoff and real example in that order when it suits the story. For an animated diagram, add a source, destination, route and arrival state to the cues for the key transfers. The [Amigoscode study](editing-vault/AMIGOSCODE-STUDY.md) shows how to do this with the cache shot and how to reuse the approved material for a static companion or carousel.

Choose the format and treatment independently:

| Format | Where to start |
| --- | --- |
| Diagram insert | Draw the actors or resources that matter. Use motion to show direction, cause, identity, or elapsed time. |
| Screen walkthrough | Capture the real interaction and keep the cursor, field, or output relevant to the spoken cue visible. Record a close crop if the full UI becomes unreadable. |
| Presenter overlay | Mark the facecam, code and caption zones on a reference frame. Design the overlay around their actual position. |
| Short from long-form | Note which excerpt supplies the hook and which supplies the answer. Check context when splicing them. Recompose graphics for the vertical frame and test with player UI visible. |

**Pass condition:** the shot has one audience question, a precise claim, and a spoken or editorial cue. A reviewer can explain why the insert is needed at that moment.

## 2. Assemble the assets and style context

Start an **asset list per shot**. For each visual role, record a local file or element name, source and permitted use, the frame or range you need, and whether it is ready. Give the agent paths to the chosen assets. If a named asset is missing, mark the affected shot for a placeholder and identify what will replace it.

- **Claim and evidence.** Use your actual demo output, code sample, terminal capture, logs, traces, or measured data where the shot makes a factual claim. Record a version, capture date or measurement conditions when they matter. Use a labelled illustrative diagram when teaching the mechanism without a measurement.
- **Brand and identity.** Provide actual logo variants, local font files, palette, and a still of the type hierarchy. Use assets from the product or brand source when the identity matters. In a systems diagram, a plain original shape often explains the concept with less visual competition.
- **Framing and continuity.** Provide the A-roll or a representative frame and mark any protected regions. If the graphics cross a cut, provide entry and exit frames. For a screen capture, keep both the context crop and the legible detail if the shot uses both.
- **Sound and depth.** Record the voice cue early. Add music or effects where they carry the edit, and list the actual files. If a 3D model makes a spatial relationship easier to understand, check its source, appearance and readable angles in a quick study. As a test, compare matched stills with the candidate asset and a simple version.
- **Visual references.** Pick one primary reference for this shot, plus another if it answers a specific question the first cannot. Save the URL, exact timestamp and the one thing we want to learn. A reference is useful when the agent can describe its technique in plain terms.

An example reference note:

> At 00:07–00:09, track the moving object across the cut. It lands in the same part of the image, which lets the viewer orient without reading a new label. For our shot, keep the request path fixed when changing state. Use our own diagram, labels and motion timing.

Test uncertain treatments as short studies. Search the HyperFrames catalog before hand-coding a named effect. A reusable effect needs a sample, the inputs it accepts, the parameters that matter and the conditions it was designed for. Compare treated and untreated at the same time and crop. [HyperFrames motion graphics and catalog examples](https://hyperframes.heygen.com/tools/ai-motion-graphics)

**Pass condition:** every important visual has an identified source, and the agent can explain what the reference contributes to this particular shot.

## 3. Approve the stills and rough timing

A **style frame** is a still of a finished-looking beat. Start with the **hero frame**, the one image that most clearly proves the shot’s claim. For a comparison, show the result at a scale the viewer can understand. Ask for a setup and a payoff that show the relationship clearly at playback size. If the solution is uncertain, ask for three ideas with different explanatory approaches, such as a request route, a side-by-side timeline or an annotated trace. Choose by what a first-time viewer understands, the credibility of the assets, and how it will cut with the narration. For a recurring shot, start with the approved style frame.

An **animatic** puts the stills on the timeline against the scratch track or editorial cues. At this stage, check when each idea appears, how long it holds and what changes across cuts. Retiming is cheapest here. Make one decision per review round, such as choosing the framing or settling the pacing of the main claim. [Ordinary Folk’s studio process](https://www.ordinaryfolk.co/process) · [Crossroad Media’s cue-sheet workflow](https://crossroadmedia.ca/motion/)

**Pass condition:** setup and payoff read at phone size, the main effect lands on its cue, and the viewer has time to get the result. Save the accepted stills and cue sheet with the brief.

## 4. Build and revise the HyperFrames shot

Build from the accepted plan. Use the built-in `hyperframes` skill for authoring, `hyperframes-cli` for inspection and exports, and `hyperframes-registry` when sourcing a reusable effect or block. The official `style-sampling` and `reverse-any-video` workflows can help extract visual techniques when you have a viewable reference. Our adaptation can also be done with a written shot breakdown and a few frames. Maciej’s six custom skill roles map to the jobs below. We can run the jobs from this playbook without his private setup. [Maciej’s skill breakdown](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=1518s) · [HyperFrames skills](https://github.com/heygen-com/hyperframes)

| Job | What goes in | What comes out |
| --- | --- | --- |
| Maintain editing memory | Reviewed changes, evidence and the shot format | Proposed vault changes in the right scope |
| Analyse video | Export, cue sheet and approved stills | Timecoded observations with evidence |
| Hand off to the editor | Resolve timeline in/out, frame rate, aspect ratio, handles if needed, rendered shot | DaVinci Resolve placement and a playback check in context |
| Break down reference motion | Reference timestamp and material the agent can inspect | Plain-language description of timing, framing and what drives each move |
| Preview a style | Actual assets, claim and style notes | Comparable setup and payoff stills |
| Save a style or effect | Approved stills or animation plus the working source | A small style card or reusable component with an example |

Keep the implementation seekable and editable. Give the shot and its important elements stable IDs. Drive each action from the timeline and wire delivery settings to the project. For GSAP, use [Core](.agents/skills/gsap-core/SKILL.md) to choose tweens and eases, and [Timeline](.agents/skills/gsap-timeline/SKILL.md) to name spoken cues at shot-relative times. Use [Performance](.agents/skills/gsap-performance/SKILL.md) when heavy elements make a preview stutter. Local assets and explicit frames make before/after comparisons useful.

Use one editing surface at a time for a given composition. After reviewing changes in the desktop app, read the current project and its latest notes before resuming in the coding agent. In the preview, select the element, draw over the region, or mark a time range. Queue feedback together when changes are independent. Lead with the defect and what should happen on screen:

> At 06.80–07.13 in the shot, the second request starts but the database route still competes for attention. Recede that rail while keeping the three nodes fixed. The client and cache must read as the active path by 07.13. Compare the same frame range before and after.

When adjacent graphics feel disconnected, look for a common object, direction or reveal that can carry the eye. Use a clean cut when a new idea needs a reset. Review the result against the spoken context. [Maciej’s point and range revisions](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=677s)

## 5. Review the rendered video

| Pass | What to look for | How to verify |
| --- | --- | --- |
| Meaning | Unfounded claims, reversed directions, misleading diagrams or units | Compare with the source and spoken line. Ask a fresh viewer to explain the takeaway after one watch. |
| Technical | Missing assets, overflow, clipping, contrast, blank frames, accidental freezes | Run `hyperframes check --json`. Inspect opening, payoff, final frame and the frames around each cut. Spot-check the decoded MP4. |
| Pacing and motion | Late cues, text held too briefly or too long, repeated visuals, abrupt snaps, visible loop resets | Play at full speed, step through the suspect range, and compare with the cue sheet. Allow intentional holds. If the shot actually loops, compare the tail and head together. |
| Art direction | Incorrect icons, tiny hierarchy, empty frames, projection or shadows that hurt legibility, clutter over the presenter or screen | Compare matching moments with the approved frame and check them at phone size. Watch the insert between the surrounding A-roll shots. |
| Delivery | Format, duration, aspect ratio, cropping and audio | Probe the exported file. Play it in the target timeline, with neighbouring shots and actual captions or voice. |

Maciej’s Gemini review is an **optional second pair of eyes**. Supply the actual version and timebase, approved stills, cue sheet and any protected screen regions. Ask it to label each item as a confirmed defect if the evidence is clear, or a judgment call or uncertain observation when it is not. Verify reported flashes, frame timing and clipping in the export. Keep taste decisions with the editor. After each fix, rerun the relevant check and compare the same frames. Keep the last accepted render available if changes make it worse. [Maciej’s render review and false alarm](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=2388s) · [HyperFrames review lesson](https://hyperframes.heygen.com/lessons/review-and-correct)

A review ticket should contain **version · shot time · element · evidence · impact · expected result · disposition**. Use the disposition to record fixed, accepted as intentional, or unconfirmed after checking. Track revisions by filename or project history so the evidence points to the right export.

## 6. Save what earned reuse

Maciej’s vault is useful because it routes the agent to relevant notes for a format and a stage. Use the [local Markdown index](editing-vault/README.md) and the [visual craft notes](editing-vault/VISUALS.md). An index entry can look like `technical insert / comparing states → request-path notes, relevant references, asset list and review checklist`. Read only the entries relevant to the current shot. The main tutorial describes `FRAME.md`, `REFERENCES.md` and `REVIEW.md`. Add an asset list when needed and keep file links next to the decisions that use them. The [worked shot brief](CACHE-SHOT.md) contains the small-project versions of all four.

At closeout, look at accepted and rejected changes. For each candidate rule record its scope, situation, expected behaviour, and evidence. Promote it only if the result supports applying it to future shots in that scope. For example, a request comparison benefits from stable nodes across states. A short tied to a real benchmark needs actual units and values. A 14-second duration or this project’s blue accent belongs to this exercise until chosen for the series. Confirm new rules before treating them as style policy. [Maciej’s vault and rule approval](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=1627s)

## 7. Scale the proven workflow

When several graphics can be made independently, give each the approved style, source transcript and surrounding scene context. Give one reviewer responsibility for seeing them together in the cut. This is the quality-relevant part of Maciej’s sub-agent experiment. Multiple workers help throughput when shots have clear ownership and shared constraints. [Maciej’s multi-shot example](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=1930s)

Automate repeated tasks in order of how well you can inspect the output. Start with making candidate cue sheets, asset lists, frame reviews or versioned drafts. If you later add a remote runner or a trigger for Shorts, send it a project package with explicit inputs and a return format. Let it prepare candidates and surface defects. Review the output before publishing. [Maciej’s repurposing loop](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=1043s)

## Copyable prompts

**Shot planning and stills**

> Read this shot brief and the linked style and reference notes. Extract the single claim the viewer should be able to explain. For every proposed visual, identify the source asset and the job it does. Flag missing footage or data in the asset list. Produce setup and payoff stills using our material. If the metaphor is unclear, give me up to three distinct approaches and explain what each viewer will understand. Return a brief cue sheet with shot-relative times and the spoken anchors.

**Reach the first cut**

> Build the chosen stills and cue sheet as an editable HyperFrames shot. For a new multi-scene treatment, build the representative scene first and show it for review. Use the specified assets and the named style rules. Keep IDs stable for review. Show the cue and intended motion for each change. Run checks and capture settled moments plus frames around the seam. Give me the preview and identify decisions that still need a visual read.

**Independent review**

> Review this exact render against the shot brief, approved frames and cue sheet. Check the actual video where the issue is time-dependent. Return only timecoded observations with the affected element, evidence, impact and the smallest useful correction. Mark uncertain observations so I can replay them. Flag any taste call separately from defects such as a bad crop, wrong label or flash.

**Save the learning**

> Compare the final accepted version and review notes. Propose only the reusable lessons supported by specific evidence. For each, give the format and stage where it applies, an example, and where it should live in the vault. Keep creative decisions specific to this episode with its project files.
