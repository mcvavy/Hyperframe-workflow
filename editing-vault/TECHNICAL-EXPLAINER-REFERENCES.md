# Technical explainer reference study

These observations come from sampled playback frames in Arjay McCandless’s two videos. Timecodes are approximate. The notes describe visible choices and how to transfer them. They do not specify his source assets, animation curves, or exact fonts.

| Reference | What is visible | How to apply it to our work |
| --- | --- | --- |
| MMO server, 05:56 | Server and player sit on opposite sides of a diagram. Small, labelled packet blocks occupy the active lane. A short code excerpt below highlights the line that classifies the messages. | Keep the actors stable, then use the path, packet label and one source line to tell the same story. [Watch the protocol example](https://www.youtube.com/watch?v=fJ2BGg7jXZ0&t=356s) |
| MMO server, 06:35 and 06:56 | The same heading and step strip anchor the sequence. The content progresses from flat arrays to a highlighted grid, and a small code crop supports each active step. The presenter keeps a consistent corner. | Give a technical walkthrough a stable orientation. Change the explanatory diagram when the subject changes. Reserve the actual presenter box before composing the evidence. [Array step](https://www.youtube.com/watch?v=fJ2BGg7jXZ0&t=395s) · [Grid step](https://www.youtube.com/watch?v=fJ2BGg7jXZ0&t=416s) |
| MMO server, 09:59 | The chart includes millisecond and player-count axes, distinct p95 and p99 treatments, and labelled threshold lines. | Make the baseline or decision threshold legible before adding a reveal. Label units and series and use our own measured values. [Watch the results](https://www.youtube.com/watch?v=fJ2BGg7jXZ0&t=599s) |
| Rust rewrite, 02:00 and 05:06 | One shot places the token conversion and the first benchmark result in the same view. Later, a parser is explained with concrete input, the function, and its output arranged left to right. | Pair a result with its mechanism when both are needed. A concrete input and output can explain a transformation without a row of decorative cards. [First port](https://www.youtube.com/watch?v=yt5_sCEIpIo&t=120s) · [Parser example](https://www.youtube.com/watch?v=yt5_sCEIpIo&t=306s) |
| Rust rewrite, 09:05 and 11:14 | A two-node diagram visualizes a boundary crossing, with supporting source text and a highlighted checklist item. The final scorecard aligns both cases against the same criteria. | Highlight the exact point of friction. When comparing cases, keep the same columns, rows, units and criteria so viewers can check the conclusion themselves. [Boundary cost](https://www.youtube.com/watch?v=yt5_sCEIpIo&t=545s) · [Scorecard](https://www.youtube.com/watch?v=yt5_sCEIpIo&t=674s) |

## Direction for our own diagrams

Use expressive headings when they suit the episode and keep supporting labels and code easy to read. Assign colour by role. Give the active event more contrast than surrounding context, and reserve enough space for the operation and the presenter to read together. Decide on the project's palette and type after seeing the user's footage and assets.

Consider a short scene before inventing a whole visual system. For the cache demo, compare the two request paths with the same actors anchored throughout. During the miss, show the database round trip and then the new cached state. During the hit, have the request stop at the cache and hold the resulting route. A real latency claim would need a measured result and its conditions. [Worked cache shot](../CACHE-SHOT.md)

## Borrowing the production sequence

McCandless describes recording and trimming his footage first. He has Claude Code transcribe it with Whisper and research the topic, then uses a custom Remotion skill to build three graphical treatments. He reviews the versions himself and sometimes combines ideas. In HyperFrames, we can make the selection while the alternatives are still rough frames or animatics. Use the edited narration and the same evidence in every comparison, then animate the selected idea. [McCandless on his production process](https://www.linkedin.com/posts/arjay-mccandless-9178b4198_people-literally-screen-record-the-graphics-activity-7444388386213175297-nZEZ)

For the cache shot, each of these concepts addresses the same claim at a different level.

| Approach | What the viewer sees | What it needs |
| --- | --- | --- |
| Request simulation | A miss goes to the database. A hit uses the path between the client and cache. | The verified request flow and an original diagram. |
| Annotated trace | Two real requests with the cache result and database call identified on the trace. | A trace from our demo that actually shows both outcomes. |
| Timing comparison | Two runs on the same time axis, with the avoided round trip visible in context. | Measured durations and test conditions for a performance claim, or clearly marked illustrative timing for a teaching model. |

The existing cache exercise uses the request simulation because the verified teaching point is the route change. A trace could add corroboration in a filmed demo with actual trace data.
