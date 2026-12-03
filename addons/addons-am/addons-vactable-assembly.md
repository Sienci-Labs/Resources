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

# Sienci Labs Vacuum System Installation Instructions

## Before you begin

You’ll need:

- 4mm hex key
- A spindle (and collet) compatible with ⅜” tooling
- 1 sheet of ¾” MDF
- 1 sheet of ½” or ¾” MDF
- 1 sheet of thin melamine coated hardboard (0.1-0.25” thickness) - or a 50/50 mixture of wood glue and water
- A flathead screwdriver

It is possible to install the plumbing system so that the valve and pump are located on the left side of your machine, but it is most convenient for installation to have these installed on the right side. If you’d like to flip the installation, simply mirror the steps, and flip the mounting bracket for the valve as described in step 3.

It’s recommended that you have another person helping with the installation, particularly due to the weight of the pump itself, but it is possible to assemble this system by yourself.

<!-- Editorial review: L5-30R is rated for 125 V. Verify the shipped pump nameplate and plug before publishing this source specification. -->

For electrical connection, the pump will require a NEMA L5-30 receptacle with 220-240VAC power. If necessary, consult a qualified electrician for guidance on using this device.

We’ll first start by removing your existing wasteboard/MDF table setup. This will be replaced by the Vacuum Table’s plenum and plumbing setup.

## Step 1

If your machine is currently set up in ‘default’ configuration, proceed directly to step 2.

If your machine is set up in ‘joinery’ configuration, you’ll need to reconfigure the front of your machine to the ‘default’ setup for use with the Vacuum table. To do so, you’ll need to do the following:

1. Jog your spindle/gantry to the rear of the machine
2. Unscrew the lower leg support extrusions from the front half of the table, set these aside
3. Remove the front table legs from the connection to the table frame. For the left leg, you can leave the wiring and electronics connected, but take care to make sure the leg is rested securely. The drag chain carrier should secure this in place.
4. Undo the 3 crossbeam screws on each side securing the 1st (front) crossbeam to the table frame. If the crossbeam is stuck, you may need to loosen the crossbeam screws of the 2nd, 3rd crossbeams on the left or right side of the table frame.
5. Reinstall the front crossbeam into the table frame using the 3 crossbeam screws on each side.
6. Reinstall the table legs at the new forward position
7. Remove the 2nd set of table legs, and shift the position of these forwards, mounting the flange from the side of the crossbeam closest to the front of the table instead of the rear.
8. Reinstall the lower leg support extrusions into the front half of the table.

## Step 2

Install MDF sheet with 3D printed guides, place melamine sheet underneath, or coat bottom of MDF with 50/50 wood glue and water mix to seal.

Screw this down with the provided ½” #8 wood screws.

![Alignment guide against the machine rail and MDF corner](/_images/_addons/addons_am/vactable/addons_vactable-mdf-corner-guide-install.jpg){.aligncenter .size-medium}

![MDF and backing sheet aligned with the AltMill frame](/_images/_addons/addons_am/vactable/addons_vactable-mdf-sheet-install.jpg){.aligncenter .size-medium}

![Top view of the MDF corners and alignment guides](/_images/_addons/addons_am/vactable/addons_vactable-mdf-corner-guides-top-view.jpg){.aligncenter .size-medium}

## Step 3

Cut the provided gcode to create the plenum. Use the provided ⅜” end mill. This process will take about 45 mins to complete.

Use the default file if your machine uses the ‘default’ setup, or ‘joinery’ variant if your machine is assembled in joinery configuration. The difference of these setups is explained here: <https://resources.sienci.com/view/am4x8-joinery-configuration/>

![MDF sheet before and after machining the plenum grid](/_images/_addons/addons_am/vactable/addons_vactable-plenum-before-and-after-machining.jpg){.aligncenter .size-medium}

# Table Plumbing Assembly

![Vacuum plumbing beneath the plenum](/_images/_addons/addons_am/vactable/addons_vactable-plumbing-under-table-overview.jpg){.aligncenter .size-medium}

![Parts needed for the table plumbing assembly](/_images/_addons/addons_am/vactable/addons_vactable-plumbing-parts-needed.jpg){.aligncenter .size-wide}

## Step 4

Install the valve via the mounting plate using 2x M5x14 screws and 2x 30S M5 T-nuts.

Flip the mounting plate 180 degrees if installing on LH side of the machine so that valve handle faces outwards.

![Parts needed for the gate valve and mounting bracket](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-parts-needed.jpg){.aligncenter .size-wide}

![Exploded gate valve showing flanges, gaskets and mounting plate](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-exploded-view.jpg){.aligncenter .size-medium}

![Assembled gate valve and mounting plate](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-assembled.jpg){.aligncenter .size-medium}

![Gate-valve mounting hardware and side view of the plate](/_images/_addons/addons_am/vactable/addons_vactable-gate-valve-mounting-hardware.jpg){.aligncenter .size-medium}

## Step 4

Install the rear plenum assembly and secure it using the inlet flanges. Hand tighten each loosely.

![Rear plenum pipe and inlet flange installation](/_images/_addons/addons_am/vactable/addons_vactable-rear-plenum-install.jpg){.aligncenter .size-medium}

Once both are installed, use the provided inlet flange tool and a ⅜” socket wrench to tighten them snug.

![Socket wrench and flange tool tightening a plenum inlet](/_images/_addons/addons_am/vactable/addons_vactable-inlet-flange-socket-wrench.jpg){.aligncenter .size-medium}

## Step 5

![Tube installation at the gate valve beneath the table](/_images/_addons/addons_am/vactable/addons_vactable-gate-tube-install.jpg){.aligncenter .size-medium}

![Installed tube between the gate valve and the rear plumbing](/_images/_addons/addons_am/vactable/addons_vactable-gate-tube-installed.jpg){.aligncenter .size-medium}

## Step 6

![Tee tube aligned with the rear plumbing beneath the table](/_images/_addons/addons_am/vactable/addons_vactable-tee-tube-install.jpg){.aligncenter .size-medium}

![Front plenum assembly approaching the tee connection](/_images/_addons/addons_am/vactable/addons_vactable-front-plenum-install.jpg){.aligncenter .size-medium}

![Front plenum assembly rotating up into position](/_images/_addons/addons_am/vactable/addons_vactable-front-plenum-rotate.jpg){.aligncenter .size-medium}

![Inlet flanges positioned over the front plenum openings](/_images/_addons/addons_am/vactable/addons_vactable-front-inlet-flanges-install.jpg){.aligncenter .size-medium}

![Socket wrench and flange tool tightening a plenum inlet](/_images/_addons/addons_am/vactable/addons_vactable-inlet-flange-socket-wrench.jpg){.aligncenter .size-medium}

# Vacuum Pump Assembly

![Pump, filter and connection beneath the AltMill](/_images/_addons/addons_am/vactable/addons_vactable-pump-and-filter-overview.jpg){.aligncenter .size-medium}

![Parts needed for the vacuum pump and filter assembly](/_images/_addons/addons_am/vactable/addons_vactable-pump-and-filter-parts-needed.jpg){.aligncenter .size-wide}

## Step 8

Prepare the vacuum pump by attaching the filter and provided fittings as shown.

![Filter and fittings aligned with the vacuum pump inlet](/_images/_addons/addons_am/vactable/addons_vactable-pump-filter-install.jpg){.aligncenter .size-medium}

## Step 9

![Flexible hose connecting the filter to the table plumbing](/_images/_addons/addons_am/vactable/addons_vactable-filter-flex-hose-install.jpg){.aligncenter .size-medium}

## Step 10

Place a ½” or ¾” MDF sheet onto the plenum, turn on the vacuum, and surface the top side. Next, flip this sheet and surface the opposite side. This ensures the top bleeder sheet is porous to allow for adequate air flow and suction.
