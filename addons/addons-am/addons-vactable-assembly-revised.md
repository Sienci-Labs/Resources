---
title: Vacuum Table Assembly
menu_order: 3
post_status: draft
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

Your vacuum table uses two sheets of MDF. The **vacuum grid board** (plenum) is the lower sheet. You’ll cut grooves in it so the pump can draw air across the table. The **wasteboard** (bleeder board) sits on top. The pump draws air through it to hold your project in place.

## Unboxing

Lay the four pipe pieces on your bench and match their shapes to the picture.

![BACK PIPE ASSEMBLY above the FRONT PIPE ASSEMBLY on the right, with the two connecting pipes, gate valve assembly, inlet flange and inlet flange tool](/_images/_addons/addons_am/vactable/addons_vactable-plumbing-parts-needed.jpg){.aligncenter .size-medium .wid}

- **FRONT PIPE ASSEMBLY** and **BACK PIPE ASSEMBLY** are the two pipes on the right. Each has two openings that face up and connect to the vacuum grid board. The BACK PIPE ASSEMBLY is at the top of the picture.
- **Connecting pipes.** The straight connecting pipe joins the BACK PIPE ASSEMBLY to the gate valve. The T-branch connecting pipe joins the FRONT PIPE ASSEMBLY to the gate valve. Its branch points down toward the pump.
- **Gate valve.** Look for the body with the sliding handle. The picture shows the gate valve assembly after the two square gate valve flanges, two rubber gaskets and valve mounting bracket are in place.
- **Inlet flanges.** Find the four threaded rings and the flat **inlet flange tool** that fits into their slots. Use your own ⅜″-drive ratchet to turn the tool.

<!-- Production check: The label sheet also reads CENTER PIPE ASSEMBLY. Confirm which connecting piece or group carries it before adding that name to the diagram and steps. -->

**Hardware and fittings**

- Look for the **Fastening Hardware** and **Mounting Hardware** labels when you unpack the hardware. For the grid board, find the bag marked **1/2" Wood Screws** (#8), the two corner guides and the ⅜″ end mill.
- For the valve mounting bracket, look for **M5X14 BOLT** and **M5 T-Nut 30/30 EXT**. Check the number on the T-nut label. **M5 T-Nut 20/20 EXT** identifies a different T-nut.
- For the pump connection, set aside the **2″ flex hose**, two **2″ hose clamps**, **filter union** (the straight connector) and **reducer** (the stepped connector). A sticker marked **Clamp Here** identifies a clamp position.

**If you ordered the full kit**, you’ll also have a Black Box Hurricane vacuum pump and its pump filter. When it’s time to move the pump, get someone to give you a hand. It’s very heavy for one person, and we don’t want you getting hurt!

## Before you begin

### What you’ll need from the shop

<div style="display: flex; flex-wrap: wrap; gap: 0.5em 2em; align-items: flex-start;">
<div style="flex: 1 1 17em;">
<p><strong style="color: #80551f;">The two MDF sheets</strong></p>
<p><strong>Vacuum grid board (lower sheet)</strong><br>One 49″ × 97″ sheet of ¾″ MDF. You’ll cut the grid and four inlet holes in this sheet.</p>
<p><strong>Wasteboard (upper sheet)</strong><br>One 4′ × 8′ sheet of ½″ or ¾″ MDF. Choose ¾″ if you want both sheets the same thickness. Set this sheet aside until you’re ready to surface it.</p>
</div>
<div style="flex: 1 1 17em;">
<p><strong style="color: #80551f;">Tools and sealer</strong></p>
<ul>
<li>A collet that fits the ⅜″ shank of the supplied end mill, and a surfacing bit for the wasteboard</li>
<li>Hex keys (including 4 mm) and a wrench that fits the M5 nylon locknuts</li>
<li>A driver for the supplied #8 wood screws, a flathead screwdriver for the 2″ hose clamps and a ⅜″-drive ratchet for the inlet flange tool</li>
<li>One sheet of melamine-coated hardboard (0.1″–0.25″ thick) or equal parts wood glue and water to seal the underside of the vacuum grid board</li>
</ul>
</div>
</div>

### Download the vacuum grid G-code

Both files cut the same grid. Choose the file for your spindle below, then click **Download** in Google Drive to save the `.nc` file.

| Your spindle | Download from Google Drive | Estimated cut time |
|---|---|---|
| **1.5 kW** | **[Download the 1.5 kW G-code](https://drive.google.com/file/d/1C6Kasd6z1BAoMYMwawJ95JT0HBvhhJvp/view?usp=sharing)** | About 53 minutes |
| **2.2 kW** | **[Download the 2.2 kW G-code](https://drive.google.com/file/d/1zig-BnKImvQ-xHkHiImmlHCrev41BXBb/view?usp=sharing)** | About 35 minutes |

We’re installing the pump and valve on the **right side** of the machine. The picture below shows the setup from the front. Make sure you have enough room to reach the valve handle and the filter.

![Pump, filter and gate valve on the right side of the AltMill, viewed from the front](/_images/_addons/addons_am/vactable/addons_vactable-complete-plumbing-overview.jpg){.aligncenter .size-medium}

Keep the pump unplugged while you assemble the pipes and filter. Before connecting it, check the voltage and circuit requirements on the pump nameplate and in its manual. If your shop outlet or circuit needs to change, have a qualified electrician check it.

<!-- Engineering review: Verify the plug and electrical rating on the production pump before adding a receptacle specification. The Assembly 2.0 tab pairs L5-30 with 220–240 V. -->

## Assembly

### Fit the grid board

1. Remove the existing wasteboard and MDF table surface to expose the metal crossbeams.

2. Fit the two corner guides to the frame as shown. Use the markings on the guides to orient them for the left and right sides. Each guide gives a corner of the MDF an edge to rest against.

    ![Corner guide fitted between the machine rail and a corner of the MDF](/_images/_addons/addons_am/vactable/addons_vactable-mdf-corner-guide-install.jpg){.aligncenter .size-medium}

3. Prepare the **¾″ grid board**. If you’re using melamine-coated hardboard, lay it on the crossbeams and slide the MDF over it. If you’re using glue and water, brush the mixture over the underside of the MDF and let it dry before placing the board on the frame. Leave the top face bare for machining.

    ![Lower MDF sheet sliding onto the frame over the optional hardboard backing](/_images/_addons/addons_am/vactable/addons_vactable-mdf-sheet-install.jpg){.aligncenter .size-medium}

4. Slide the MDF against both corner guides so it sits square. For a firm hold, start with the mounting holes about **6″ in from the edge of the grid board**. Drive the #8 screws from the **1/2" Wood Screws** bag up through the crossbeam mounting holes into the MDF, keeping the board against both guides as you fasten it.

    ![Top view of both corners of the grid board seated against the guides](/_images/_addons/addons_am/vactable/addons_vactable-mdf-corner-guides-top-view.jpg){.aligncenter .size-medium}

### Cut the grid and inlet holes

1. Fit the supplied ⅜″ end mill. In gSender, load the file for your spindle. For the [1.5 kW spindle](https://drive.google.com/file/d/1C6Kasd6z1BAoMYMwawJ95JT0HBvhhJvp/view?usp=sharing), the filename ends in `_1_5kw.nc`. For the [2.2 kW spindle](https://drive.google.com/file/d/1zig-BnKImvQ-xHkHiImmlHCrev41BXBb/view?usp=sharing), it ends in `_2_2kw.nc`.

2. Set **X and Y zero at the front-left corner of the grid board**. Set **Z zero on the top face of the MDF**. Both files use this same starting point.

3. Preview the toolpath. You should see four gridded areas, each with one inlet hole. Check that the cut clears the metal frame and mounting screws, then run the file. Once the spindle stops, clear the chips from the grooves and all four openings. From under the table, check that all four inlet holes go through the MDF. If you used melamine-coated hardboard under the grid board, make sure all four holes go through that sheet too.

    ![MDF grid board before and after cutting the grooves and four inlet holes](/_images/_addons/addons_am/vactable/addons_vactable-plenum-before-and-after-machining.jpg){.aligncenter .size-medium}

### Assemble the gate valve

1. Fit a rubber gasket around the opening on **each side** of the gate valve body.

    ![Gate valve with its gate valve flanges, valve mounting bracket, M5X14 BOLT and M5 T-Nut 30/30 EXT mounting hardware](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-parts-needed.jpg){.aligncenter .size-medium .wid}

2. Place a **gate valve flange** against each gasket with the round pipe connection facing out. Slip the **valve mounting bracket** over one round connection and line up the four corner holes. For a left-side installation, turn the bracket 180° so the handle will face out.

    ![Gate valve body with a gasket and gate valve flange on each side, and the valve mounting bracket on the outside](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-exploded-view.jpg){.aligncenter .size-medium}

3. Pass the four M5 × 40 mm socket head cap screws through the assembly from the side opposite the valve mounting bracket. Fit the four M5 nylon locknuts on the bracket side and tighten them evenly. Slide the handle in and out to check that the gate moves freely.

    ![Gate valve assembly with the valve mounting bracket attached and the handle accessible](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-assembled.jpg){.aligncenter .size-medium}

4. Take two bolts labelled **M5X14 BOLT**. Put one through each hole at the top of the valve mounting bracket. Thread one **M5 T-Nut 30/30 EXT** onto each bolt. Leave both loose enough to slide into the crossbeam slot.

    ![Two M5X14 BOLT fasteners through the valve mounting bracket with M5 T-Nut 30/30 EXT fasteners loosely attached](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-mounting-hardware.jpg){.aligncenter .size-medium}

### Install the BACK PIPE ASSEMBLY and gate valve

The gate valve sits between the FRONT PIPE ASSEMBLY and BACK PIPE ASSEMBLY, with the handle facing out where you can reach it.

![FRONT PIPE ASSEMBLY and BACK PIPE ASSEMBLY joined beneath the vacuum grid board](/_images/_addons/addons_am/vactable/addons_vactable-plumbing-under-table-overview.jpg){.aligncenter .size-medium}

1. Find the **BACK PIPE ASSEMBLY**. From below, lift its two upright openings to the rear pair of holes in the grid board. Point the side connection toward the gate valve. From above, start one threaded inlet flange in each opening by hand. Leave both loose until the threads have caught.

    ![BACK PIPE ASSEMBLY held under the board with two threaded inlet flanges lowered from above](/_images/_addons/addons_am/vactable/addons_vactable-rear-plenum-install.jpg){.aligncenter .size-medium}

2. Fit the tabs on the flat inlet flange tool into the slots in the first flange. Insert your ⅜″-drive ratchet into the square hole in the tool and tighten the flange until snug. Repeat for the second flange. Both rims should sit flush with or below the grid board so the wasteboard can lie flat.

    ![Inlet flange tool seated in the inlet flange and turned with a ratchet](/_images/_addons/addons_am/vactable/addons_vactable-inlet-flange-socket-wrench.jpg){.aligncenter .size-medium}

3. Under the table, slide one end of the straight connecting pipe into the side connection on the BACK PIPE ASSEMBLY. Slide the gate valve onto the other end. Bring the valve mounting bracket up to the crossbeam slot with the handle pointing toward the outside of the table.

    ![Straight connecting pipe between the BACK PIPE ASSEMBLY and the gate valve](/_images/_addons/addons_am/vactable/addons_vactable-gate-tube-install.jpg){.aligncenter .size-medium}

4. Seat both ends of the straight connecting pipe. Engage both T-nuts in the crossbeam slot and tighten the two mounting bolts. Pull the handle out and push it back in. The handle should clear the frame, and the bracket and pipe should stay in place.

    ![Gate valve mounted to the crossbeam and connected to the BACK PIPE ASSEMBLY](/_images/_addons/addons_am/vactable/addons_vactable-gate-tube-installed.jpg){.aligncenter .size-medium}

### Connect the FRONT PIPE ASSEMBLY

1. Find the **T-branch connecting pipe**. From the front of the table, slide its short end into the open side of the gate valve. Point the branch **down**. This is where the 2″ flex hose will connect.

    ![T-branch connecting pipe with its branch facing down, sliding toward the gate valve](/_images/_addons/addons_am/vactable/addons_vactable-tee-tube-install.jpg){.aligncenter .size-medium}

2. Hold the **FRONT PIPE ASSEMBLY** at an angle beneath the table. Slide its elbow onto the free end of the T-branch connecting pipe. Keep the far end lowered while you seat the joint.

    ![FRONT PIPE ASSEMBLY held at an angle to meet the T-branch connecting pipe](/_images/_addons/addons_am/vactable/addons_vactable-front-plenum-install.jpg){.aligncenter .size-medium}

3. Swing the lowered end upward until the two openings line up with the front pair of holes in the grid board.

    ![FRONT PIPE ASSEMBLY rotating upward toward the underside of the grid board](/_images/_addons/addons_am/vactable/addons_vactable-front-plenum-rotate.jpg){.aligncenter .size-medium}

4. Hold the pipe in place. From above, thread the two remaining inlet flanges into the pipe by hand. Start both before tightening either one.

    ![Two threaded inlet flanges positioned over the front holes in the grid board](/_images/_addons/addons_am/vactable/addons_vactable-front-inlet-flanges-install.jpg){.aligncenter .size-medium}

5. Use the inlet flange tool and ratchet to snug both flanges. Run your hand across the four flange rims with the machine stopped. The wasteboard should be able to sit flat across all four.

    ![Ratchet engaging the inlet flange tool to tighten a front inlet flange](/_images/_addons/addons_am/vactable/addons_vactable-inlet-flange-socket-wrench.jpg){.aligncenter .size-medium}

### Connect the pump and filter

1. With a helper, position the unplugged pump beneath the table on the valve side. Face the pump inlet toward the downward branch on the T-branch connecting pipe. Leave the cooling vents clear and the switches and filter within reach.

    ![Pump and filter beneath the table on the same side as the gate valve](/_images/_addons/addons_am/vactable/addons_vactable-pump-and-filter-overview.jpg){.aligncenter .size-medium}

2. Find the **pump filter**, **filter union**, **reducer**, **2″ flex hose** and two **2″ hose clamps**.

    ![Hurricane vacuum pump, pump filter, filter union, reducer, 2″ flex hose and two 2″ hose clamps](/_images/_addons/addons_am/vactable/addons_vactable-pump-and-filter-parts-needed.jpg){.aligncenter .size-medium .wid}

3. Remove the shipping cap from the pump inlet if fitted. Attach the filter union to the inlet and connect the filter to the union. Turn the filter so its remaining opening faces up toward the branch under the table.

    ![Filter union and pump filter lined up with the pump inlet](/_images/_addons/addons_am/vactable/addons_vactable-pump-filter-install.jpg){.aligncenter .size-medium}

4. Fit the wide end of the reducer to the top opening of the filter. Slip both 2″ hose clamps over the 2″ flex hose, then push one end of the hose over the narrow end of the reducer and the other over the downward branch. Slide a clamp over each connection and tighten both with the flathead screwdriver.

    ![2″ flex hose and reducer connecting the T-branch connecting pipe to the pump filter](/_images/_addons/addons_am/vactable/addons_vactable-filter-flex-hose-install.jpg){.aligncenter .size-medium}

5. Check that the hose stays round, with no kink between the filter and the table. Give each end a gentle tug to check that the clamps hold.

### Surface the wasteboard

1. With the spindle off, fit your surfacing bit. Clear the chips from the vacuum grid board, lay the MDF wasteboard flat over the grid and open the gate valve so both halves of the table have suction.

2. Connect the Hurricane to its matching power supply. Turn on **Primary**. Once you hear it running, turn on **Secondary**. Keep both on while you cut.

    <!-- Photo for Marketing: Reuse the Hurricane control-panel photo planned for the guidelines. Frame both switch labels in one close-up. -->
    <!-- ![Primary and Secondary switches on the Hurricane control panel.](/_images/_addons/addons_am/vactable/addons_vactable-guidelines-pump-switches.jpg){.aligncenter .size-medium} -->

3. With the spindle stopped, try to slide the wasteboard by hand. It should stay put. If it shifts, check that the sheet covers the grid, the gate valve is open and the 2″ flex hose is secure. Check the hold again before cutting.

4. In gSender, open **Tools → Surfacing** and use millimetres. Set **Cut Depth** to **1 mm** and **Max** to **2 mm**. This removes **2 mm from one face in two passes**. Set the area to cover the wasteboard and select the front-left starting corner.

5. Set X and Y zero at the front-left corner of the wasteboard and Z zero on its top face. Preview the surfacing toolpath, then run it. When the spindle has stopped, turn off **Secondary**, then **Primary**.

6. Clear the chips from the wasteboard and grid. Flip the sheet so the freshly cut face rests on the grid and line it up in the same position. Turn on **Primary**, then **Secondary** once Primary is running. With the spindle stopped, check again that the sheet won’t slide.

7. Reset **Z zero on the new top face**. Run the same surfacing toolpath to remove **2 mm from this face**, again in two 1 mm passes. When the spindle has stopped, turn off **Secondary**, then **Primary**.

Clear the dust and look across the wasteboard. The freshly cut face should have an even texture all the way to the edges. Leave the wasteboard on the grid, ready for your first project.

<!-- Photo for Marketing: With the machine stopped, place an offcut with its factory face up beside the freshly surfaced wasteboard. Shoot close with light from the side so the smooth factory skin and exposed MDF fibres are easy to compare. -->
<!-- ![Smooth factory MDF on an offcut beside the exposed fibres of the surfaced wasteboard.](/_images/_addons/addons_am/vactable/addons_vactable-wasteboard-surface-comparison.jpg){.aligncenter .size-medium} -->

<!-- Engineering review: Verify 1 mm per pass and 2 mm per face with the production MDF and surfacing bit during the shop run. The archived Resources notes give 2–3 mm for surfacing, and the AltMill 4×8 guide specifies at most 1 mm per pass. -->

**Joinery setup.** If your table is set up for joinery, follow the [AltMill 4×8 table setup guide](https://resources.sienci.com/view/am4x8-table-setup/) to return it to the [default layout](https://resources.sienci.com/view/am4x8-joinery-configuration/) before installing the vacuum table.
