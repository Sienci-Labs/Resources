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

# Prep for your AltMill: Vacuum Table Guidelines

So you’re considering a vacuum table for your AltMill 4x8... now what? Vacuum workholding is a massive productivity booster, but understanding the physics and limitations of your system is critical to ensuring your material stays exactly where it should.

![AltMill 4×8 with the vacuum plenum and pump installed](/_images/_addons/addons_am/vactable/addons_vactable-complete-table-overview.jpg){.aligncenter .size-medium}

Before you dive in, here are the core guidelines, limitations, and best practices you need to know:

### 🪚 The Ideal Use Case: Sheet Goods vs. Small Projects

- **Designed for sheets:** The AltMill 4x8 vacuum table utilizes a high-flow style vacuum pump. This style of pump is explicitly designed for sheet goods. Sheet goods are compliant and generally flat, allowing for self-sealing between surfaces. Workholding here relies on medium-low pressure, a super high-flow pump, and allowing for a large amount of leakage. This means you can cut through material without worrying about part hold down strength, and simply replace your bleeder-board/wasteboard as needed.
- **Not for traditional woodworking:** A high-flow pump is a very poor choice for traditional woodworking projects like cutting boards, slabs, catch trays, or guitars. If you are working with small, rigid parts, a high-flow style  vacuum table is likely not the right workholding solution.

### 📐 Part Size and Aspect Ratio

- **Minimum part size:** As a general rule, we recommend a minimum part surface area of 12"x12" (144 square inches) to achieve adequate holding force (around 100N).
- **Minimum stock size:** In general, the vacuum table works best with projects using a minimum starting stock size of 24”x24”. More surface area for your starting stock allows smaller parts to remain held down more securely once cut out.
- **Part aspect ratio matters:** Narrow, skinny parts suffer greatly when it comes to vacuum hold-down, even if they have a large total surface area. For example, a 2” x 100” piece of material has the same surface area as a 10" x 20" piece, but the skinny 2" piece will have significantly less holding force to resist the cutting loads acting perpendicular to its length.

### 🧅 Best Practices and Holding Small Parts

- **Onion skinning:** When cutting parts smaller than 16”x16” or narrower than 12” in any dimension it is recommended to use an ‘onion skin’. An onion skin is simply a small amount of material left at the bottom of a cutout pass, that prevents leakage from the end mill cutting through the bottom of the part. For a ¾” thick material, you might leave 0.010” of material at the bottom for your first cutting pass, then come around with a second pass to cut out the part fully.
- **Placement of small or narrow parts:** avoid placing them right at the edge of the table, since there can be a bit less suction in these areas once cut through, causing less hold down force on smaller parts more susceptible to slip.

### 🪵 Material Type, Grain and Table Cleanliness

- **Some materials hold better than others:** exercise caution when cutting materials that are highly porous, have a slippery (such as waxed) surface, have an uneven surface (like knots), or are very warped. Materials that hold well are plastics, MDF/HDF, particle board, and grade A, B plywood.
- **Orienting the grain:** The direction of your wood grain can play a  role in suction loss. Having the grain oriented with the length of the part helps reduce total suction loss, as there is less area for the open end of the grain to leak. This orientation can also resist perpendicular cutting forces better.
- **Watch out for burrs and debris on your material:** This is especially true for smaller parts, where a slight lift due to a burr or chip breaks the vacuum seal completely.
- **Keep your table clear:** After any job, wipe the table clean, and try to scrape off any MDF burrs - even aside from vacuum workholding, it’ll help ensure your material height is consistent when you cut it next. If you’re only cutting large parts like cabinet doors, this is less of a concern, but still good practice.

### 🏎️ Speeds, Feeds, and Cutting Forces

- **Slow it down for small parts:** When cutting smaller parts with less surface area, try to avoid cutting aggressively, or leave an ‘onion skin’ during aggressive cutting, then finish cutting out the part with a slower final pass to ensure the part does not slip.
- Ensure your parts have enough surface area to resist these higher lateral forces if you plan on pushing the spindle to its limits at high speeds. If you plan to use a spindle at full load, a 2.2kw spindle when fully utilized may require a part sized 125 in^3 minimum, and a 4.5kw spindle may require 255 in^3.
- **The Danger of "Lifting":** Vacuum tables are excellent at resisting lateral (side-to-side) forces through friction, but they are incredibly weak against axial (lifting) forces. Even a tiny upward force at the edge or corner of a sheet can break the vacuum seal entirely and cause the part to instantly pop off the table. Compression and downcut bits apply neutral or downwards forces, but be careful if cutting very aggressively using an upcut end mill.
