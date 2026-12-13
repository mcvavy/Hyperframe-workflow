# Worked shot brief · Why cache hits are faster

Use this with the existing [editable scene](compositions/diagram.html), [render](cache-hit.mp4), and [decoded review frames](frame-review.jpg). The [production playbook](WORKFLOW.md) explains how to repeat the process.

## Editorial intent

**Viewer:** A programmer who has heard of caching and wants to see why repeated reads can be faster.

**What they should remember:** A miss goes to the data source and fills the cache. A later hit is served from that copy.

**Format:** Original full-frame diagram. 1920 × 1080, 30 fps, 14 seconds. The practice edit is silent and uses illustrative time. When placing it in a narrated episode, set in/out from the current DaVinci Resolve cut and record scratch or final cues before retiming. Keep episode timecodes alongside the shot-relative ones below.

**Technical framing:** A simplified read-through cache. A real performance claim would need a measured workload, units and the relevant backend and cache conditions.

## Asset list and direction

| Role | Actual input | What it does |
| --- | --- | --- |
| Mechanism | [Original diagram in the scene](compositions/diagram.html), elements `client`, `cache`, `database` | Shows the three participants. A real screen capture would show symptoms, while this diagram shows the route. |
| Motion evidence | `client-token`, `origin-token`, `cache-rail` and `origin-rail` in the scene | Shows which segment handles each trip. The database-facing token remains hidden throughout the hit. |
| Style | CSS at the top of the scene | Warm paper, dark text, blue for the active comparison. The system font is a lab choice. A branded production can supply exact font files. |
| Voice and timing | Candidate scratch read below, to record if used in an episode | Allows matching each reveal to the spoken phrase before the final render. |
| Animation dependency | Local [GSAP 3.15.0](assets/gsap.min.js) | Runs the paused scene timeline. |

**Reference observation:** Maciej describes changing the first pass by attaching an image of the actual process and asking for its stages to be revealed. In this practice shot the original request path serves the same purpose. Reveal the operation one step at a time with the same actors visible. [Maciej’s process-image revision at 15:04](https://www.youtube.com/watch?v=zsRYYZ0EowE&t=904s)

**Hero frame:** The final state shows the client-to-cache path in blue and the database marked idle. That is the image the rest of the shot is designed to earn.

**Style frame pair:** In the [frame review](frame-review.jpg), compare the first tile with the last tile. The first establishes the empty state and the final tile shows the result of the cache hit. The viewer can compare the two at the same spatial scale.

## Actual cue sheet

| Shot time | Frame at 30 fps | Visual event | Possible spoken cue for a future voiced version |
| --- | ---: | --- | --- |
| 0.00 s | 0 | Establish the actors and empty cache | The cache starts empty. |
| 1.00 s | 30 | The client sends the first request | On the first request… |
| 2.00 s | 60 | The request goes from the cache to the database | …the cache has to fetch the data. |
| 4.50 s | 135 | The returning data becomes a stored copy | The cache stores a copy. |
| 6.80 s | 204 | The label changes to hit, and the database route starts receding | Then the same request comes in again. |
| 7.80 s | 234 | The client asks the cache again | This time the cache already has it. |
| 9.70 s | 291 | The response is back and the payoff appears | It can respond directly. |
| 13.97 s | 419 | Final decoded frame still shows the result | Hold for reading or cut back to the presenter. |

## Review evidence to keep

- **At 2.33 s, frame 70**, the token is on the database-facing rail. **At 8.10 s, frame 243**, the second token is on the client-to-cache rail and the database is marked idle. Compare these two frames to check the explanatory difference.
- **At 6.77 and 6.80 s, frames 203 and 204**, the miss copy gives way to the hit copy. The three boxes stay in place. This is an intentional change of state on a shared stage.
- **At 10.00 and 13.97 s, frames 300 and 419**, the shorter path has taken the accent colour and the final line remains readable. There is no need to fill this reading hold with extra movement.
- The existing exercise passed HyperFrames’ technical checks. The exported video has 420 frames. A narrated pass would need a new cue and mix review. No first-time viewer test is recorded for this exercise.

**Review skill dry run:** At 2.33 s and 8.10 s, the blue request token is small in 360 px-wide decoded frames. The position is visible, but the viewer has to pick it out against two similar rails. Try adding contrast to the rail carrying the token during travel. Compare the same frames and verify that the node labels still lead the setup. This is a proposed visual revision.

**Rule worth trying again:** When teaching a change in route or state, hold the actors’ positions across the comparison so the viewer can isolate what changed. The cache shot is the working example. Carry the technique to another scene if its visual logic fits.

## Copy into the next shot

```markdown
# [Shot name]
- Viewer and question:
- Claim and source:
- Script passage and narration source (cut version and transcript range or Resolve marker):
- Resolve timeline in/out, exact spoken cue and surrounding context:
- Format, aspect ratio and frame rate:
- Visual reference URL, time range and observed technique:
- Hero frame and what it proves:
- Setup and payoff frames:
- Representative scene to approve if this is a new multi-scene treatment:
- Protected areas for facecam, captions or UI:
- Deliverable paths:

| Visual role | Local file or planned input | Source and permitted use | Crop or range | Status |
| --- | --- | --- | --- | --- |

| Shot time or frame | Spoken anchor | What's visible | Why it moves |
| --- | --- | --- | --- |

| Render version and time | Evidence | Effect on the viewer | Targeted fix | Outcome |
| --- | --- | --- | --- | --- |

- Rule candidate, scope and evidence:
```
