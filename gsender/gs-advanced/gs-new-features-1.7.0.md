---
title: New Features
menu_order: 1
post_status: draft
post_excerpt: See what the newest features to have made it out of our Edge development cycle are, and how to use them.
post_date: 2026-05-13 09:30:00
taxonomy:
    knowledgebase_cat: gs-advanced
    knowledgebase_tag:
        - gsender
custom_fields:
    KBName: gSender
    basepress_post_icon: bp-caret-right
skip_file: no
featured_image: 
---

## What's new in gSender 1.7.0?

| I want to… | Where to go |
| --- | --- |
| Run separate files for roughing, detailing and cutting out a part | Load them together in **Carve** to open **Job Queue**. |
| See which move a line of code makes | Open **G-code Stepper** in the file information area. |
| Check the size and placement of a job | In **Config**, show the machine bed and job dimensions. |
| Find the middle of my material | Enter a calculation in **Go To Location**. |
| Use a touchscreen | Turn on **Pendant view** in **Config**. |
| Keep a tool handy | Select its star in **Tools** to move it to the top of the page. |

These features require gSender 1.7.0 or later.

## Plugins

Plugins add tools to gSender. To try one, open **Tools** and look for **Basic CAM**, the example included with gSender.

1. Open the plugin manager in **Tools** and select the plugin folder or ZIP you downloaded from a source you trust.
2. Review the permissions. If a plugin with the same name is installed, check whether you're replacing it or going back to an older version.
3. Finish the installation and restart gSender when prompted, or choose to restart later. Look for the new plugin under **Tools** after restarting.

You can check permissions or uninstall a plugin from its card. To change where plugins are installed, choose a different plugin directory in **Config**.

![Plugin installation and permissions in gSender](https://forum.sienci.com/uploads/default/original/2X/0/07311e815aa39114e3b4c3bdec6949e2a68405da.png){.aligncenter .size-full}

Plugins can also add controls to **Carve**. If you're building one, the [plugin developer guide](https://github.com/Sienci-Labs/gsender/wiki/gSender-Plugins-%E2%80%90-Getting-Started) covers getting started. The SDK lets plugins read controller replies, listen for events, save preferences, switch screens and open a file save dialog.

### Reading a controller setting in a macro

Use `settings.$10` to read the controller's stored value for `$10`. Replace the number with the setting you need. Reading the value leaves the setting unchanged.

Interested in making your own? Start with the [gSender plugin guide](https://github.com/Sienci-Labs/gsender/wiki/gSender-Plugins-%E2%80%90-Getting-Started).

## G-code Editor

https://www.youtube.com/watch?v=iXMwxNussZ4

gSender now includes a built-in G-code editor, allowing you to inspect and make quick edits to your file directly inside the application without needing to open external software.

The editor includes:

- Syntax highlighting for easier readability
- Search functionality for quickly locating commands or values
- Quick navigation to specific lines or terms
- Basic editing and saving capabilities

Once a file is loaded, you will be able to turn the editor on with a toggle.

![](/_images/_gsender/_features/gs_fe_gcode-editor.jpg){.aligncenter .size-medium}

### Jump to a line

If **Report Bad Line** flags a problem, note the line number. Open **Jump to Line** in the G-code Editor and enter that number to inspect the command. To preview the movement around it, open the **G-code Stepper** from the file information area.

### Search

Have a specific line of g-code you are hunting or simply want to step through all of your T-commands? Use the search feature to enter your text and this function will find exactly what you are looking for.

![](/_images/_gsender/_features/gs_fe_gcode-editor-find.jpg){.aligncenter .size-medium}

### Copy/Paste/Delete/Refresh

To assist in editing, you can select & copy large chunks of code. Delete some lines if you want, then use the refresh button to bring all of your changes back. Just be careful, if you save your changes, you won't be able to revert/refresh any changes.

![](/_images/_gsender/_features/gs_fe_gcode-select.gif){.aligncenter .size-full}

### Running a job

During a running job, the editor also acts as a live progress indicator by highlighting the lines currently being processed. This makes it much easier to follow along with complex jobs or troubleshoot unexpected machine behaviour.

This feature is especially useful for:

- Verifying post-processor output
- Making quick feedrate or spindle adjustments
- Checking tool change commands
- Troubleshooting problematic sections of code
- Reviewing comments and job structure before running

![](/_images/_gsender/_features/gs_fe_gcode-editor-running.jpg){.aligncenter .size-medium}

## EEPROM Editor

https://www.youtube.com/watch?v=m-7IfnUux4c

The new EEPROM editor gives advanced users direct access to controller configuration values from inside gSender.

This tool replaces the older legacy firmware tool and provides a cleaner, more searchable interface for managing controller settings.

With the EEPROM editor you can:

- View EEPROM values directly from the controller
- Modify configuration parameters & view what's been modified already
- Search for specific settings quickly
- Access controller configuration from the Config section of gSender

This is particularly useful for users working with grblHAL controllers who need deeper access to machine configuration and tuning.

Because EEPROM values directly affect machine behaviour, only experienced users should modify settings unless following official documentation or support instructions. To find them, navigate to your Config tab, then click on the **EEPROM tab**, to the right of the All Config header.

![](/_images/_gsender/_features/gs_fe_eeprom-settings.jpg){.aligncenter .size-medium}

### EEPROM vs gSender Settings

Although both can be found under the Config tab, EEPROM values and gSender settings serve very different purposes.

**EEPROM values** are stored on your CNC controller (SLB or SLB-EXT). These settings define how your machine physically operates, including values like motor calibration, acceleration, homing behaviour, travel limits, and limit switch configuration. Because they're stored on the controller itself, they remain the same even if you connect using a different computer or CNC sender.

**gSender settings** are stored on your computer. These control how the gSender application behaves, including things like your interface preferences, macros, display options, maintenance reminders, and other application-specific settings. Changing computers or reinstalling gSender will not change your controller's EEPROM values.

A simple way to remember the difference is:

EEPROM = Machine Settings (stored on the controller)
gSender = Application Settings (stored on your computer)

Think of it like a printer. The printer has its own built-in settings that determine how it functions, while the print application on your computer has its own preferences for how you interact with it. The two work together, but changing one doesn't necessarily affect the other.

> Tip: If a setting changes how the CNC machine moves, homes, or behaves, it's probably an EEPROM setting. If it changes how gSender looks or works, it's probably a gSender setting.

## SD Card

https://www.youtube.com/watch?v=g5-TrX1Hvas

gSender now includes expanded SD card file management support for **grblHAL-based controllers**.

This allows gSender to interact directly with files stored on the controller’s SD card. Cards must be 32 GB or smaller in size, and utilize the FAT 32 file structure format.

Users can now:

- View files stored on the SD card
- Upload files directly from gSender
- Run jobs directly from the controller
- Delete files from the SD card

Files can be uploaded using drag-and-drop or through standard file selection, making it much easier to transfer jobs to the machine.

When running jobs directly from the SD card, gSender still provides live progress feedback similar to normal streaming operations.

Running jobs from the controller’s SD card can help reduce communication interruptions and improve reliability for larger or longer-running jobs. You can find this feature under the tools tab, SD Card Manager.

![](/_images/_gsender/_features/gs_fe_tool-manager.jpg){.aligncenter .size-medium}

In the gif below, we load up a g-code file and run it, from the SD Card manager!

Note: To stop the job you will need to hit the stop in the DRO, not the workflow control stop. This is a macro running g-code handled by the firmware, not gSender itself.

![](/_images/_gsender/_features/gs_fe_sd-card-load.gif){.aligncenter .size-full}

## Accessory Install Area

The Accessory Install Area was added to simplify setup and configuration for supported accessories such as the Sienci Automatic Tool Changer (ATC) and spindle systems.

![](/_images/_gsender/_features/gs_fe_tool-accessory-instal.jpg){.aligncenter .size-medium}

Instead of manually copying macros and configuration files, the setup tool walks users through the installation process step-by-step in a guided process.

The goal of this tool is to reduce setup complexity and minimize configuration mistakes during installation. This helps users get accessories operational faster while ensuring required files and macros are installed correctly.

![](/_images/_gsender/_features/gs_fe_tool-accessory-tools.jpg){.aligncenter .size-medium}

### AutoSpin and Vacuum Table setup

Open **Tools → Accessory Installation** and choose your accessory.

- **AutoSpin** setup has moved here from Config. The wizard walks you through configuration and testing on grbl and grblHAL controllers.
- **Vacuum Table** helps you prepare the mounting holes and vacuum grid. Check whether you're using the standard or joinery setup before choosing the toolpath.

### Automatic tool changers

When you set up a surfacing job with an ATC, select the tool you want to use. If gSender flags a tool number, check it against the range your controller's tool table supports.

If gSender reports a setup mismatch, check the ATC installation guide. With ATC enabled, gSender checks for passthrough and the **Ignore** tool change strategy. It also warns you if the first tool requested by a job is already loaded but hasn't been probed. Resolve the warning before starting.

## Tool Timelines

Tool Timelines provide a visual overview of tool changes throughout a job, if you've loaded up a file with multiple toolpaths in one g-code file.

As a file runs, gSender displays:

- When tool changes occur based on how many lines each tool is doing
- Which tool is currently active
- The order of tool usage throughout the program

This makes it significantly easier to understand and monitor multi-tool jobs.

![](/_images/_gsender/_features/gs_fe_tool-timeline.jpg){.aligncenter .size-medium}

Tool Timelines also integrate with gSender’s updated visualization system, where different tools can be represented using separate colours in the visualizer.

Benefits include:

- Easier tracking of multi-tool operations
- Faster troubleshooting of CAM output
- Better visibility into job progress
- Improved ATC workflow monitoring

Tool Timelines are useful even for manual tool changes, helping users anticipate upcoming operations before they occur.

## Extras

### Machine Info

You can now view your firmware version, simply by clicking on your **Machine Info** icon. You can also see your current tool and if the ATC is enabled and setup, you will have a toggle to turn the **Keep out** zone on/off, just in case you get stuck.

![](/_images/_gsender/_features/gs_fe_machine-info.jpg){.aligncenter .size-medium}

### Safe Height

We've updated how the GoTo safe height works. If your machine has been homed using limit switches, the safe height is calculated from the machine’s maximum Z height, so the spindle will move to max height minus the entered safe height value. If the machine has not been homed, the Z-axis will simply move upward by the safe height distance you entered.

### Accessibility

You can now adjust gSender’s display scale independently of your operating system’s DPI settings, allowing you to choose the interface size that works best for your setup and visibility preferences.

### Maintenance Reset

You can also now reset all of your maintenance reminders at one time, with the all powerful **Reset All** button.

![](/_images/_gsender/_features/gs_fe_maintenance-reset.jpg){.aligncenter .size-medium}

### Outline Speed

You can now set the style and speed of your job outlines. Choose between detailed (most accurate), square (simple bounding box) and rapidless square (same as square, but no rapid/G0 moves)

When setting speed feed rate, know that lower values offer more controlled movements. Setting a value of 0 will disable this feature, and run at max speed.

![](/_images/_gsender/_features/gs_fe_outline-speed.jpg){.aligncenter .size-medium}
