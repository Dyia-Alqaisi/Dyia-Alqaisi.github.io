# Digital-twin building posters

All six WebP files are scene-only night frames of the abstract Three.js building in `site/src/scripts/building-scene.ts`. They are illustrative architecture, not supplied client photography or telemetry. Desktop shows the tower and reflected plaza; mobile frames the sensor/controller/fixture wall. Occupancy uses deterministic point-cloud presences.

After building and serving `site/dist`, regenerate with:

```powershell
node tools/capture-round9.mjs http://127.0.0.1:4391 --posters
```

The capture uses Edge at DPR 2, 1440×900 / 390×844, fixed scene time 5 seconds and every existing scenario. It explicitly hides `.stage-caption`, `.spatial-stages`, `.scene-readouts` and `.object-callouts` before capturing canvas bounds, and resets the stage transform: element screenshots otherwise include overlapping DOM. Localization belongs exclusively to the live HTML component. Rebuild afterward to copy the six images into `dist`.

Use the command without `--posters` for seven journey positions, each mode and EN/AR inner-page openings under `output/playwright/round9/`. `check-round7-journey.mjs` supplies real-scroll evidence; `check-round7-finish.mjs` captures every static fallback mode in both languages. `check-round8.mjs` compares the Occupancy fixture off/on at an identical camera and checks deterministic pixels and continuous entry. `check-round8-content.mjs` verifies supplied-image integrity, protected content, paired UI keys, route outputs and poster hashes. `check-round9.mjs` exercises Replay and its interrupted/completed handoff with real wheel, touch and keyboard input.
