# Directing motion graphics with HyperFrames

A research-backed tutorial for making technical explainers with Codex or Cursor, HyperFrames, and DaVinci Resolve. The worked example is a 14-second, 1920 × 1080 diagram of a cache miss and a subsequent hit. Open [the scene](compositions/diagram.html) and [the root composition](index.html) to follow along.

**Start with one visual argument.** In this exercise the first request goes out to the database, while the second travels only as far as the cache. You can see the difference because both requests run through the same diagram. That choice does more explaining than any entrance effect could.

[Watch the finished exercise](cache-hit.mp4) · [Inspect eight decoded frames](frame-review.jpg)

The render passed HyperFrames lint, runtime, layout and contrast checks. FFprobe reported 420 H.264 frames at 30 fps. The review sheet reads left to right, with the miss on the top row and the hit on the bottom row.

## Production workflow and references

- [New project layout and handoff](projects/README.md) explains where to put a shot, its assets and its Resolve exports.
- [Production playbook](WORKFLOW.md) combines Maciej’s asset and revision system with the professional workflows below.
- [Local editing vault](editing-vault/README.md) routes each format to the right playbook and visual craft notes.
- [Amigoscode workflow study](editing-vault/AMIGOSCODE-STUDY.md) shows what we adopted for diagrams, narration timing, and repurposing.
- [Complete chapter notes](MACIEJ-VIDEO-NOTES.md) walk through the full transcript with timestamps and how each practice transfers.
- [Worked cache shot brief](CACHE-SHOT.md) shows the asset list, style frames, cue sheet and review evidence, with a template for the next shot.

## Project skills

Open `hyperframes-motion-lab` as the Codex project so Codex discovers its `.agents/skills/` folder. Describe the job in plain English and Codex can pick skills whose descriptions match. Mention a skill by name when you want to make sure Codex uses it or want to start at a specific stage. [How Codex discovers and invokes skills](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)

| When | Skill | What you get |
| --- | --- | --- |
| You have an edited Resolve cue, a technical claim or a style reference | [`$hyperframes-shot-direction`](.agents/skills/hyperframes-shot-direction/SKILL.md) | A shot plan with evidence, visual direction and cues tied to narration. |
| The shot plan is ready to build | `$hyperframes` with [`$gsap-core`](.agents/skills/gsap-core/SKILL.md) and [`$gsap-timeline`](.agents/skills/gsap-timeline/SKILL.md) as needed | An editable composition. Core guides individual movements and easing. Timeline sequences those movements at named cues. |
| You need to preview, inspect or render the composition | `$hyperframes-cli` | The preview, checks or export. Use `$hyperframes-registry` when you need to find an editable block or effect. |
| You have a preview or export and want feedback | [`$hyperframes-shot-review`](.agents/skills/hyperframes-shot-review/SKILL.md) | Timecoded notes on clarity, timing, delivery and the fit with the Resolve cut. |
| The preview stutters or takes too long to draw | [`$gsap-performance`](.agents/skills/gsap-performance/SKILL.md) | A diagnosis of animation and layout cost. Review the actual export for pacing. |
| A short handwritten mark would draw attention to the evidence | [`$p5-paint-animation`](.agents/skills/p5-paint-animation/SKILL.md) | An optional write-on effect. Its standard export is an opaque MP4. |

Start with a shot plan when the look or timing is still open. For example, ask “Use `$hyperframes-shot-direction` to plan a graphic for this Resolve cue. Keep the key evidence visible and show me the hero frame before animating.” Once the composition exists, ask “Use `$hyperframes-shot-review` to compare this export with the cue sheet and flag anything that is hard to read or lands late.”

The [production playbook](WORKFLOW.md) explains the stages in more detail. The [community skills notes](editing-vault/COMMUNITY-SKILLS.md) cover the GitHub sources and export verifier. Each imported skill links to its pinned source and the current upstream version.

## What to take from Maciej Dziuba’s tutorial

- At **11:17** he revises individual points in the preview. Ask for a change to one object and one time range, then compare the same timestamp in the next version. [Revision chapter](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=677s)
- At **14:17** he brings in his own assets. For your channel, use a capture from your actual demo, its real terminal output, or a diagram you can defend technically. This makes the picture specific to the episode. [Assets chapter](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=857s)
- At **22:43** he distinguishes between a video’s format and its look. A narrated systems explainer is a format. Pastel surfaces, handwritten annotations and moving request dots are visual choices. Keep timestamped reference notes describing what each choice does. At **27:07** he describes keeping those references and decisions in a vault. Three Markdown files beside your project are enough to start. [References chapter](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=1363s) · [Memory chapter](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=1627s)
- At **31:35** he says he prefers making long-form trimming decisions in Premiere Pro. The equivalent on your setup is to cut the explanation in DaVinci Resolve, then use HyperFrames for the shots where graphics do explanatory work. [Editing chapter](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=1895s)
- At **39:48** he describes review iterations that caught tiny elements, an unintended flash, short reading time and a loop that popped, along with a false alarm. Borrow the defect list and the timestamped comparisons. Use model feedback as leads to check during playback. [Render-review chapter](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=2388s)

The breakdown above comes from the chapter list and auto-generated transcript.

## Workflows worth studying

| Published workflow | What the source shows | What to try |
| --- | --- | --- |
| [Ordinary Folk’s studio process](https://www.ordinaryfolk.co/process) and [Drew Jackson’s Webflow case study](https://drewjackson.tv/work/webflow/) | The studio develops the message and visual approach before detailed animation. It considers sound from the start and brings composers in once an animatic exists. A credited Webflow animator explains how he combined a physics simulation with manual keyframes in his shot. | Spend a round on static frames and a round on timing. For product videos, establish what the actual interface must prove before styling it. |
| [HeyGen’s HyperFrames launch film](https://github.com/heygen-com/hyperframes-launch-video) | A released HyperFrames project with a script, storyboard, source, and 17 sub-compositions. Its [handoff](https://github.com/heygen-com/hyperframes-launch-video/blob/main/HANDOFF.md) traces black flashes between scenes to timing gaps and timelines that ended before their slots. | Open the storyboard alongside the root HTML. Trace one beat to its composition. Check the frame before and after every boundary in your own multi-scene project. |
| [Amigoscode’s technical explainer skill](https://github.com/amigoscode/skills/blob/main/skills/explainer-video/SKILL.md) | A HyperFrames pipeline with a defined narrative sequence, a brand design file, timed narration, captions and effects. The published skill documents the general workflow. | Reuse the sequence of mechanism → payoff → real example. Give the payoff time to read and build around the real object, such as a trace, query, request or stack operation. |
| [Cal Leblanc’s Crossroad Media workflow](https://crossroadmedia.ca/motion/) | A practitioner describes timing graphics to spoken words, maintaining a style and motion library, and reviewing the script, plan and first cut. | Record first. Use a sentence-by-sentence cue sheet and review the first cut in its actual social or editorial context. |
| [Cole Medin’s Archon pipeline](https://github.com/coleam00/hyperframes-ai-video-generation) | A public automation example. It researches, drafts narration, derives timing anchors, fills an HTML/GSAP template and opens a local preview. Its workflow leaves final rendering as a manual step. | Once you have a design you want to repeat, automate transcript parsing, timing sheets and known components. The repository is a reference for automation and handoff. |
| [Giant Ant co-founder Jay Grandin on the studio’s process](https://motionhatch.com/098-how-giant-ant-became-a-leading-motion-design-studio-jay-grandin) | Grandin describes distinct creative stages and how the team adapts its process to the brief and available material, including projects that arrive with developed animatics. | Review the decision each stage is meant to settle. Layout feedback belongs on a style frame. Reading-time feedback belongs on a timed cut. |

HeyGen, Amigoscode and Crossroad Media document HyperFrames use. Ordinary Folk and Giant Ant supply transferable motion-design practice. Cole’s repository documents automation. The sources show how these teams work. The quality tests below are practical criteria for your own videos.

For the technical videos you liked, Arjay McCandless describes manually trimming footage, transcribing with Whisper, researching the topic, generating three visual approaches and choosing or combining them after review. He describes a Remotion-based workflow. In HyperFrames, you can do the selection cheaply with three still concepts before implementing motion. [Arjay’s workflow](https://www.linkedin.com/posts/arjay-mccandless-9178b4198_people-literally-screen-record-the-graphics-activity-7444388386213175297-nZEZ)

## Pick the production route

- **Explainer inside a long-form video.** Cut the recorded explanation in DaVinci Resolve. Mark the exact sentence that needs a diagram. Build that 5–15-second insert in HyperFrames, then put it on the main timeline. This is the fastest route for the kind of channel you’ve been exploring.
- **Standalone technical Short.** Record a scratch read, create a beat sheet and build one composition per genuinely different visual setup. Time the finished read first. Use HyperFrames for the whole sequence if its editorial needs are straightforward. Check the framing in the target player with its overlays visible.
- **Recurring series.** Once two or three episodes have established your visual language, keep reusable components for a request path, code highlight, trace waterfall, or before/after diagram. Feed each component real episode data and design one shot per episode around the insight specific to it.

## Build the cache exercise in six passes

### 1. Define the teaching outcome

Write what a viewer should be able to explain after one watch: “A miss reaches the database and stores a copy. A later hit is served directly from the cache.” The lab illustrates a simplified read-through cache. Request durations are illustrative. For a real benchmark, use captured timings, show units, and state your test setup.

For an A-roll insert, mark the actual spoken words that should trigger the events. A scratch read you can cut in an editor is enough to start. The supplied exercise is silent so you can practice judging the visuals on their own, then add your own read as the next drill.

### 2. Design two stills

Make a *style frame*, a still that looks like a finished moment from the video. Design the first settled miss frame and the final hit frame. Use the same stage for both. The three nodes stay anchored at the same positions, so the viewer can focus on the route that changes.

The lab uses a warm paper background, dark type, and one blue accent for the request path and active cache. That is a chosen style for this exercise. For the channel direction you liked in Arjay’s diagrams, try warmer low-saturation surfaces and one clear accent. For the darker Amigoscode direction, try a dark ground with high-contrast labels and a restrained accent. Judge both at phone width. Pick the version where you can name the three nodes and describe the difference after a glance.

Keep the main point readable at roughly one-third size. Keep directional movement tied to the actual mechanism. Use original artwork or outputs from your own demo. If a visual reference has a distinctive composition, write down the transferable idea, such as a moving dot that indicates which service handles a request.

### 3. Make an animatic

An *animatic* is the rough edit made from timed stills or shapes. In DaVinci Resolve or HyperFrames, block in the three beats below before polishing the motion. Play it at normal speed. If the listener hears the result before they know what they are looking at, move the setup earlier or give it more time.

| Time | Viewer’s task | What changes in the example |
| --- | --- | --- |
| 0.00–1.80 s | Find the three nodes and identify the initial state | The title and labels hold. The first request leaves the client at 1.00 s. |
| 1.80–6.80 s | Follow the miss and see where the copy comes from | The token visits the database, pauses for the lookup, and returns. The cache switches to “Copy stored” at 4.50 s and the response goes back to the client. |
| 6.80–9.70 s | Follow the second request | The database route visually recedes. The token goes to the cache and back to the client. |
| 9.70–14.00 s | State the result in your own words | The takeaway holds on the same diagram, with the database explicitly idle. |

### 4. Translate the storyboard into HyperFrames

HyperFrames seeks the composition to a time and renders what the browser sees there. HTML defines editable objects, CSS defines their settled appearance, and a paused GSAP timeline defines how their properties change. A timed clip’s `data-start` and `data-duration` set its lifetime. Tween a child of the clip for internal actions. Register the timeline under the same ID as the composition. Times are seconds, including positions passed to GSAP. [Composition and GSAP guide](https://hyperframes.heygen.com/guides/gsap-animation)

Open `compositions/diagram.html` and find `seconds(234)`. At 30 fps this is 7.8 seconds. It starts the second request. The tween takes 21 frames, or 0.7 seconds, with a linear ease to show transit. The 15-frame wait before the return separates arrival from the response. The CSS fixes the node positions and the timeline updates the token. That division is what lets you retime the shot without redesigning the layout.

Use small, measurable changes. For a clean emphasis, start with a 6–10 frame change in opacity or colour. A small object that comes to rest can ease out over 8–14 frames. A packet on a rail can move linearly. Hold the payoff as long as a fresh viewer needs to read it. Give one visual action priority at a time. Avoid using random numbers or wall-clock time for visible state. For multiple scenes, give each distinct setup its own composition and spot-check its first and last frames.

### 5. Run the review loop

From the project directory, in an ordinary terminal with HyperFrames installed:

```sh
hyperframes doctor --json
hyperframes check --json
hyperframes snapshot --at 0,2.35,4.50,6.77,6.80,8.10,10.00,13.97
hyperframes preview
```

To start a separate blank project, run `hyperframes init my-shot --skip-skills` from its parent directory. For this exercise, the two composition files and local GSAP asset are already in place.

Use `npx hyperframes@0.10.38` in place of `hyperframes` if you want the lab’s CLI version and have no global install. For an agent using the installed HyperFrames skill, let it choose the corresponding launcher. If a different version reports an unknown flag, check `hyperframes <command> --help`. [Official CLI reference](https://hyperframes.heygen.com/packages/cli)

Review in this order:

1. **Accuracy.** Watch muted and narrate the mechanism yourself. Do the objects, directions and text tell the same story? In this clip the database rail stays idle during the hit.
2. **Still frames.** At phone size, pause on each settled frame. Look for one clear focal point, readable labels, consistent alignment, and enough time to read the result.
3. **Motion.** Watch twice at normal speed and step around state changes. At 30 fps, review the frames immediately before, at and after a boundary. Check arrival and departure positions, stray pixels, accidental flashes and jumps. Look at the first and last decoded frames.
4. **Sound and context.** For the voiced version, judge the cut in DaVinci Resolve with the previous and next shots. The visual cue should line up with the word that gives it meaning. Add a subtle cue at the cache store or payoff only if it helps the beat. Check that speech stays easy to hear.
5. **Viewer check.** Show it once to someone who knows basic programming. Ask “Why was the second request faster?” and “Where did your eye go first?” Fix the biggest issue their answers reveal before adding polish.

A precise note is actionable: “At 6.80 s the old copy is gone, but the eye is still on the right. Recede the database rail by 7.13 s, keep the three boxes anchored, and compare frames 203, 204 and 214.” Keep notes this specific when you point at something in the desktop editor.

When you have reviewed the preview, render and verify:

```sh
hyperframes render --fps 30 --quality delivery -o cache-hit.mp4
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,avg_frame_rate,duration,nb_frames \
  -of default=noprint_wrappers=1 cache-hit.mp4
```

Bring the MP4 into DaVinci Resolve for the long-form cut. Keep the project source and pinned dependencies alongside the video so you can change the scene after the edit. This exercise uses system fonts, which can vary by machine. Bundle your chosen fonts before setting up reproducible renders for a channel.

### 6. Turn reviews into reusable direction

Keep a short Markdown file for each kind of decision:

| File | What goes in it | Example |
| --- | --- | --- |
| `REFERENCES.md` | Link, timestamp, observed technique, why it works | “The moving request dot makes an invisible network call visible. Use a fixed camera while it travels.” |
| `FRAME.md` | Palette, font files, sizes, margins, motion rules | “The accent marks the active path. Idle services stay legible. A revealing title holds still once it lands.” |
| `REVIEW.md` | Time, defect, suggested change, evidence after revision | “6.80 s — confirm the database is idle after the state change. Check the preceding frame and 8.10 s.” |

Turn repeated fixes into rules when you can explain why they worked. Keep episode-specific details in that episode’s notes.

## Prompts you can use in Codex or Cursor

**Direct a static pass**

> Use the HyperFrames skill. Explain [technical claim] to [audience]. Propose three genuinely different ways to show the mechanism. For each, tell me what the viewer should understand without narration, which real assets or data are needed, and what a single settled frame would look like. For the chosen idea, build only the setup and payoff stills using FRAME.md.

**Build a timed shot**

> Use the approved style frames and this beat sheet. Implement one editable HyperFrames composition. Each motion should either show the mechanism, direct attention, or connect two states. Keep fixed geometry fixed and write down what each timed event means. Run the checks, capture the key moments and give me the preview.

**Request a revision**

> At [timestamp], [observable defect]. Change [element or property] to achieve [visible result]. Compare the same three frames before and after. Keep [approved visual facts that constrain the change] as part of the brief. Point me to the exact snapshots and explain any remaining issue.

## Three drills to make the workflow stick

1. **Timing.** Try starting the second request two beats earlier in your scratch read. If that steals time from the miss, move the hit cue later or tighten the miss explanation. Judge both exports at normal speed.
2. **Design.** Make a dark and a light style frame while preserving the same hierarchy. Show both at phone width, ask which is quicker to read, and save the winning rules in FRAME.md.
3. **Transfer.** Explain why parallel work can shorten a request using an original timeline with measured or clearly illustrative durations. Carry over the type, spacing and motion rules. Design the diagram around parallel execution.

The sign that the workflow is working is that a viewer can explain what happened after one watch, and you can revise the shot by naming a concrete change at a specific time.
