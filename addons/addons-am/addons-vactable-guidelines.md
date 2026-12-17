---
title: Vacuum Table Guidelines
menu_order: 4
post_status: publish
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

## Which materials hold well?

Flat sheets of plywood with smooth faces (grades A or B), MDF, high-density fibreboard (HDF), particleboard and plastic are good candidates. The underside needs to sit flat against the wasteboard.

Look along the edges before cutting. A warped corner, a raised knot or a chip trapped underneath can leave a gap. Waxed stock can slide even when it lies flat, and very porous stock lets air leak through. For a small cutting board, a rough slab or a narrow guitar part that shifts under vacuum, use clamps or another workholding method suited to the piece.

## How big is your sheet? How small are the pieces?

| What to look at | Starting point |
|---|---|
| **The sheet you load** | Aim for at least **24″ × 24″**. A larger sheet gives the vacuum more to hold while the pieces are still joined. |
| **Each piece after the cut** | Aim for at least **144 square inches** of contact with the wasteboard, roughly **12″ × 12″**. Width and shape matter too. |
| **A small or narrow cutout** | For pieces smaller than **16″ × 16″**, or narrower than **12″** in either direction, plan to leave a thin layer for the final pass. |

Shape matters even when two pieces cover the same area. A 6″ × 24″ strip and a 12″ × 12″ square each cover 144 square inches. The long strip can shift more easily when the bit pushes across its narrow width. Lay out narrow pieces away from the outer edge of the table, where a cut can let air in along the edge.

Think of **solid wood grain as a bundle of tiny straws** running along the board. A cut across the grain exposes the ends of those straws. Depending on the species, air can travel through those openings and weaken the vacuum hold. When your design allows, lay out a long, narrow part with the grain running along its length. That leaves the exposed end grain on its two short ends.

## How do you keep a small piece in place for the last cut?

Leave a paper-thin layer of material at the bottom of the outline. CNC users call this an **onion skin**. It keeps the piece joined to the sheet and limits the air that leaks through the cut.

Plan the onion skin in your **CAD/CAM software** when you create the toolpaths. For example, if your stock measures **0.750″** thick, set the first profile to **0.740″** deep. That leaves a **0.010″** skin. Program a slower finishing pass along the same outline to cut the last layer, then export both toolpaths and run them in **gSender**. If the freed piece is still too small or narrow to hold reliably, leave tabs or use another way to secure it.

An end mill can push a piece sideways or lift its edge. Once a corner lifts, air can rush underneath and the piece can come loose. An **upcut** bit tends to pull upward. A **downcut** bit pushes toward the table. Consider a downcut or compression bit when it suits the material and cut, and use lighter cuts on small pieces.

## How do you check the hold before cutting?

1. Clear chips and raised MDF fibres from the wasteboard. Wipe the underside of the material too. A single chip can prop up a corner of a small part.

    Look for old cut lines as well. If the last job cut too deeply, the next sheet can bridge a groove. Where that groove extends past the edge of the new sheet or a cutout, it gives outside air a path underneath the part. Move the part onto an unscarred area, or resurface the wasteboard if there’s enough thickness left. Replace it if the grooves are too deep to skim away.

2. Lay the material flat. Open the gate valve if the sheet covers the back half of the table. For work confined to the front half, close the gate valve to isolate the unused back half.

    ![Gate valve with its pull handle extended](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-assembled.jpg){.aligncenter .size-medium}

3. Find the **Primary** and **Secondary** switches on the front of the Black Box Hurricane vacuum pump. Start **Primary** first. If you need more suction, turn on **Secondary** while Primary is running.

    ![](/_images/_addons/addons_am/vactable/addons_vactable-vac-buttons.jpg){.aligncenter .size-medium}

4. With the spindle stopped, try to slide the material by hand and check the corners for gaps. If it shifts, reposition or secure it before starting the job. Repeat this check when you change sheets. A sheet that holds at the start can still release a small piece as its outline is cut.

5. When the cut is complete and the spindle has stopped, switch off Secondary if it was in use, then Primary. Remove the parts and clear the table for the next job.

## Which MDF board do you seal or replace?

Use MDF for both layers of the table. It stays relatively flat, and air can pass through the top sheet once both faces have been skimmed. Plywood works well as **project material**, but its glued layers make it a poor choice for the wasteboard.

| Board | How to prepare it | When it wears |
|---|---|---|
| **Vacuum grid board (plenum)** — the lower, grooved ¾″ sheet | Fit ⅛″ painted hardboard beneath it. If the hardboard is unavailable, brush equal parts wood glue and water onto the bottom and all four edges of the grid board. Let it dry fully before carving the grid. | This board normally stays in place. |
| **Wasteboard (bleeder board)** — the plain MDF sheet your project rests on | Skim both faces to remove the dense outer skin. Leave the faces bare so air can pass through. | Clear chips and raised fibres after each job. Replace the sheet when grooves and damage let enough air leak through that your usual work no longer holds securely. Surface both faces of the replacement. |
