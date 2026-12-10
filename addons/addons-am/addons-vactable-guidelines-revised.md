---
title: Vacuum Table Guidelines
menu_order: 4
post_status: draft
post_excerpt: Guidelines for using vacuum workholding on the AltMill 4×8.
taxonomy:
    knowledgebase_cat: addons-am
    knowledgebase_tag:
        - addons
custom_fields:
    KBName: Add-ons
    basepress_post_icon: bp-caret-right
skip_file: no
featured_image:
---

# Using the AltMill 4×8 vacuum table

A vacuum table works well for jobs like cutting cabinet doors from a full sheet of plywood. The pump draws air through the MDF wasteboard beneath your material. A large, flat sheet covers plenty of the table and gives the vacuum a broad surface to hold. As you cut pieces free, each piece has less surface area holding it down.

![AltMill 4×8 with the grooved grid board on the table and the vacuum pump underneath](/_images/_addons/addons_am/vactable/addons_vactable-complete-table-overview.jpg){.aligncenter .size-medium}

> **PHOTO PLACEHOLDER 1 — Jay running a full-sheet job**
> Shoot a wide landscape frame from the front corner on the pump side during a real cut. Include Jay at the controls, the plywood lying flat, the dust shoe over the cut and the pump below. Use this photo in place of the overview render above.

<!-- ![Jay at the AltMill controls while the machine cuts a plywood sheet on the vacuum table.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-full-sheet-cut.jpg){.aligncenter .size-wide} -->

<!-- Marketing shoot order: Photograph the layers (8) before covering the grid. Stage the flatness and size comparisons (2–3) and the two onion-skin samples (4) on the bench or idle table. Capture the gate valve and pump controls (5–6), Jay checking the hold (7), then the wide shot during the cut (1). Keep the product details legible in landscape framing. When the photos are ready, remove the shot notes and uncomment their image lines. -->

## Which materials hold well?

Flat sheets of plywood with smooth faces (grades A or B), MDF, high-density fibreboard (HDF), particleboard and plastic are good candidates. The underside needs to sit flat against the wasteboard.

Look along the edges before cutting. A warped corner, a raised knot or a chip trapped underneath can leave a gap. Waxed stock can slide even when it lies flat, and very porous stock lets air leak through. For a small cutting board, a rough slab or a narrow guitar part that shifts under vacuum, use clamps or another workholding method suited to the piece.

> **PHOTO PLACEHOLDER 2 — Does the corner sit flat?**
> With the machine idle and the vacuum off, set a flat plywood offcut beside a bowed one. Shoot at wasteboard height with light coming from behind the pieces. The flat edge should touch the board and daylight should show under the bowed corner.

<!-- ![A flat plywood edge resting on the wasteboard beside a bowed offcut with a visible gap.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-sheet-edge-gap.jpg){.aligncenter .size-medium} -->

## How big is your sheet? How small are the pieces?

| What to look at | Starting point |
|---|---|
| **The sheet you load** | Aim for at least **24″ × 24″**. A larger sheet gives the vacuum more to hold while the pieces are still joined. |
| **Each piece after the cut** | Aim for at least **144 square inches** of contact with the wasteboard, roughly **12″ × 12″**. Width and shape matter too. |
| **A small or narrow cutout** | For pieces smaller than **16″ × 16″**, or narrower than **12″** in either direction, plan to leave a thin layer for the final pass. |

Shape matters even when two pieces cover the same area. A 6″ × 24″ strip and a 12″ × 12″ square each cover 144 square inches. The long strip can shift more easily when the bit pushes across its narrow width. Lay out narrow pieces away from the outer edge of the table, where a cut can let air in along the edge.

Think of **solid wood grain as a bundle of tiny straws** running along the board. A cut across the grain exposes the ends of those straws. Depending on the species, air can travel through those openings and weaken the vacuum hold. When your design allows, lay out a long, narrow part with the grain running along its length. That leaves the exposed end grain on its two short ends.

> **PHOTO PLACEHOLDER 3 — Starting sheet and two equal-area pieces**
> On the bench, lay a 12″ × 12″ square and a 6″ × 24″ strip side by side on a contrasting 24″ × 24″ sheet. Shoot straight down. Keep all four corners of the starting sheet and the scale on Jay’s tape measure in frame. Both pieces cover 144 square inches.

<!-- ![A 12″ × 12″ square and a 6″ × 24″ strip resting on a 24″ × 24″ sheet beside a tape measure.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-sheet-and-cutout-sizes.jpg){.aligncenter .size-wide} -->

## How do you keep a small piece in place for the last cut?

Leave a paper-thin layer of material at the bottom of the outline. CNC users call this an **onion skin**. It keeps the piece joined to the sheet and limits the air that leaks through the cut.

Plan the onion skin in your **CAD/CAM software** when you create the toolpaths. For example, if your stock measures **0.750″** thick, set the first profile to **0.740″** deep. That leaves a **0.010″** skin. Program a slower finishing pass along the same outline to cut the last layer, then export both toolpaths and run them in **gSender**. If the freed piece is still too small or narrow to hold reliably, leave tabs or use another way to secure it.

> **PHOTO PLACEHOLDER 4 — What an onion skin looks like**
> Prepare two ¾″ offcuts with the same outline. On one, leave the example 0.010″ skin. On the other, finish the cut. On the bench, expose a cross-section through each groove and photograph the edges together with light from behind. Focus on the thin bridge at the bottom. A top view hides it.

<!-- ![Two sample edges showing a thin layer of wood beneath one cut and an open gap beneath the finished cut.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-onion-skin-cross-section.jpg){.aligncenter .size-wide} -->

An end mill can push a piece sideways or lift its edge. Once a corner lifts, air can rush underneath and the piece can come loose. An **upcut** bit tends to pull upward. A **downcut** bit pushes toward the table. Consider a downcut or compression bit when it suits the material and cut, and use lighter cuts on small pieces.

<!-- Engineering review: Confirm the full-load spindle examples before publishing numeric limits. The source gives 125 in³ and 255 in³ for contact area. Its approximate 100 N figure also needs test conditions to be useful as a holding-force estimate. -->

## How do you check the hold before cutting?

1. Clear chips and raised MDF fibres from the wasteboard. Wipe the underside of the material too. A single chip can prop up a corner of a small part.

    Look for old cut lines as well. If the last job cut too deeply, the next sheet can bridge a groove. Where that groove extends past the edge of the new sheet or a cutout, it gives outside air a path underneath the part. Move the part onto an unscarred area, or resurface the wasteboard if there’s enough thickness left. Replace it if the grooves are too deep to skim away.

2. Lay the material flat. Open the gate valve if the sheet covers the back half of the table. For work confined to the front half, close the gate valve to isolate the unused back half.

    > **PHOTO PLACEHOLDER 5 — Gate valve open and closed**
    > With the machine idle, take two frames from the same angle under the table as Jay shows each gate valve position. Include the valve mounting bracket and part of the rear assembly so readers can locate the handle. For the page, place the open position on the left and the closed position on the right.

    <!-- ![Two views of the gate valve, showing its handle in the open and closed positions.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-rear-gate-positions.jpg){.aligncenter .size-wide} -->

3. Start the pump. On the Black Box Hurricane vacuum pump, start **Primary** first. If you need more suction, turn on **Secondary** while Primary is running.

    > **PHOTO PLACEHOLDER 6 — Finding the pump switches**
    > Ritesh: Shoot the front of the pump square-on for both guides. Have Jay point just below Primary, keeping both switch labels readable. Check for glare on the panel before moving on.

    <!-- ![The Black Box Hurricane control panel with the Primary and Secondary switch labels visible.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-pump-switches.jpg){.aligncenter .size-medium} -->

4. With the spindle stopped, try to slide the material by hand and check the corners for gaps. If it shifts, reposition or secure it before starting the job. Repeat this check when you change sheets. A sheet that holds at the start can still release a small piece as its outline is cut.

    > **PHOTO PLACEHOLDER 7 — Jay checking the hold**
    > Photograph the actual pre-cut check with the vacuum on, the spindle stopped and the gantry parked away from Jay. Frame his hand pressing sideways against the sheet edge and include the corner where the sheet meets the wasteboard.

    <!-- ![Jay pressing sideways against the front edge of the sheet to check its hold with the spindle stopped.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-check-sheet-hold.jpg){.aligncenter .size-medium} -->

5. When the cut is complete and the spindle has stopped, switch off Secondary if it was in use, then Primary. Remove the parts and clear the table for the next job.

## Which MDF board do you seal or replace?

Use MDF for both layers of the table. It stays relatively flat, and air can pass through the top sheet once both faces have been skimmed. Plywood works well as **project material**, but its glued layers make it a poor choice for the wasteboard.

| Board | How to prepare it | When it wears |
|---|---|---|
| **Vacuum grid board (plenum)** — the lower, grooved ¾″ sheet | Fit ⅛″ painted hardboard beneath it. If the hardboard is unavailable, brush equal parts wood glue and water onto the bottom and all four edges of the grid board. Let it dry fully before carving the grid. | This board normally stays in place. |
| **Wasteboard (bleeder board)** — the plain MDF sheet your project rests on | Skim both faces to remove the dense outer skin. Leave the faces bare so air can pass through. | Clear chips and raised fibres after each job. Replace the sheet when grooves and damage let enough air leak through that your usual work no longer holds securely. Surface both faces of the replacement. |

> **PHOTO PLACEHOLDER 8 — Which board gets replaced?**
> Before loading the full sheet, set a manageable piece of surfaced wasteboard on the exposed grid board. Shoot low across the front corner so the plain upper face, its thickness and the grooves below are all visible. Have Jay point to the top piece a customer would replace.

<!-- ![A plain MDF wasteboard sample resting on the grooved grid board, with both layers visible at the edge.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-grid-board-and-wasteboard.jpg){.aligncenter .size-medium} -->
