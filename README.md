# Food-container plant digital twin

A layout plan and interactive 3D digital twin of a mid-size plant making plastic food-storage containers: tubs with snap-on lids. The plant has 10 injection presses, 4 assembly and packing lines, an AGV loop, forklift logistics and a food-contact hygiene zone.

**Live 3D model:** https://haziq-y.github.io/food-container-plant-twin/

![3D model of the plant, seen from above with the planner's area heatmap](docs/3d-model-screenshot.jpg)

## What is in this repository

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The interactive 3D model and simulation. It is a single page with no build step. |
| [`LAYOUT-PLAN.md`](LAYOUT-PLAN.md) | The layout plan: basis of design, block layout, areas and sizes, traffic routes, maintenance and setting crews, the improvement plan, the value stream map, the ROI case, the AI COO results and the licence. |
| [`docs/block-layout.png`](docs/block-layout.png) | Block layout drawing of the 126 × 72 m building. |

## The plant at a glance

- **Building:** 126 × 72 m, 9,072 m², with material flowing in a U from the goods-in docks (south-west) through moulding (north) to dispatch (south-east).
- **Moulding:** 6 base presses with in-mould labelling and 4 two-shot lid presses with a moulded TPE seal, served by a 10 t bridge crane.
- **Assembly:** 4 lines with lid fitting, vision check, cartoning, palletising and stretch wrapping.
- **Logistics:** a one-way AGV loop for bases, an enclosed overhead lid conveyor, a QC release hold, a 1,500-pallet warehouse, and reach trucks and forklifts that stay in the storage zones.
- **Output:** about 35 million sets a year at 80 % OEE.

## What the 3D model does

- **To-scale 3D plant:** every press, assembly station, rack, utility unit, vehicle and person, with views, labels, flow arrows, routes, the hygiene boundary and click-for-details on any machine.
- **Works on phones:** each panel section folds away under its heading, and on narrow screens all but the first start folded. The live figures sit in one compact row over the model, and area labels start hidden.
- **Live production simulation:**
  - Presses have breakdowns, changeovers, minor stops and rejects.
  - AGVs run a one-way loop with spacing and queueing.
  - Forklifts move pallets from the lines to the release hold, the racking and the trucks, and handle goods-in deliveries.
  - 16 workers walk their routes.
  - Two maintenance technicians and one mould setter with the crane are shared between the presses. A press that breaks down while both technicians are busy waits, and a due colour change waits for the setter. Waiting presses flash their lamp, and a slider sets one to three technicians.
  - Rack and release-hold stock is live.
  - Speeds run from real time up to 20 simulated minutes per second.
- **OEE reporting:** OEE per press and for the moulding hall (availability × performance × quality), a shift OEE report, an OEE trend by shift and a downtime Pareto by loss or by press.
- **Value stream map:** drawn live from the simulation, with processes, cycle times, uptime, inventory triangles, information flow and a timeline of lead time against value-added time. It switches between the current state and a future state with all ten improvements.
- **ROI of the improvements:** each improvement is simulated for a week and priced. You get investment, extra sets, net annual benefit, payback and 3-year ROI per change and for the whole package, and every cost and margin assumption is editable.
- **AI CEO walk-through:** an avatar walks all 12 areas, reads the live data and lists findings.
- **Planner area check:** the planner scores 10 areas from 0 to 100 against targets, shows a floor heatmap and ranks the weak areas.
- **AI COO operations control:** hand the shift to an AI COO and it takes the shortest walkway route to wherever the plant has a problem, entering the hygiene zone only through the changing rooms, and takes live decisions in the simulation:
  - It decides which broken-down press is repaired first, and sends the toolmaker to help, or to start a repair when both technicians are busy.
  - It times colour changes around blocked and surplus periods, and starts one early when the setter would otherwise be double-booked.
  - It expedites full pallets, covers a stopped line with the flex line and calls trucks early.
  - It keeps a shift scorecard, logs every decision, writes a handover at each shift change and compares a week with and without it (about +1 OEE point on the plant as built).
- **Test and apply improvements:**
  - Ten improvements, such as preventive maintenance, quick mould change, SPC, positive release, a flex line, a third AGV and colour-wheel scheduling.
  - Each can be compared over a simulated week against the current plant, using the same breakdowns in both runs, then applied to the live simulation or undone.

## Run it

Open the [live model](https://haziq-y.github.io/food-container-plant-twin/), or open `index.html` in a browser. A local web server also works, for example:

```powershell
npx serve .
```

The page loads [three.js](https://threejs.org/) r128 from public CDNs, so it needs an internet connection.

The AI CEO's **Ask Claude for an improvement plan** button only appears when the page is opened inside Claude. The walk-through findings, the planner check and the improvement comparisons all work anywhere.

## Assumptions

All figures, from press tonnages and cycle times to failure rates, improvement effects, area score targets, investment costs and margins, are planning assumptions for a generic plant. They are not data from a real site or brand. Check them against real equipment and press data before using them for investment decisions.

## Licence

Copyright © 2026 Haziq-Y. All rights reserved. You may view this repository and the live site, but you may not copy, modify or redistribute the work without written permission. See [`LICENSE`](LICENSE).
