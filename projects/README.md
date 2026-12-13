# Production projects

Create one folder here for a standalone graphic or a group of graphics for one episode. Use one HyperFrames composition per shot. Shots that share the same episode, style and assets can share a project. Give an insert its own project when it needs to be handed off or reused independently. Open the lab as the Codex workspace and point the agent at the active project so it has access to the shared skills and editing vault.

## Folder layout

```text
hyperframes-motion-lab/
  .agents/skills/                  Shared Codex production skills
  editing-vault/                   Shared visual rules and reference notes
  projects/
    cache-latency-explainer/       One episode or standalone graphic
      BRIEF.md                     Resolve cues, shot list, sources and direction
      index.html                   HyperFrames root composition
      compositions/                Individual shot or scene compositions
      assets/                      Fonts, images, data and media the render uses
      review/                      Stills, cue checks and timestamped revisions
      renders/                     Versioned exports to bring into Resolve
```

Start with the brief and add the other files as the work needs them. Copy the [worked shot brief's template](../CACHE-SHOT.md#copy-into-the-next-shot) for a single shot. For several inserts, use an ID for each shot and record its Resolve timeline in/out, frame rate, spoken cue and export name.

A self-contained HyperFrames project has the files needed to rerender the graphic. Copy the approved assets that the composition reads into its own `assets/` and use relative paths. If it uses a reusable component or a particular font, include the version it uses. Keep original camera footage and the main Resolve project with the episode's media. Bring a short reference export or representative frame into the HyperFrames project when timing or layout needs it. A URL and timestamp are sufficient for an external style reference when it is only being studied.

Production folders here are local by default. The parent GitHub repository is public, so this directory ignores new project folders and their media. The guide, skills, shared notes and current cache example are tracked in the parent repository. If a production needs its own version history, use its own Git repository with the intended visibility.

## Run one shot through the workflow

1. **Script, record and mark the cue in Resolve.** Use the script to flag phrases that need a visual. Cut the spoken take, then mark the actual cue by ear or use a timecoded transcript to find it. Note episode in/out, delivery size and frame rate, and whether the shot fills the frame or goes over footage.
2. **Write the brief.** Give the agent the one claim the viewer should understand, the source evidence, the assets already available, and the reference clip and timestamp if useful. For an undecided treatment, use `$hyperframes-shot-direction` to compare rough concepts before selecting one.
3. **Build the shot.** Review its setup and payoff, then implement it in HyperFrames. The shot starts at its own time zero. Keep the Resolve placement time in the brief and match the shot duration to its slot. Give versions consistent names such as `cache-route-v01.mp4`.
4. **Review and place it.** Use `$hyperframes-shot-review` on the preview or export. Bring the reviewed version into Resolve and check it with the actual narration, neighbouring shots and captions. When an overlay needs transparency, verify that the rendered file preserves it in the target edit.
5. **Save what transfers.** Keep shot-specific feedback and the accepted render with the project. Put an approved reusable technique and its evidence in the shared [editing vault](../editing-vault/README.md).

See the [production playbook](../WORKFLOW.md) for the full process.
