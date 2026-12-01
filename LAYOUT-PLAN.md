# Plastic Food-Container Plant — Layout Plan

29 November 2026

## Basis of design

This plan puts a 10-press plant making about 35 million tub-and-lid sets a year into one 126 × 72 m single-storey building (9,072 m²). Material moves in a U from the goods-in docks to the dispatch docks. The figures below are planning assumptions to adjust once the real product range and site are known.

| Item | Assumption |
| --- | --- |
| Product | Round and rectangular food tubs, 0.3–3 L, with snap-on lids; sealed sizes have a TPE seal moulded onto the lid (two-shot), and bases carry an in-mould label |
| Materials | Food-grade PP for bases, PP or LDPE for lids, TPE for the two-shot seals, food-contact-grade PP film for in-mould labels, colour masterbatch at 1–3 % |
| Presses | 10 hybrid or all-electric presses: 6 for bases at 250–450 t (4-cavity, about 15 s cycle) and 4 two-shot lid presses at 200–300 t (4-cavity, about 10 s cycle; confirm both cycles in trials). Hot-runner moulds; in-mould labelling robots on the base presses, take-out robots on the lid presses |
| Output | About 5,760 sets/h at full rate. 7,500 h/yr scheduled at 80 % OEE gives about 35 M sets/yr. The improvement plan targets about 90 % press OEE, roughly 39–40 M sets/yr |
| Resin use | About 85 g per set, so roughly 2,900 t/yr, or about 490 kg/h |
| Shifts | 3 × 8 h, 5–6 days a week; about 45 people per shift, about 140 staff in total; each shift has 2 maintenance technicians and 1 mould setter, who works with the crane |
| Food-contact basis | GMP to EU 2023/2006 and plastics to EU 10/2011 (or FDA 21 CFR 177), certified to a packaging hygiene scheme such as BRCGS Packaging or ISO 22000 |
| Building | Steel portal frame; 9–10 m clear height in the moulding hall and warehouse, 6 m elsewhere; floor slab rated for 450 t presses and 5-level racking |

## Block layout

![Block layout: material moves in a U, goods in west, moulding north, dispatch east](docs/block-layout.png)

Read it clockwise from the south-west docks. The numbered arrows are the six flow steps. The green dashed line marks the hygiene zone, which you enter only through the changing rooms. Forklifts stay in the shaded storage zones.

An interactive [3D model of this layout](https://haziq-y.github.io/food-container-plant-twin/) shows every press, assembly station, rack, utility unit and vehicle in place. It also runs production, AGVs, forklifts, workers and the shared maintenance and setting crews live, reports OEE by press and shift, and has an AI CEO walk-through, a planner area check that find improvements you can test and apply, and an AI COO that runs day-to-day operations.

## Why this arrangement

A U-flow was chosen over a straight line so both truck docks share one yard, one gate and one security point, while the support core sits in the middle of the U, close to every step.

- **U-flow.** Goods come in on the south-west, go north to drying, east through moulding, then south through assembly, release and the warehouse to the south-east docks. Material never doubles back, and every process step has a short wall shared with the next.
- **Moulding along the north wall.** The chillers, cooling towers, compressors and substation sit in an outside yard right behind it. Chilled-water and air pipe runs stay short, and plant noise and heat stay away from the offices.
- **Lid presses at the east end of the hall.** They sit next to assembly, so lids reach it by an enclosed conveyor through the wall. Bases travel by AGV in lidded totes.
- **One hygiene zone.** Moulding, assembly and the QC lab form one continuous controlled area. The only way in is through the changing and hygiene entry (handwash, hairnets, clean workwear, no jewellery, glass and brittle-plastics control).
- **Dirty work kept outside the hygiene walls.** The mould shop, regrind room, spares store and warehouse are outside it. The mould shop opens into the mould store, not into the hall, so swarf, oil and grinding dust stay out.
- **Forklifts kept apart from pedestrians.** Forklifts work only in the storage zones and the yard (incoming store, release hold, warehouse). They hand over at fixed points: the octabin tipping station at drying and the pallet pick-up at the end of each packing line. Inside the process zones only AGVs, hand pallet trucks and people move.
- **People arrive without crossing the truck yard.** The staff car park is fenced and has its own gate. Staff walk straight into the offices, then along a marked spine to the changing rooms.
- **Room to grow.** A 464 m² bay next to the moulding hall takes two more presses, and the warehouse can extend east.

## Main flow areas

The six process and storage areas on the U cover 6,312 m². Step numbers match the arrows on the layout.

| Step | Area | Purpose | Main equipment | Size (m²) | Link to next step |
| --- | --- | --- | --- | --- | --- |
| 1 | Incoming store (goods-in) | Receive, check and store resin, colour and packaging. Incoming material is held until its supplier certificate and food-contact declaration are checked | 2 dock levellers; floor and racked octabin storage (about 2 weeks of resin); locked masterbatch cage; racking for cartons, film and pallets; a clean, climate-controlled store for in-mould labels; goods-in inspection bench | 1,440 | Forklift takes octabins to the tipping station at the drying room wall. Bulk resin arrives by tanker into 4 × 60 m³ outside silos |
| 2 | Resin drying and blending | Dry, blend with masterbatch and regrind, and feed each press | Silo and octabin vacuum conveying; no dryer for PP or LDPE; one small central desiccant dryer for the TPE seal material; a gravimetric blender at each press (resin, masterbatch, regrind); central vacuum loading with a separate line to each press | 288 | Closed vacuum lines to the hopper on each press, so resin is never open to the hall |
| 3 | Injection moulding hall | Mould bases with in-mould labels, and lids with two-shot seals | 6 base presses (250–450 t) with in-mould labelling robots and label magazines, and 4 two-shot lid presses (200–300 t) that mould the TPE seal; all with take-out robots, guarding and outfeed conveyors; mould temperature controllers; 10 t bridge crane over the central aisle; chilled water from the utilities yard. Moulds kept in the next-door mould store | 1,560 | Lids go by enclosed conveyor through the east wall to assembly. Bases go by AGV in lidded totes. Runners and rejects go to the regrind room |
| 4 | Assembly and packing | Fit lids and pack | 4 assembly lines: lid-pressing stations, vision check of label and seal, stacking, cartoning, case sealing, automatic palletiser and stretch wrapper | 690 | Wrapped pallets wait at a pick-up point at the warehouse wall |
| 5 | QC lab and release hold | Check samples and hold pallets until they are released | Lab: CMM or vision gauge, callipers, go/no-go fixtures, leak and seal tester (pressure decay or water immersion), lid pull-off and drop rig, label adhesion and seal bond tests, weighing scales, migration-test sample store (tests by an outside lab). Hold: caged pallet area with status labels | 144 lab + 192 hold | Samples come from each line every hour. Pallets go to the hold under a hold label and move into the warehouse once QC releases the batch |
| 6 | Finished goods warehouse and dispatch | Store and ship released pallets | About 1,500 pallet places in 5-level selective racking; reach trucks; staging lanes; 4 dock levellers with dock shelters | 1,998 (gains the 150 m² freed from assembly) | Load trucks at the south-east docks by order and route |

## Support areas

The support core inside the building takes 2,760 m², including the expansion bay. Utilities, silos and waste sit outside, against the wall they serve.

| Area | Purpose | Main equipment | Size (m²) | Link to the flow |
| --- | --- | --- | --- | --- |
| Regrind room | Grind clean, single-colour rejects and runners for reuse; hot runners keep the volume low | 2 low-speed granulators with sound enclosures, metal separator, labelled regrind bins by material and colour | 196 | Rejects come in through a hatch in the moulding hall's south wall. Granules go back to the blenders at no more than about 10 %; mixed or dirty scrap, including two-shot lids (PP with TPE), goes to an outside recycler |
| Mould store | Keep moulds clean, dry and ready for changeover | Racking for moulds, mould carts, change-over trolley | 196 | Opens onto the moulding hall under the crane, and through a separate door into the mould shop |
| Mould maintenance shop | Clean, polish and repair moulds and change parts | Bench grinder, milling machine, polishing benches, ultrasonic or dry-ice cleaner, test water circuit | 252 | Moulds go through the mould store, never straight into the hall |
| Engineering spares | Spare parts and consumables for presses and lines | Shelving, a lockable cage for food-grade lubricants | 168 | Off the pedestrian spine, across from the mould shop |
| Utilities yard (outside, north wall) | Cooling, compressed air and power | 2 + 1 standby process chillers and cooling towers or dry coolers, with water treatment (360 m²); 2 VSD oil-free screw compressors with dryer, filters and receiver (192 m²); transformer and LV switchroom (168 m²) | 720 | Pipe and cable runs go straight through the north wall into the hall. Oil-free air is used because it can touch food-contact parts |
| Resin silos (outside, west wall) | Bulk storage of the main PP grade | 4 × 60 m³ silos with a tanker fill point | about 200 | Vacuum conveying into the drying room |
| Waste compound (outside, south-west) | Separate and remove waste | Baler for film and cardboard, skips for mixed plastic, general waste and metal, a bunded store for oil | 140 | Next to goods-in, so waste trucks use the same yard and never reach the dispatch side |
| Changing and hygiene entry | The only way into the hygiene zone | Lockers, clean workwear issue, handwash and sanitiser station, boot wash or shoe change, hairnet dispenser | 196 | Opens into the moulding hall; assembly and QC are reached inside the zone |
| Canteen | Breaks and meals | Seating for about 45 (one shift), servery, vending | 208 | Off the pedestrian spine, outside the hygiene zone, so food is never eaten on the floor |
| Toilets and first aid | Welfare | Toilets, showers, first-aid room | 182 | Off the spine, outside the hygiene zone |
| Offices (2 floors) | Management, QA, planning, HR, training and meetings | Offices, meeting rooms, a training room with a view of the floor | 480 footprint | Main staff entrance from the car park; the spine runs from here to the changing rooms |
| Forklift and AGV charging | Charge and park trucks and AGVs | Charging bays with an extraction fan and eyewash | 238 | Opens onto the incoming store, so forklifts never cross the process zones |
| Pedestrian spine | Main people route | Railed 3 m walkway | 180 | Offices to changing rooms, canteen and toilets |
| Expansion bay | Space for growth | Empty, with utility tie-ins capped off | 464 | Next to the moulding hall, for 2 more presses |

## Traffic routes

Each kind of traffic has its own route, and the few places where they meet are controlled.

| Route | Users | Width | Rules |
| --- | --- | --- | --- |
| Truck road and yard | Resin tankers, delivery and dispatch trucks, waste trucks | 7 m road, 35 m apron in front of the docks | One-way loop from a gatehouse. Drivers stay in a drivers' room at the dock office. Dock traffic lights and wheel chocks are interlocked with the levellers |
| Forklift aisles | Reach trucks and counterbalance trucks in the incoming store, release hold and warehouse | 3.0 m for reach trucks, 4.0 m for counterbalance trucks | Forklifts stay in the storage zones. They hand loads over at the drying-room tipping station and at the packing-line pick-up points, and do not enter the process zones |
| AGV lane | AGVs carrying bases in lidded totes from the moulding hall to assembly | One-way loop of two 2 m lanes beside the base press tote stations | 1 m/s maximum, laser scanners, at least 2.6 m between AGVs, a stop mark at each tote station. People cross only at the two zebra crossings, where they have priority |
| Lid conveyor | Lids from the lid presses | Overhead or wall-mounted belt | Enclosed so lids stay covered on the way to assembly |
| Mould change | Moulds between the mould store and presses | Central hall aisle, 4 m | 10 t bridge crane plus a mould cart; the area is barriered off during a change |
| Pedestrian routes | All staff and visitors | 3 m spine, 1.2 m walkways elsewhere | Railed walkway from the offices to the changing rooms, canteen and toilets. Where people must cross a forklift aisle (incoming store and warehouse man-doors), there is a gated, marked crossing with a mirror or light. Visitors see the floor from a viewing window in the training room |
| Emergency exits | Everyone | 1.2 m doors, outward opening | Exits on every outside wall; travel distance to an exit as the local fire code requires (often 45 m or less) |

## Maintenance and setting crews

Two maintenance technicians and one mould setter on each shift are enough. In the digital twin, presses wait about 8 press-minutes a shift for a technician, which costs about 0.1 OEE points. The setter works with the one crane, so colour and mould changes happen one at a time.

| Crew on each shift | Press OEE | Sets a shift | Breakdowns that wait for a technician | Press-minutes waiting a shift |
| --- | --- | --- | --- | --- |
| 1 technician | 78.1 % | about 35,900 | 100 of 200 a week | 211 |
| **2 technicians (plan)** | **81.7 %** | **about 37,600** | **15 of 211 a week** | **8** |
| 3 technicians | 81.8 % | about 37,700 | none | 0 |

One technician would cost about 3.7 OEE points and 1,700 sets a shift, while a third adds only 0.1 points. Two technicians are busy about 30 % of the time, or 16 % once the ten improvements cut breakdowns.

The setter is busy 42 % of the time, and about a third of colour changes start late. A press due a change keeps running its current job for up to an hour while the setter is busy, so presses lose only about 0.3 press-minutes a shift waiting. Figures come from one-week runs with the same breakdowns. In the 3D model, waiting presses flash their lamp, and a scenario slider sets one to three technicians.

## Improvement plan from the digital twin

Ten changes from two reviews of the 3D digital twin raise press OEE from 81.7 % to 90.4 % and add about 4,000 sets a shift. In that simulation, every area of the plant scores 80 or more. The AI CEO walk-through found six of them; the planner's area check confirmed those six and added four more.

| Result per shift (one-week simulation) | Current | AI CEO's six changes | All ten (planner's set) |
| --- | --- | --- | --- |
| Press OEE | 81.7 % | 89.6 % | 90.4 % |
| Sets packed | about 37,600 | about 41,300 (+3,700) | about 41,600 (+4,000) |
| Press minutes lost to breakdowns | 292 | 158 | 157 |
| … of which waiting for a technician | 8 | 3 | 2 |
| Press minutes lost to changeovers | 204 | 118 | fewer: changes every 24 h instead of 16 h |
| Pallets waiting on release hold | about 20 | about 5 | about 5 |

Both runs simulate 21 shifts from the same starting state with the same breakdowns, so the difference comes only from the changes.

| Improvement | Found by | Change in the simulation | Effect | What changes in the layout and equipment |
| --- | --- | --- | --- | --- |
| Tune robot and labelling timing | AI CEO, planner | Cycle speed 93 → 96 % of ideal | Press OEE 81.7 → 84.3 % alone | No new space. Timing study on the take-out and labelling robots, and refill alarms on the label magazines |
| Preventive maintenance on the presses | AI CEO, planner | Time between breakdowns 8 → 12 h; repairs 30 → 25 min | Press OEE 81.7 → 84.4 % alone; presses wait for a technician 8 → 1 min a shift | Spare-part kits (heater bands, thermocouples, robot grippers) kept at each press. Maintenance planning board in the mould shop, and condition monitoring on hydraulics and screws |
| Quick mould change (SMED) | AI CEO, planner | Changeovers 45 → 25 min | Press OEE 81.7 → 83.2 % alone | Mould pre-heating and staging stands beside the presses on the central aisle, quick-clamp plates and quick couplings. The next mould waits on its cart from the mould store before the change starts |
| SPC on cavity weights and labels | AI CEO, planner | Rejects 2 → 1 % | Press OEE 81.7 → 82.5 % alone | A check scale and camera at each base press outfeed, and an SPC screen at each press |
| Colour-wheel scheduling | Planner | Colour or mould changes every 16 → 24 h | Mould shop score 67 → 94 with SMED | No new space. Colours run light to dark in a fixed weekly order, so purges are shorter and changes rarer |
| Positive release after 1 hour | AI CEO, planner | Release hold 4 → 1 h | No OEE effect; pallets on hold drop from about 20 to 5 | QC releases batches on in-line vision and SPC data. The 192 m² release hold could shrink to about 100 m², giving the rest to dispatch staging |
| Line 4 as a flex line | Planner | Line 4 starts only when the base and lid buffers each hold 4,000 parts | No OEE effect; line 4 stands by about 90 % of the time | No new space. Three lines keep up with the presses; the line 4 crew covers material supply, cleaning and relief while it stands by |
| Third AGV on the loop | Planner | AGVs in service 2 → 3 | No OEE effect; AGVs about 81 % → 76 % busy, with spare capacity if one breaks down | One more AGV on charge in the charging bay, where spare AGVs are already parked |
| Dispatch truck every 3 hours | Planner | Trucks every 4 → 3 h | No OEE effect; truck capacity 132 → 176 pallets a day | No new space. Book 8 trucks a day instead of 6, alternating docks 1 and 3, so dispatch keeps up with the higher output |
| One forklift for goods-in | AI CEO, planner | Goods-in forklifts 2 → 1 | No OEE effect; one truck freed | Forklift 1 does both goods-in jobs and is busy about 5 % of the time. Forklift 2 moves to dispatch support |

The planner's area scores (0–100, against each area's target) show where the changes act:

| Area | Before | After all ten changes |
| --- | --- | --- |
| Release hold | 64 | 100 |
| Mould shop and changeovers | 67 | 94 |
| Assembly lines | 69 | 100 |
| Incoming store | 70 | 90 |
| QC lab | 74 | 91 |
| Moulding hall | 79 | 100 |
| AGV loop | 80 | 85 |
| Dispatch | 89 | 100 |
| Conveying and blending | 88 | 88 |
| Warehouse | 92 | 92 |
| **Plant average** | **78** | **94** |

The "after" scores cover one simulated day after the changes were applied. All effects rest on the plan's own assumptions, so check them against real press data before committing money. The changes can be tested, applied and undone in the [3D model](https://haziq-y.github.io/food-container-plant-twin/), from the planner area check or under Apply the improvements.

## Value stream map

A set spends about 17 seconds being worked on, out of a lead time of about 21.5 days from resin to truck. Resin stock is 14 of those days and finished goods 7. The ten improvements cut lead time to about 18.7 days, mainly by releasing pallets sooner and holding less finished stock.

| Value stream | Current state | Future state, all ten improvements |
| --- | --- | --- |
| Resin stock (store design size) | 14 days | 14 days |
| Conveying and blending | closed vacuum lines, about 100 % uptime | same |
| Injection moulding | C/T 15 s base, 10 s lid (4 cavities); uptime 90 %; OEE 81.7 %; changeover 45 min every 16 h; scrap 2 % | uptime 95 %; OEE 90.4 %; changeover 25 min every 24 h; scrap 1 % |
| Moulded bases waiting for the AGV | about 900 bases, 14 min | about 2,400 bases, 1.2 h (faster presses, three lines) |
| AGV loop | 2 AGVs, loop about 2 min | 3 AGVs |
| Assembly and packing | 4 lines, 2.1 s a set per line, uptime 70 % | 3 lines + 1 flex, uptime 98 % |
| Release hold | 21 pallets, 4.2 h | 5 pallets, under 1 h |
| Finished goods | about 870 pallets, 7.3 days | 4.6 days |
| Dispatch | truck every 4 h, average wait 2 h | truck every 3 h, wait 1.5 h |
| **Lead time** | **21.5 days** | **18.7 days** |
| **Value-added time** | **17.1 s** (15 s moulding + 2.1 s assembly) | **17.1 s** |
| Average throughput, demand 4,667 sets/h (takt 0.77 s) | 4,787 sets/h | 5,196 sets/h |

Inventory waits are stock divided by throughput (Little's law), read from the simulation. The biggest remaining lever is resin stock: holding 7 days instead of 14, with silo top-ups by tanker, would cut lead time by about a third. The [3D model](https://haziq-y.github.io/food-container-plant-twin/) draws the full map, live, for both states.

## Return on investment

The ten improvements need about €395k and return about €1.05M a year net, paying back in under 5 months (3-year ROI about 700 %). Most of the return comes from five changes: tuning robot timing, preventive maintenance, quick mould change, SPC and colour-wheel scheduling.

| Improvement | Investment | Running cost a year | Extra sets a year | Net benefit a year | Payback |
| --- | --- | --- | --- | --- | --- |
| Line 4 as a flex line | €0 | €0 | about 0 | €558k (crew hours freed) | immediate |
| Tune robot and labelling timing | €15k | €0 | 1.11 M | €219k | 0.8 months |
| Preventive maintenance on the presses | €40k | €25k | 1.20 M | €214k | 2.2 months |
| Quick mould change (SMED) | €120k | €0 | 0.76 M | €150k | 9.6 months |
| Colour-wheel scheduling | €5k | €0 | 0.57 M | €113k | 0.5 months |
| SPC on cavity weights and labels | €90k | €6k | 0.34 M | €105k | 10.3 months |
| One forklift for goods-in | €0 | −€9k (lease returned) | 0 | €9k | immediate |
| Positive release after 1 hour | €60k | €3k | about 0 | −€2k | none: pays back in lead time, not cash |
| Third AGV on the loop | €65k | €4k | about 0 | −€10k | none (insurance against an AGV breakdown) |
| Dispatch truck every 3 hours | €0 | freight | 0 | −€204k on its own | none: add trucks only as output rises |
| **All ten together** | **€395k** | | **3.72 M** | **€1.05M** | **4.5 months** |

Each change is simulated alone for a week against the same baseline; "all ten together" is its own run, so it includes how the changes interact. Assumptions:

- €0.20 contribution margin on each extra set, assuming it sells.
- Resin at €1.40/kg, with 42.5 g per part saved on rejects.
- 938 shifts a year.
- Labour at €25/h, with a 3-person line crew.
- €350 per truck and €60 per m² a year of space.
- The investment figures are planning estimates.

The flex line's benefit is freed crew hours, which become cash only if they are redeployed or avoid a hire. Without it, the package still pays back in about 10 months. Positive release and the third AGV pay back in lead time and resilience rather than cash, and extra trucks only pay when the higher output needs shipping. All figures can be changed in the 3D model's ROI view, which recalculates at once.

## AI COO operations control

The improvements above change equipment and settings. The AI COO tests what better day-to-day running adds without buying anything. When operations are handed to it in the 3D model, it walks to wherever the plant has a problem and takes live decisions inside the simulation. It keeps a shift scorecard against targets and writes a handover at every shift change.

| Decision | When the COO takes it | Effect |
| --- | --- | --- |
| Send the toolmaker to a breakdown | A repair starts and the toolmaker is free (one repair at a time) | Repair is 25 % shorter with two people |
| Move the toolmaker to a waiting press | A press breaks down while both technicians are busy, and the toolmaker is only helping on another repair | The toolmaker starts the waiting repair, so no press waits for a technician |
| Choose which repair comes first | More presses wait than there are free hands | The press making the part assembly is shortest of goes first, then the quicker repair |
| Start a colour change early | The setter is free and the next two changes are due within one change length of each other | The setter is free for the second change on time |
| Pull a colour change forward | A press has been blocked for 5 min, or its part is in surplus (over 8,000 at assembly) while the other part is short, and its change is due within 4 h | Changeover happens while the press could not usefully make parts |
| Hold a colour change | The change is due but assembly has fewer than 1,500 of that part, and it is the shorter part | Change waits 30 min, at most twice |
| Expedite a full pallet | A line is blocked because its pallet has not been collected | Reach 1 takes that pallet next |
| Cover a stopped line | Line 4 runs as a flex line and a core line has stopped | Line 4 starts while both buffers have stock |
| Call a truck early | The racking is over 80 % full | The next dispatch truck is called now |

One simulated week with and without the COO, with the same breakdowns in both runs:

| One-week result | Without COO | With COO | Change |
| --- | --- | --- | --- |
| Press OEE, plant as built | 81.7 % | 82.7 % | +1.0 pt |
| Sets per shift, plant as built | 37,608 | 38,143 | +535 |
| Breakdown press-minutes per shift, plant as built | 292 | 244 | −48 |
| Press-minutes waiting for a technician per shift, plant as built | 8 | 0 | −8 |
| Press OEE, all ten improvements | 90.4 % | 91.0 % | +0.6 pt |
| Sets per shift, all ten improvements | 41,570 | 41,928 | +358 |

Most of the gain comes from the toolmaker. About 150 repairs a week get a second pair of hands, saving about 1,000 repair minutes. About 9 times a week the toolmaker starts a repair while both technicians are busy, so no press waits for one. With only one technician on shift, the same rules lift press OEE from 78.1 % to 82.4 %.

The other decisions mainly keep assembly supplied and the docks moving. The cost is toolmaker time taken from mould repair and polishing, which has to be planned with the mould shop. Shift targets on the scorecard are press OEE 80 % or more, quality 98 % or more, 37,333 sets a shift, no more than 30 pallets on the release hold and racking 20–85 % full.

## Area totals and open questions

Storage takes the largest share of the building at 42 %. Process areas take 30 %.

| Group | Areas | Size (m²) |
| --- | --- | --- |
| Storage | Incoming store, release hold, warehouse, mould store | 3,826 |
| Process | Drying, moulding hall, assembly, QC lab | 2,682 |
| Support and welfare | Regrind, mould shop, spares, changing rooms, spine, charging, canteen, toilets, offices | 2,100 |
| Expansion | Bay for 2 presses | 464 |
| **Main building** | 126 × 72 m | **9,072** |
| Outside | Utilities yard 720, silos about 200, waste 140, car park about 420 | about 1,480 |

With the truck yard, road and boundary, the site needs about 2 ha.

Decisions and open points before detailed design:

- [ ] Real product range, part weights and cycle times: set the press count and tonnage.
- [ ] In-mould labelling moves labelling into the moulding hall and shrinks assembly.
- [ ] Seal design: two-shot moulding on the lid press.
- [ ] Central drying or dryers beside each press, and how many resin grades and colours run at once. Decision for best output and quality: no drying for PP or LDPE, which barely absorb water; one small central desiccant dryer for the TPE seal material, so dew point is controlled and logged in one place; central vacuum conveying with a gravimetric blender at each press, so each press changes colour on its own with little purge scrap. Plan for up to 3 resin grades and 6 colours at once.
- [ ] Customer pallet and carton specs, and stock-holding policy: these set the warehouse size.
- [ ] Site shape, access road side and local fire and planning rules.
- [ ] Approve the ten improvements in the improvement plan, validate them against real press data, and confirm the 90 % press OEE target.
- [ ] Confirm maintenance staffing of 2 technicians and 1 mould setter per shift against real breakdown and changeover records, and agree when the toolmaker may leave mould work to help on a repair.

## Licence

Copyright © 2026 Haziq-Y. All rights reserved. This layout plan, the 3D model and simulation, and the images are the property of the copyright holder. You may view them, but you may not copy, modify, publish, distribute or sell any part of them, or use them to create derived works, without written permission, except where the law allows it. The 3D model loads three.js, which is MIT-licensed by its own authors and not covered by this notice. All figures are planning assumptions, not engineering, financial or investment advice. See [`LICENSE`](LICENSE).
