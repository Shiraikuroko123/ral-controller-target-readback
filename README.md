# RA-L 路 Controller Target Readback

This repository contains the RA-L manuscript page and source files for
**Reconstructing Cartesian Controller Targets from Replay Telemetry**.

The page and asset tree are RA-L-only. RSS has a separate repository and
separate website at
[`rss-cartesian-target-replay`](https://github.com/Shiraikuroko123/rss-cartesian-target-replay).

## December 5, 2026 author revision

[Project page](https://shiraikuroko123.github.io/ral-controller-target-readback/) · [Six-page PDF](papers/ral/ral-manuscript.pdf) · [LaTeX source](papers/ral/manuscript-source.zip)

The manuscript compares records from 25 DROID demonstrations, six runs of an instrumented Franka software filter and closed-loop Sawyer simulations. On 36 Sawyer layouts, 560 certified edits reached the receiver intact. A one-cycle execution receipt raised this count to 8,484. With receipts, both guarded and unguarded replay had a mean hand-path RMS error of 2.51 mm. On 24 additional layouts under sustained disturbance, the guard rescued one push and raised mean hand-path RMS error from 27.69 to 29.21 mm.

The Fetch footage illustrates earlier replay experiments. The two tabletop clips are exploratory extensions. The paper's closed-loop comparison uses Sawyer.

## Media

- `assets/videos/ral-fetch-pick-place-drop-event5-202611204-1080p.mp4` is the
  autoplay hero replay.
- The replay selector offers four native Fetch branches, with a distinct matching poster for each.
- `assets/videos/ral-extension-manifest.json` records the two supplementary
  tabletop clips and their source reports.
- `assets/videos/ral-media-manifest.json` records the frozen RA-L replay render
  provenance.

## Local preview

```powershell
python -m http.server 8787
```

Open `http://127.0.0.1:8787/`.

## Paper files

- [`papers/ral/ral-manuscript.pdf`](papers/ral/ral-manuscript.pdf)
- [`papers/ral/main.tex`](papers/ral/main.tex)
- [Complete LaTeX source and figures](papers/ral/manuscript-source.zip)
- [`papers/ral/figures/`](papers/ral/figures/)
