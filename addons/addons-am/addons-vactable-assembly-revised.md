---
title: Vacuum Table Assembly
menu_order: 3
post_status: publish
post_excerpt: Installation instructions for the AltMill 4×8 vacuum table.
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

# Vacuum Table Assembly — AltMill 4×8

The **vacuum grid board** (plenum) is the sheet of MDF you’ll cut grooves into. A **painted hardboard** sheet sits underneath it to keep air from leaking through the bottom. The second sheet of MDF, the **wasteboard** (bleeder board), sits on top of the grid. The pump draws air through the wasteboard to hold your project in place.

## Unboxing

Check the parts in your **Sienci Labs plumbing kit** against the lists below. If you ordered the full kit, **Black Box** ships the vacuum pump and filter separately.

### Box 1 — Plumbing kit from Sienci Labs

**Pipes and inlet flanges**

- 1x Front assembly (lower right in the picture)
- 1x Rear assembly (upper right in the picture)
- 1x Front connector (T-branch)
- 1x Rear connector (straight)
- 4x Threaded inlet flanges
- 1x Inlet flange tool

**Gate Valve Assembly**

- 1x Gate valve body with sliding handle
- 2x Square gate valve flanges
- 2x Rubber gaskets
- 1x Valve mounting bracket
- 4x M5 × 40 mm socket head cap screws
- 4x M5 nylon locknuts

![Front connector (T-branch) and rear connector (straight) on the left. Rear assembly above the front assembly on the right. Gate valve assembly, inlet flanges, inlet flange tool and ratchet also shown.](/_images/_addons/addons_am/vactable/addons_vactable-plumbing-parts-needed.jpg){.aligncenter .size-wide}

The picture shows the gate valve assembled. You’ll need your own ⅜″-drive ratchet for the inlet flange tool.

**Mounting hardware and endmill**

- 2x Corner guides (left and right)
- 1 bag of #8 × ½″ wood screws, marked **1/2" Wood Screws**
- 2x M5 × 14 mm bolts, marked **M5X14 BOLT**
- 2x M5 T-nuts, marked **M5 T-Nut 30/30 EXT**
- 1x ⅜″ end mill

<!-- Kit packing check: Count the covered mounting positions on the production 4×8 with a full 4′ × 8′ grid board. Check the quantity in the #8 × ½″ wood screw bag against that total and add screws to the kit if needed. -->

**Pump connections**

- 1x 2″ flex hose
- 2x 2″ hose clamps
- 1x Filter union (straight fitting)
- 1x Reducer (stepped fitting)

![Pump connection parts from Sienci Labs. From left to right, 2″ flex hose, two 2″ hose clamps, filter union and reducer.](/_images/_addons/addons_am/vactable/addons_vactable-unboxing-pump-connections.jpg){.aligncenter .size-wide}

### Box 2 — Vacuum pump and filter from Black Box (full kit only)

- 1x Hurricane vacuum pump
- 1x Pump filter

Have someone help you lift the pump out of the box.

![Black Box Hurricane vacuum pump on the left and the pump filter on the right.](/_images/_addons/addons_am/vactable/addons_vactable-unboxing-pump-and-filter.jpg){.aligncenter .size-wide}

## Before you begin

If your AltMill is set up for joinery, follow the [joinery setup instructions](#joinery-setup) to return the table to its default layout before fitting the grid board.

### What you’ll need from the shop

<div style="display: flex; flex-wrap: wrap; gap: 0.5em 2em; align-items: flex-start;">
<div style="flex: 1 1 17em;">
<p><strong style="color: #80551f;">Sheet materials</strong></p>
<p><strong>Painted hardboard (bottom layer)</strong><br>One 4′ × 8′ sheet of ⅛″ painted hardboard to seal the underside of the grid board. If you can’t find it locally, you can <a href="#sealing-the-grid-board">seal the grid board with wood glue and water</a>.</p>
<p><strong>Vacuum grid board</strong><br>One 4′ × 8′ sheet of ¾″ MDF. You’ll cut the grid and four inlet holes in this sheet.</p>
<p><strong>Wasteboard (upper sheet)</strong><br>One 4′ × 8′ sheet of ½″ or ¾″ MDF. Choose ¾″ if you want both sheets the same thickness. Set this sheet aside until you’re ready to surface it.</p>
</div>
<div style="flex: 1 1 17em;">
<p><strong style="color: #80551f;">Tools</strong></p>
<ul>
<li>A collet that fits the ⅜″ shank of the supplied end mill, and a surfacing bit for the wasteboard</li>
<li>Hex keys (including 4 mm) and a wrench that fits the M5 nylon locknuts</li>
<li>A driver for the supplied #8 wood screws, a flathead screwdriver for the 2″ hose clamps and a ⅜″-drive ratchet for the inlet flange tool</li>
<li>A drill, a 3/16″ metal-cutting bit for the crossbeams, a wood pilot bit sized for #8 screws, masking tape, a tape measure and a pencil</li>
</ul>
</div>
</div>

### Download the vacuum grid G-code

Both files cut the same grid. Choose the file for your spindle below, then click **Download** in Google Drive to save the `.nc` file.

| Your spindle | Download from Google Drive | Estimated cut time |
|---|---|---|
| **1.5 kW** | **[Download the 1.5 kW G-code](https://drive.google.com/file/d/1C6Kasd6z1BAoMYMwawJ95JT0HBvhhJvp/view?usp=sharing)** | About 53 minutes |
| **2.2 kW** | **[Download the 2.2 kW G-code](https://drive.google.com/file/d/1zig-BnKImvQ-xHkHiImmlHCrev41BXBb/view?usp=sharing)** | About 35 minutes |

We’re installing the pump and valve on the **right side** of the machine. Left and right are as viewed from the front. If you’re putting the pump on the left, follow the [left-side pump installation instructions](#left-side-pump-installation). Make sure you have enough room to reach the valve handle and the filter.

![Pump, filter and gate valve on the right side of the AltMill, viewed from the front](/_images/_addons/addons_am/vactable/addons_vactable-complete-plumbing-overview.jpg){.aligncenter .size-medium}

Keep the pump unplugged while you assemble the pipes and filter. Before connecting it, check the voltage and circuit requirements on the pump nameplate and in its manual. If your shop outlet or circuit needs to change, have a qualified electrician check it.

<!-- Engineering review: Verify the plug and electrical rating on the production pump before adding a receptacle specification. The Assembly 2.0 tab pairs L5-30 with 220–240 V. -->

## Assembly

### Fit the grid board

1. With the CNC powered off, remove the existing wasteboard and MDF table surface to expose the metal crossbeams.

2. Fit the two corner guides to the frame as shown. Use the markings on the guides to orient them for the left and right sides. Each guide gives a corner of the MDF an edge to rest against.

    ![Corner guide fitted between the machine rail and a corner of the MDF](/_images/_addons/addons_am/vactable/addons_vactable-mdf-corner-guide-install.jpg){.aligncenter .size-medium}

3. Lay the **⅛″ painted hardboard** on the crossbeams, then slide the **¾″ MDF grid board** over it. Line up the edges of the two sheets and slide them against both corner guides.

    ![MDF grid board sliding onto the frame over the painted hardboard](/_images/_addons/addons_am/vactable/addons_vactable-mdf-sheet-install.jpg){.aligncenter .size-medium}

    ![Top view of both corners of the grid board seated against the guides](/_images/_addons/addons_am/vactable/addons_vactable-mdf-corner-guides-top-view.jpg){.aligncenter .size-medium}

4. Mark two extra mounting holes on each crossbeam that supports the board, except the crossbeam at the very back. Measure **2¼″ in from the left edge of the board** for one hole and **2¼″ in from the right edge** for the other. Mark the same mounting face as the existing screw holes. Check the planned screw locations against the grid and its four inlet holes. Move the sheets out of the way and drill the marks in the metal with a **3/16″ bit**. Clear the metal chips before laying the sheets back against the guides. Check that both sheets are square against the guides before fastening them.

5. From underneath, use the crossbeam holes to guide a **wood pilot bit sized for the #8 screws**. Mark the bit with tape for a pilot **¾″ deep**, measured from the underside of the hardboard into the two sheets together. If you reference the tape against the underside of the crossbeam, include the distance from that face to the underside of the hardboard when marking the bit. If you’re using the [glue-sealed MDF](#sealing-the-grid-board) alone, shorten the pilot to suit the screw so it stops inside the MDF.

6. Have a helper press the sheets flat from above, clear of the drill, or use stable weights. Start at the middle of the table and work outward. At each hole, **drill one pilot, then drive one #8 × ½″ wood screw** from below before moving to the next hole. Work from the centre of each crossbeam toward its ends so the sheets pull down flat. Use all seven holes in each modified crossbeam and the existing holes wherever the board rests at the back. Remove the weights when the boards are secure.

### Cut the grid and inlet holes

1. Fit the supplied ⅜″ end mill. In gSender, load the file for your spindle. For the [1.5 kW spindle](https://drive.google.com/file/d/1C6Kasd6z1BAoMYMwawJ95JT0HBvhhJvp/view?usp=sharing), the filename ends in `_1_5kw.nc`. For the [2.2 kW spindle](https://drive.google.com/file/d/1zig-BnKImvQ-xHkHiImmlHCrev41BXBb/view?usp=sharing), it ends in `_2_2kw.nc`.

2. Set **X and Y zero at the front-left corner of the grid board**. Set **Z zero on the top face of the MDF**. Both files use this same starting point.

3. Preview the toolpath. You should see four gridded areas, each with one inlet hole. Check that the full grid fits on your sheet and that all four inlet cuts have clear space below the board. Check the cut against the crossbeams and mounting screws before running the file. Once the spindle stops, clear the chips from the grooves and all four openings. From under the table, check that all four inlet holes go through the MDF. If you used painted hardboard under the grid board, check that all four inlets are open through that sheet too.

    ![MDF grid board before and after cutting the grooves and four inlet holes](/_images/_addons/addons_am/vactable/addons_vactable-plenum-before-and-after-machining.jpg){.aligncenter .size-medium}

### Assemble the gate valve

![Front connector (T-branch) and rear connector (straight) on the left. Rear assembly above the front assembly on the right. Gate valve assembly, inlet flanges, inlet flange tool and ratchet also shown.](/_images/_addons/addons_am/vactable/addons_vactable-plumbing-parts-needed.jpg){.aligncenter .size-wide}

Lay out the front and rear assemblies, their connectors, the gate valve parts, the inlet flanges and the flange tool on the table as shown. Put the straight rear connector beside the rear assembly and the T-shaped front connector beside the front assembly.

The pipe joints are a **dry fit**. Push each pipe fully into its fitting by hand and leave it unglued. Suction helps hold the seated joints together while the pump is running.

1. Fit a rubber gasket around the opening on **each side** of the gate valve body.

    ![Gate valve with its gate valve flanges, valve mounting bracket, M5X14 BOLT and M5 T-Nut 30/30 EXT mounting hardware](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-parts-needed.jpg){.aligncenter .size-wide}

2. Place a **gate valve flange** against each gasket with the round pipe connection facing out. Slip the **valve mounting bracket** over one round connection and line up the four corner holes. For a left-side pump, rotate the bracket 180° as described in the [left-side pump instructions](#left-side-pump-installation).

    ![Gate valve body with a gasket and gate valve flange on each side, and the valve mounting bracket on the outside](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-exploded-view.jpg){.aligncenter .size-medium}

3. Pass the four M5 × 40 mm socket head cap screws through the assembly from the side opposite the valve mounting bracket. Fit the four M5 nylon locknuts on the bracket side and tighten them evenly. Slide the handle in and out to check that the gate moves freely.

    ![Gate valve assembly with the valve mounting bracket attached and the handle accessible](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-assembled.jpg){.aligncenter .size-medium}

4. Take two bolts labelled **M5X14 BOLT**. Put one through each hole at the top of the valve mounting bracket. Thread one **M5 T-Nut 30/30 EXT** onto each bolt. Leave both loose enough to slide into the crossbeam slot.

    ![Two M5X14 BOLT fasteners through the valve mounting bracket with M5 T-Nut 30/30 EXT fasteners loosely attached](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-mounting-hardware.jpg){.aligncenter .size-medium}

### Install the rear assembly and gate valve

The gate valve sits between the front assembly and rear assembly. The steps below show the right-side installation.

![Front assembly and rear assembly joined beneath the vacuum grid board](/_images/_addons/addons_am/vactable/addons_vactable-plumbing-under-table-overview.jpg){.aligncenter .size-medium}

1. Find the **rear assembly**. From below, lift its two upright openings to the rear pair of holes in the grid board. Point the side connection toward the gate valve. From above, thread one inlet flange into each opening by hand. Leave both just tight enough to support the assembly while it can still shift for alignment. You’ll snug all four flanges after the front assembly is connected.

    ![Rear assembly held under the board with two threaded inlet flanges lowered from above](/_images/_addons/addons_am/vactable/addons_vactable-rear-plenum-install.jpg){.aligncenter .size-medium}

2. Under the table, slide one end of the **rear connector** into the side connection on the rear assembly. Slide the gate valve onto the other end. Bring the valve mounting bracket up to the crossbeam slot with the handle pointing toward the outside of the table.

    ![Rear connector between the rear assembly and the gate valve](/_images/_addons/addons_am/vactable/addons_vactable-gate-tube-install.jpg){.aligncenter .size-medium}

3. Seat both ends of the rear connector. Engage both T-nuts in the crossbeam slot and tighten the two mounting bolts. Pull the handle out and push it back in. The handle should clear the frame, and the bracket and pipe should stay in place.

    ![Gate valve mounted to the crossbeam and connected to the rear assembly](/_images/_addons/addons_am/vactable/addons_vactable-gate-tube-installed.jpg){.aligncenter .size-medium}

### Connect the front assembly

1. Find the **front connector** (the one with the T-branch). From the front of the table, slide its short end into the open side of the gate valve. Point the branch **down**. This is where the 2″ flex hose will connect.

    ![Front connector with its branch facing down, sliding toward the gate valve](/_images/_addons/addons_am/vactable/addons_vactable-tee-tube-install.jpg){.aligncenter .size-medium}

2. From the front of the machine, support the **front assembly** under the grid board. Line up its left opening with the **front-left inlet hole**. From above, thread the left inlet flange in loosely by hand. Let that flange hold the left end in position while the assembly hangs vertically below it. Continue to support the free end.

    <!-- Daniel photo: Replace the old angled-install image with the left-flange-first view, then enable the image below. -->
    <!-- ![Front-left inlet flange loosely supporting the front assembly under the grid board](/_images/_addons/addons_am/vactable/addons_vactable-front-plenum-install.jpg){.aligncenter .size-medium} -->

3. Lift the right end to the **front-right inlet hole**. Start the right inlet flange loosely by hand, then slip the elbow of the front assembly onto the **front connector**. The two loose flanges give you room to line up the joint. Seat it fully with the T-branch pointing down.

    <!-- Daniel photo: From the front, show the right flange started and the elbow meeting the front connector. Replace the previous flange image, then enable the image below. -->
    <!-- ![Right inlet flange loosely threaded as the front assembly elbow meets the front connector](/_images/_addons/addons_am/vactable/addons_vactable-front-inlet-flanges-install.jpg){.aligncenter .size-medium} -->

4. Once both assemblies and connectors are seated, **tighten all four inlet flanges**. Fit the tabs of the inlet flange tool into each flange, insert a ⅜″-drive ratchet and snug the flange. With the machine stopped, feel across all four rims. They should sit flush with or below the grid board so the wasteboard lies flat.

    ![Inlet flange tool seated in an inlet flange and turned with a ratchet](/_images/_addons/addons_am/vactable/addons_vactable-inlet-flange-socket-wrench.jpg){.aligncenter .size-medium}

### Connect the pump and filter

1. With a helper, position the unplugged pump beneath the table on the valve side. Face the pump inlet toward the downward branch on the front connector. Leave the cooling vents clear and the switches and filter within reach.

    ![Pump and filter beneath the table on the same side as the gate valve](/_images/_addons/addons_am/vactable/addons_vactable-pump-and-filter-overview.jpg){.aligncenter .size-medium}

2. Find the **pump filter**, **filter union**, **reducer**, **2″ flex hose** and two **2″ hose clamps**.

    ![Hurricane vacuum pump, pump filter, filter union, reducer, 2″ flex hose and two 2″ hose clamps](/_images/_addons/addons_am/vactable/addons_vactable-pump-and-filter-parts-needed.jpg){.aligncenter .size-wide}

3. Remove the shipping cap from the pump inlet if fitted. Attach the filter union to the inlet and connect the filter to the union. Turn the filter so its remaining opening faces up toward the branch under the table.

    ![Filter union and pump filter lined up with the pump inlet](/_images/_addons/addons_am/vactable/addons_vactable-pump-filter-install.jpg){.aligncenter .size-medium}

4. Fit the wide end of the reducer to the top opening of the filter. Slip both 2″ hose clamps over the 2″ flex hose, then push one end of the hose over the narrow end of the reducer and the other over the downward branch. Slide a clamp over each connection and tighten both with the flathead screwdriver.

    ![2″ flex hose and reducer connecting the front connector to the pump filter](/_images/_addons/addons_am/vactable/addons_vactable-filter-flex-hose-install.jpg){.aligncenter .size-medium}

5. Check that the hose stays round, with no kink between the filter and the table. Give each end a gentle tug to check that the clamps hold.

### Surface the wasteboard

Find the **Primary** and **Secondary** switches on the front of the Hurricane pump. You’ll use them before starting each face of the wasteboard.

<!-- Ritesh photo: Front-on close-up of the production Hurricane control panel with Primary and Secondary legible in the same frame. Use the same image in the guidelines. -->
<!-- ![Primary and Secondary switches on the front of the Hurricane vacuum pump](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-pump-switches.jpg){.aligncenter .size-medium} -->

1. With the spindle off, fit your surfacing bit. Clear the chips from the vacuum grid board, lay the MDF wasteboard flat over the grid and open the gate valve so both halves of the table have suction.

2. Connect the Hurricane to its matching power supply. Turn on **Primary**. Once you hear it running, turn on **Secondary**. Keep both on while you cut.

3. With the spindle stopped, try to slide the wasteboard by hand. It should stay put. If it shifts, check that the sheet covers the grid, the gate valve is open and the 2″ flex hose is secure. Check the hold again before cutting.

4. In gSender, open **Tools → Surfacing** and use millimetres. For **one 2 mm pass per face**, set both **Cut Depth** and **Max** to **2 mm**. Use this setting with a surfacing bit rated for a 2 mm pass in MDF. If your bit calls for a shallower pass, reduce **Cut Depth** and leave **Max** at **2 mm**. Set the area to cover the wasteboard and select the front-left starting corner. For a walkthrough of the gSender tool, see [CNC Tips | Surfacing 101](https://www.youtube.com/watch?v=hZ8ltb0w3Ao).

5. Set X and Y zero at the front-left corner of the wasteboard and Z zero on its top face. Preview the surfacing toolpath, then run it. When the spindle has stopped, turn off **Secondary**, then **Primary**.

6. Clear the chips from the wasteboard and grid. Flip the sheet so the freshly cut face rests on the grid and line it up in the same position. Turn on **Primary**, then **Secondary** once Primary is running. With the spindle stopped, check again that the sheet won’t slide.

7. Reset **Z zero on the new top face**. Run the same toolpath on the second face. With **Cut Depth** and **Max** both set to **2 mm**, this takes **one pass**. When the spindle has stopped, turn off **Secondary**, then **Primary**.

Clear the dust and look across the wasteboard. The freshly cut face should have an even texture all the way to the edges. Leave the wasteboard on the grid, ready for your first project.

<!-- Photo for Marketing: With the machine stopped, place an offcut with its factory face up beside the freshly surfaced wasteboard. Shoot close with light from the side so the smooth factory skin and exposed MDF fibres are easy to compare. -->
<!-- ![Smooth factory MDF on an offcut beside the exposed fibres of the surfaced wasteboard.](/_images/_addons/addons_am/vactable/addons_vactable-wasteboard-surface-comparison.jpg){.aligncenter .size-medium} -->

<!-- Engineering review: Identify the bit used for the vacuum-table 2 mm single-pass setup. The general AltMill 4×8 surfacing tutorial recommends 1 mm or less with a large bit. -->

<h3 id="joinery-setup">Joinery setup</h3>

If your table is set up for joinery, follow the [AltMill 4×8 table setup guide](https://resources.sienci.com/view/am4x8-table-setup/) to return it to the [default layout](https://resources.sienci.com/view/am4x8-joinery-configuration/) before installing the vacuum table.

<h3 id="left-side-pump-installation">Left-side pump installation</h3>

To put the pump on the left side of the 4×8, mirror the plumbing steps from left to right. Rotate the gate valve mounting bracket **180°** so the handle projects to the **right side of the valve** when viewed from the front of the machine. Check that it opens and closes freely before tightening the mounting bolts.

<h3 id="sealing-the-grid-board">Sealing the grid board</h3>

> If you can’t find ⅛″ painted hardboard, mix equal parts wood glue and water (50/50) and brush the mixture onto the **bottom and all four edges** of the MDF grid board. Leave the top face bare. Let the coating dry fully before carving the grid pattern.
