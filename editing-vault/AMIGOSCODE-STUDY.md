# What to reuse from Amigoscode

Amigoscode publishes several ways to teach a technical concept. The closest match for the lab is `flows-diagram` for the mechanism and `explainer-video` for the story and timing. Their code shows two distinct pipelines. The flow renderer steps a React/SVG scene with Puppeteer and encodes frames with FFmpeg. The explainer uses a paused GSAP timeline in HyperFrames. For this lab, keep the flow design ideas and author the deliverable in HyperFrames against the edited narration in Resolve. [Reviewed repository snapshot](https://github.com/amigoscode/skills/tree/acf54fc1f107c1313305753ccca73e4778344d48) · [Current repository](https://github.com/amigoscode/skills)

## What each skill contributes

| Skill | What the source actually does | How it fits our workflow |
| --- | --- | --- |
| [Flows Diagram](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/flows-diagram/references/scene-contract.md) | Defines nodes and routes separately from a timed list of packets. The example derives visible packets and destination emphasis from the same events. A quick frame checks layout before a full render. | Use stable geometry, a small event schedule, and a destination state tied to arrival. Sample the setup, movement and result before rendering. |
| [Explainer Video](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/explainer-video/SKILL.md) | Plans a full vertical piece around one concept, with the longest beat reserved for the payoff. Measures individual VO clips, recomputes scene starts and offsets their transcripts onto the video timeline. | Use a short teaching sequence and preserve room to read the payoff. Take timing from the edited Resolve cut and map it once to shot-relative cues. Recheck the affected animation and captions after a recut. |
| [Infographic](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/infographic/SKILL.md) | Plans each drawing with explicit objects, labels and arrows. Sends three brand examples to Gemini to produce a raster diagram, then wraps it in HTML for capture. | Write the same concrete drawing instructions for a style frame. Build essential arrows, topology, code and technical labels as editable HTML or SVG. Choose a topology that can show the actual branches and feedback loops. |
| [Carousel](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/carousel/SKILL.md) | Feeds structured content into cover, content, comparison and outro templates. Uses distinct title types for code, commands and concepts. Produces slide images and optional derived formats. | When a social derivative is requested, turn the reviewed mechanism into a few stand-alone frames. Recompose for the destination aspect ratio and render actual code as text. |
| [X Card](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/x-card/SKILL.md) | Turns short, manually broken lines into a quote card with a separate caption and configured profile details and engagement counters. | For an occasional quote card, use one authentic quote and its source in our own design. |
| [Nano Banana](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/nanobanana/SKILL.md) and [Headshots](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/headshots/SKILL.md) | Provide reference-image editing and portrait variation pipelines using Gemini. | Relevant to a separate request for an illustration or portrait. Technical evidence in our inserts comes from the real source or a labelled original diagram. |
| [LinkedIn Poster](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/linkedin-poster/SKILL.md) | Takes prepared post copy and assets and uses a saved Playwright browser session to publish or schedule them. | The reusable idea is a handoff with approved copy, final media and alt text when a social derivative is requested. |

## Three techniques to use in the next shot

### 1. Give the demo the most space

Write the question, show the mechanism that answers it, then hold on the result long enough to read the evidence. A standalone explainer can add a real code example or use case. A short insert can begin at the mechanism if the presenter has already asked the question. In the 47.38-second Java stacks example, the demo starts at 25.67 seconds and has the longest scene slot at 8.91 seconds. Its following API scene moves from the abstraction to concrete syntax. Use the scene sequence as a study source and set the actual durations from our edit. [Java stacks composition](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/explainer-video/assets/example-stacks.html)

### 2. Plan the movement as events on a stable diagram

List the actors and labelled routes in the brief. For each transfer, record the source, destination, route, departure and arrival, and any state change on arrival. Include exceptional branches where they affect the claim being taught. Use that schedule to place GSAP moves and their state changes on the same paused timeline. In the Amigoscode example a packet follows an SVG path and the receiving node reacts as it arrives. A readable status change or a route accent can carry the same meaning in our design. [Flow scene contract](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/flows-diagram/references/scene-contract.md) · [Worked React/SVG scene](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/flows-diagram/assets/template/example-scene.jsx)

The existing [cache diagram](../compositions/diagram.html) already has the underlying moves. These selected events show how to write them down before building the next diagram.

| Event | Route | Departure → arrival at 30 fps | What the viewer should see |
| --- | --- | --- | --- |
| Miss lookup | Cache → database | Frames 60 → 84 | The request reaches the database. |
| Miss return | Database → cache | Frames 111 → 135 | The cache changes from empty to stored as the data returns. |
| Hit response | Cache → client | Frames 270 → 291 | The response reaches the client. The database stays idle and the shorter route becomes the payoff. |

This is the lab’s silent practice shot. For a narrated version, replace the practice timing with the corresponding word or editorial cue in the current Resolve cut. Read the graph at setup, mid-transfer, and arrival. Confirm that the destination label and active route still read at the smallest intended playback size. [Worked cache brief](../CACHE-SHOT.md)

### 3. Keep one source for timing, then check its consequences

The explainer's timing script derives the clip positions from measured audio and writes those positions back before a second script offsets the per-scene word timestamps. In our workflow, record the Resolve cut version and the timeline start of the dialogue export. Calculate the shot-relative time from the spoken cue and insert in-point. When the cut changes, update that mapping and compare the cue sheet, visible motion, and captions at the same moment in the new cut. [Timing patch](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/explainer-video/assets/patch-time.mjs) · [Transcript offset script](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/explainer-video/assets/merge-transcript.mjs)

## Repurpose an approved explainer

For a carousel or static companion, reuse the approved evidence and takeaways. Use one slide for the question, one or two for the mechanism or comparison, and a final slide for the practical implication. Use a still from the animation as a layout starting point. Add any labels needed to make it understandable without narration and recompose the frame at the target aspect ratio. Compare it with the original evidence and inspect the smallest text at phone width. Keep the copy, approved files and alt text together for handoff. [Carousel content types](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/carousel/references/title-formats.md) · [Comparison slide source](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/skills/carousel/templates/slides/comparison.mjs)

The published skills use Amigoscode’s brand and presets. In this lab the duration comes from the edit, the design comes from the project, and movement earns its place by showing a change that matters. Deliberate holds preserve reading time. The upstream scripts and example assets remain linked as reference material. [Upstream license](https://github.com/amigoscode/skills/blob/acf54fc1f107c1313305753ccca73e4778344d48/LICENSE)
