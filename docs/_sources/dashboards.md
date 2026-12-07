# Dashboards

{func}`~elise_prompt.dashboard.take_dashboard` writes one HTML page per take (`take.dashboard(path)` or
`elise-prompt dashboard`). It opens in any browser, without a server; the Plotly library is loaded from its CDN, or
embedded with `offline=True` (4 MB more). All the charts are interactive: hover for values, zoom, toggle the avatars in
the legends.

| section | content |
|---|---|
| tiles | duration, number of avatars, frame rate, number of gestures, mean quantity of motion |
| Students | descriptors per avatar ({func}`~elise_prompt.features.summary`): quantity of motion, time moving, hand speeds, laterality, hand heights, tempo, gestures per minute, interface |
| Data quality | {func}`~elise_prompt.clean.quality_report` |
| Quantity of motion | mass-weighted mean speed of the bones over time, one line per student |
| Floor map | top view of the trajectory of the hips |
| Gesture timeline | one row per student and effector, gestures colored by action type, hover for shape, function and peak speed |
| Gestures by action type / candidate function | counts per student |
| Gesture categories | {func}`~elise_prompt.gestures.catalog` by family, action and shape |
| Synchrony | maximum lagged correlation (±1 s, windows of 4 s) of the quantity of motion between each pair of students, and the mean over the group along the take |
| Skeletons (3-D) | animated stick figures at 4 frames per second (`animation=False` to remove it: it makes most of the file size) |

{func}`~elise_prompt.dashboard.catalog_dashboard` compares several takes (`elise-prompt catalog`): gestures by take, by
group and by interface, the full catalog, the clusters with their frequency (recurring, occasional, rare) and the list of
the original gestures with their time in the take, to be looked at in the videos.

The colors of the students follow their order in the take and stay the same in all the charts of a page; the tables
repeat them as swatches.

```{note}
The synchrony of the quantity of motion is biased upward: with the best lag taken within ±1 s on 4-s windows,
independent signals already reach r ≈ 0.4 (tested on smoothed random noise). Compare the values between pairs and
along the take rather than to zero; a surrogate baseline (shuffled windows) is on the roadmap.
```

## Website

{func}`~elise_prompt.site.build_site` (`elise-prompt site`) gathers the dashboards of all the takes, the gesture
catalog and this documentation into a static website, with a landing page listing the sessions. The students are
replaced by codes that are stable across the takes (`P01`, `P02`...); the correspondence table is written next to the
site folder, never inside it. The site is published with GitHub Pages from a separate public repository that holds the
built pages only.
