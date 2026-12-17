---
title: Using gSender
menu_order: 3
post_status: draft
post_excerpt: Understand the basics of how to use gSender, including connecting, jogging, zeroing and gotos, probing, and running jobs.
post_date: 2021-07-01 14:56:00
taxonomy:
    knowledgebase_cat: gdocs
    knowledgebase_tag:
        - gsender
custom_fields:
    KBName: gSender
    basepress_post_icon: bp-caret-right
skip_file: no
featured_image: _images/_gsender/_using/gs_us_idleconnected.jpg
---

## Starting Up

When you double click the gSender icon to open up the program, it can take several extra seconds to load if you have Microsoft real time virus protection on your computer. This scan delay should only happen the first time you turn on your computer.

![](/_images/_gsender/_using/gs_us_notconnected.jpg){.aligncenter .size-medium}

Connect to your CNC machine by hovering over the **Connect to CNC** button at the top left corner of the screen and clicking the first option (*note that it's recommended to connect this way on your first setup even if you're [planning to use Ethernet in the long-run](https://resources.sienci.com/view/gs-additional-features/#ethernet-connection)*).

![](/_images/_gsender/_using/gs_us_connectcnc.jpg){.aligncenter .size-full}

After a moment you should see the plug icon turn green with a checkmark, the status bar at the top, middle change from **Disconnected** to **Idle**, and all the controls in the app become coloured indicating that they're ready to be used.

![](/_images/_gsender/_using/gs_us_idleconnected.jpg){.aligncenter .size-full}

If you don't see all these changes happen, we'd recommend you check a couple things then retry:

1. You have a secure connection between your machine's control board and computer.
1. Click the 'Connect' button again to Disconnect, then hover over it to check if there are any other options listed that you can try. For some CNCs you might have to check the 'Unrecognized Ports' dropdown then <a href="https://resources.sienci.com/view/gs-feedback/#port-not-found" target="_blank" rel="noopener">help us update our list of recognized CNCs</a>.
1. Ensure that any other programs that could be talking to your CNC are closed (ex. Easel, UGS, Arduino IDE).
1. Update gSender's **Baud Rate** in Config ➜ Basics since your board might not use the typical 115200. Check the specs with your manufacturer.
1. Arduino is securely attached to the LongBoard. (Not applicable for the SLB)
1. If it's connecting but behaving oddly, gSender's automatic firmware detection might've failed. In this case ensure you set your board's correct firmware as *grbl* or *grblHAL* under Config ➜ Basics ➜ Firmware fallback.

### Ethernet Connection

https://youtu.be/FASFgRNxas0

An Ethernet setup is a bit more involved than using USB, but if you're looking to switch over due to its [inherent reliabilities that will always make it more robust](https://youtu.be/LOIVrVVYBfA), you'll need to make sure you have an Ethernet cable on hand and that your device has a free Ethernet port. You'll also want to double-check since some Ethernet-driven CNC control boards like the SLB aren't able to be firmware flashed over Ethernet, so you'll still need to keep a USB cable handy if you need to do any future updates or recover from a board reset.

- If your computer only has one Ethernet port and it's already used, you can try picking up a USB to Ethernet dongle or adding an additional Ethernet card. If you use the dongle, the USB side will plug into your computer, and the Ethernet side will connect an Ethernet cable that you'll run to your board.

![](/_images/_gsender/_using/gs_us_p12_usb.jpg){.aligncenter .size-full}

#### Ethernet on Windows

1. To start, connect to your CNC over USB, open the Config tab to the Ethernet section, and copy down the numbers you see for the '**IP address**' and '**Netmask**'. The defaults should be `192.168.5.1` and `255.255.255.0` respectively, with the IP mode set to `static`.
  ![](/_images/_gsender/_using/gs_us_p13_ipmmode-newu.jpg){.aligncenter .size-full}
1. Once copied down, you can unplug your USB and connect the Ethernet cable directly from your PC to your board. If you look where you plugged the Ethernet cable into the board from the outside, you should see a green light on and a flickering yellow light.
1. Now you'll need to configure the PC's Ethernet interface. Start by opening the Windows menu, searching for "network" and click '**View network connections**' to get a list of Ethernet ports.
  ![](/_images/_gsender/_using/gs_us_p14_tcp-2.jpg){.aligncenter .size-full}
1. Here you should be able to find the '**Ethernet**' listed that you just connected to your board. Even if there are multiple Ethernet options, unplugging and re-plugging the cable from the board will show which one it is. Once you know, right-click it and open its '**Properties**'.
  ![](/_images/_gsender/_using/gs_us_p14_tcp-3.jpg){.aligncenter .size-full}
1. In the Properties, find the option for '**Internet Protocol Version 4 (TCP/IPv4)**' and double-click it. Here, you'll want to:
   - Select the '**Use the following IP address**' option
   - Type into '**Subnet mask**' the 'Netmask' number you copied down
   - Type in the '**IP address**' that you copied down, just change the last number (for example, change it from `192.168.5.1` to `192.168.5.5`)
   - Click '**OK**' to save and close the options
  ![](/_images/_gsender/_using/gs_us_p15_ip-2.jpg){.aligncenter .size-full}
1. Back in gSenders Config tab ➜ Ethernet section, make sure the IP address for gSender matches the IP address from the firmware.
  ![](/_images/_gsender/_using/gs_us_p16_eeprom-newu.jpg){.aligncenter .size-medium}
1. Now click on Connect to CNC, choose the Ethernet Port option and you should see it connect successfully :)
  ![](/_images/_gsender/_using/gs_us_p17_connected-newu.jpg){.aligncenter .size-medium}
1. If you have a problem connecting with Ethernet, go back over the setup steps. You can also reconnect over USB to double-check your boards Ethernet settings.

#### Ethernet on Mac

To set up an Ethernet connection from a Mac, you'll follow a lot of the same steps as for [Ethernet on Windows](#ethernet-on-windows) but after doing **Step 2**:

1. On your Mac, click the Apple menu ➜ System Settings ➜ then click '🌐 Network' in the sidebar (you may need to scroll down).
1. Click Ethernet service ➜ 'Details...'. Note: if your Mac doesn't have a built-in Ethernet port and you're using an adapter, look for a service that contains the name of the adapter manufacturer or the type of adapter. For example, the service might be named [manufacturer name] USB-C LAN, or just contain the model number of the adapter.
1. Click TCP/IP in the sidebar ➜ then for 'Configure IPv4' choose 'Manually' so you can enter the specific IP address and subnet mask. You want the subnet mask to be the same value from the EEPROM 'Netmask'. The IP address should have a different last digit on the same mask - so if the board is device 1 (192.168.5.1), you could call your PC device 5 (192.168.5.5). Click "OK" to save and close the options.
![](/_images/_gsender/_using/gs_us_p15-ip_mac.jpg){.aligncenter .size-full}
1. Resume following the Windows instructions at Step 6 to finish the process.

## Jogging and Presets

You can move the machine manually by using the **Jog Control**, through the arrow buttons. To move the Z axis up and down, use the Z+ or Z- buttons to the right of the control dial.

Below the control dial, you can change the **XY value** and **Z value** to adjust the distance you travel per click. You can also change **Speed**, which determines how fast the machine will move when jogging. That value is reflected in the 'at' box.

![](/_images/_gsender/_using/gs_us_jog.jpg){.aligncenter .size-full}

The *Rapid*, *Normal*, and *Precise* buttons are preset values that will allow you to toggle to different distance and speed values quickly. We use rapid to get around quickly on large jobs, and precise if we are trying to set zero with the paper method for example.

### Custom jog preset

If **Normal** is too fast for lining up your bit but **Precise** is too slow, select **Custom** in the jog controls. Set the jog values you want to use so you can keep the other three presets as they are.

## Set Zero and Go tos

https://www.youtube.com/watch?v=d9ihlx54ouc

Each g-code file or project will have a starting position that all other movements are referenced off of. This is called the **Workpiece zero**. There are two ways to manually set your zero on gSender, and a couple automatic options that we cover in [Probing](#probing):

1. Zero each axis one at a time using 'X0', 'Y0', and 'Z0' buttons
1. Set them all at the same time with the larger Zero button

![](/_images/_gsender/_using/gs_us_setzero.jpg){.aligncenter .size-full}

The large blue numbers tell you the current position of your machine. Once you set the zero of each axis, they will all read 0.00.

You can reset your zeros anytime when the machine is not actively running a job. The machine will remember your zero in most cases unless you forcibly move it by hand, but even then CNCs with homing can re-home and still return to the zero point.

![](/_images/_gsender/_using/gs_us_dro_allzeroes.jpg){.aligncenter .size-full}

Now that we've covered how to manually move, here are two ways to automatically move, or as we call it, **Go to**:

- Return to each axis Zero, one at a time using the blue 'X', 'Y', and 'Z' buttons
- Return to X and Y Zero at the same time with the blue 'XY' button

*Note - 'Go to XY' **will not** move the z-axis to its zero.*

![](/_images/_gsender/_using/gs_us_goto.jpg){.aligncenter .size-medium}

*Note: if you've set up "Safe Height" in gSender (Config ➜ Basics ➜ Safe Height), then the Z-axis will move up by that distance before moving the X or Y to make sure your machine doesn't run into clamps or other materials.*

There is one more way to move automatically, but it isn't used to bring you back to 0.00. It's called **Go to Location**.

If you want to go somewhere quickly without manually jogging there, click the 'Paper Airplane' button and you'll see a popup asking you where you want to go. Before you click "Go!" you can either:

- Set the toggle to "ABS" then type a specific location you  want to go, for example X100 Y150 (an absolute/fixed location)
- Set the toggle to "INC" then type the amount you want to move from where your CNC currently is, for example 5 in X and 10 in Y (an incremental/relative movement)

![](/_images/_gsender/_using/gs_us_goto-location.jpg){.aligncenter .size-medium}

You can also enter coordinates directly by clicking the blue text. It'll turn into a white box where you can type any number, then hit the 'enter' key to confirm it. For instance you could set your Z-axis to 0.1mm instead of 0 if you're using the paper method and you want to account for the paper thickness. You could also type "-10" for X if you want to set your zero 10mm to the right without having to jog there and click 'X0' (since if 'zero' is 10mm to the right, then your current location would be 0 - 10 = -10mm).

![](/_images/_gsender/_using/gs_us_dro_zeroboxmanual.jpg){.aligncenter .size-medium}

### Doing the math in gSender

You can enter a calculation wherever you would normally type a coordinate in the digital readout (DRO) or **Go To Location**. The text turns **bold orange** while you're entering a calculation.

**To find the centre of a board**, suppose your board is 600 mm wide along X and you've set X zero at its left edge.

1. With gSender in millimetres, open **Go To Location** and select **ABS**. In **INC**, the same value would move you that distance from your current position.
2. Enter `=600/2` in the X field. Click outside the field to see **300**. The machine hasn't moved.
3. Check all axis values and make sure the tool can clear your material and clamps along the entire path. Select **Go!** only when you're ready to move.

**To change a coordinate in the DRO**, click its value. Type `=` to start a new calculation, or add an operator after the current value. For example, adding `+10` after `165.59` gives `175.59`. Press **Enter** to set the displayed coordinate. This changes your work zero.

![Calculation in a gSender position field](https://sienci.com/wp-content/uploads/2026/12/dro_math.png){.aligncenter .size-full}

Press **Escape** in either field to cancel. In the DRO, clicking outside the field also cancels your edit. In **Go To Location**, clicking outside keeps the calculated destination ready for **Go!**.

- To convert 2 inches to millimetres, enter `=2*25.4` for a result of **50.8**. The calculation doesn't switch gSender's units.
- Use `*`, `x` or `×` to multiply and `/` or `÷` to divide. You can also use brackets, negative numbers and powers (`^`). gSender rounds the result to the precision shown.
- With a plain number in the field, use the up and down arrow keys or the mouse wheel to change it by one unit at a time.

### More workspaces

On supported grblHAL controllers, **G59.1**, **G59.2** and **G59.3** appear in the workspace dropdown and the preview. **Start From Line** also recognizes these offsets. Before resuming, check that the selected workspace matches the one in your file.

![](/_images/_gsender/_using/gs_us_outline.jpg){.aligncenter .size-medium}

### Checking a toolpath line by line

Open the **G-code Stepper** in the file information area to preview a job without moving your CNC.

![G-code Stepper with the toolpath and playback controls](https://forum.sienci.com/uploads/default/original/2X/9/93f5abbbe34839d6a49f7478e48032f938f0ec44.png){.aligncenter .size-wide}

1. Play the simulation at the default 10× speed for a quick overview, or drag the timeline to the part you want to check.
2. Step through individual lines. Watch the X, Y, Z and A values and look for highlighted changes to active settings, such as the units or positioning mode.
3. For a file with several tools, jump to the tool you want to inspect. Hide the other toolpaths or grey out completed moves to make the next pass easier to see.

Hiding a toolpath only changes the preview. It still runs when you start the job.

### Checking a soft limit warning

A red job outline means part of the toolpath extends beyond the machine's configured travel. The warning tells you which direction and by how much. If an alarm is active, deal with it first. The soft limit warning is hidden while the alarm is on screen.

![Red job outline and soft limit warning showing where the job exceeds machine travel](https://sienci.com/wp-content/uploads/2026/12/soft_limits-1024x604.png){.aligncenter .size-wide}

Check the material position and project zero against the origin you chose in CAM. After correcting the setup, check the preview again before starting.

### Running separate files as one job

If your CAM software exports one file per bit, **Job Queue** lets you run them in order. You can use gSender's tool change prompts without combining the files or adding `M6` commands.

1. Choose **Load File** and select the files together, or drop in a ZIP containing your toolpaths. The file picker opens in the last folder you used.
2. Drag the files into cutting order. For example, rough out a pocket first, carve the details next and cut the outside profile last.

![Individual toolpath files in the Job Queue](https://sienci.com/wp-content/uploads/2026/12/job_queue_list.png){.aligncenter .size-full}

Use the tool timeline to jump to each file and check its position in the preview. You can hide the other paths to inspect a single pass. **Hidden paths still run.**

![Loaded Job Queue with individual files on the tool timeline](https://sienci.com/wp-content/uploads/2026/12/job_queue_loaded-1024x432.png){.aligncenter .size-wide}

**Before each file starts**, follow the prompts to check the bit, set Z and confirm that X and Y still match the project zero. If the correct bit is already installed for the first file, you can skip that first bit change.

By default, you set Z manually or with a probe. If you have a fixed Tool Length Sensor (TLS), gSender follows the tool change strategy you selected for the wizard.

**Unloading the job clears the entire queue.**

## Running Jobs

Once your machine is ready with your ***router and vacuum on***, press **Start** to begin your cut. Use **Pause** to put a running job on hold. While the controller is already on hold, **Pause** is disabled. If you press **Pause**, you can resume the job from where you left off. Otherwise, **Stop** will cancel your job completely.

![](/_images/_gsender/_using/gs_us_start.jpg){.aligncenter .size-medium}

Hitting the pause button will pause the movement immediately, even if gSender has plans to move in the buffer (memory). If you are using a macro or Program Events like program pause, this will pause movement more slowly, as the planned moves in the buffer will finish before actually pausing. This is something that can't be avoided on the firmware side and this is a compromise to be able to execute code at all.

In the default visualizer you'll see that cutting movements that plan to be made are coloured blue, then when the job is running the current movements show as yellow and past movements are grey.

![](/_images/_gsender/_using/gs_us_runningjob.gif){.aligncenter .size-full}

At the bottom of the visualizer, an animated progress bar shows you several details about the job you are running, like completion %, estimated time remaining, g-code line counter, and a running timer for how long you have been cutting.

Additionally, you can **override the feed rate** and spindle speed of the program while the job is running if you're finding the speeds you set in your file were too slow/fast. Do this by moving then letting go of the slider, pressing the '+' and '-' buttons for smaller adjustment, or clicking the rotated arrow to reset back to the default value. You can also do this before starting the job if you already know you'll need to make tweaks.

![](/_images/_gsender/_using/gs_us_runningfeedbar.gif){.aligncenter .size-full}

Now you're off and cutting, what a thrill! While your job is running keep an eye and ear out for anything you don't expect. You can always use the job control buttons during operation to change speeds, pause, resume, or stop cutting altogether.

## **Job Loss Recovery**

Also called "Start from Line", this feature can recover a carve you were working on that:

1. You had to manually stop part-way through
1. Was disrupted by a power loss, USB disconnect, mechanical malfunction, or other failure so you need to resume from where it failed
1. Was really long, so you want to resume carving after [pausing it for the night](#pause-cutting-mid-job)
1. You only wanted to run part of the job anyway

It does this by looking through the whole g-code file up to where you want to resume running to see all the movements up to that point, what accessories were turned on, the power of a spindle or laser, and runs any automatic commands you've set up in gSender. This way you can be confident in returning to your projects, even when something has gone awry.

### Steps to Resume Cutting

1. Make sure to have the g-code file loaded that got interrupted (or that you want to start carving part-way through).
1. If you think your machine lost its location:
   - Re-home the machine (it should remember the zero location of the project if nothing else moved).
   - If you don't have limit switches, the project moved, or your original cutting bit broke, try to re-use whatever setup method you used to set your zero location originally. This could be with a touch plate, 3D probe, paper method - whatever possible to set the project back up the way it was before it failed.
1. Once everything looks set up correctly, you should be able to 'Go to' the original zero position and see that the bit is lined up correctly to the material. The location should read all zeros for each axis.
1. Raise up the Z-axis a couple millimeters for safety.
1. Click the small icon at the top right of the green 'Start Job' button to open the window.
  ![](/_images/_gsender/_using/gs_us_startfrombutton.jpg){.aligncenter .size-medium}
1. Here you'll see:
  ![](/_images/_gsender/_using/gs_us_startfromline.jpg){.aligncenter .size-medium}
   - When you **Last stopped** your file, how many **Total lines** it has, and a **Recommended start line**.
   - **Resume job at line**: once you've decided where to resume from, you can type the line number in here.
   - **Safe height**: if your CNC has extra Z movement above the failed job, you can put a larger number here to make sure that it doesn't hit clamps while moving into position to resume cutting.
1. Once everything looks good, remember to turn on anything that isn't automated like a trim router or vacuum, then click 'Start from Line' to resume cutting.

**Example**: you were present when the job failed and hit 'Stop' immediately. Nothing moved but the bit broke so you swapped it out and used a touch plate to probe Z. It says the last recorded line was 731 but to be safe you'll subtract 20 and start at 711. The job starts back up a little before the failure and you're able to resume as expected. If instead you hadn't been paying attention for several minutes then you might subtract 50-100 lines instead just to be safe.

![](/_images/_gsender/_using/gs_us_portdisconnected.jpg "Example of USB port disconnect while running a job where you'll want to check your USB cable, write down the suggested line, then use the 'Start from Line' feature as normal."){.aligncenter .size-full}

### Pause Cutting Mid-Job

1. If a carve is dragging on and you need to leave the machine for the night, first you'll want to note down the approximate g-code line number it's at. In the example below you'd note down "803 lines".
  ![](/_images/_gsender/_using/gs_us_currentline.jpg){.aligncenter .size-medium}
1. Once noted down, 'Pause', then 'Stop' the job. This allows the machine to stop more slowly instead of emergency stop.
1. Quickly turn off anything that isn't automated like a router or dust collector and jog the Z-axis up so you don't burn or mar the material. You can also try to pause strategically when the bit is moving and not cutting to avoid damaging your material.
1. At this point it's best to return the cutting tool to the project zero point if possible using the blue 'XY' button then the blue 'Z' button for the Z-axis. This will **Go to** your original zero. This way if the zero point is lost when you resume cutting later, then you can just manually set your zero knowing you're still at the zero location.
1. If you're concerned your machine might drift over time for example if you're using a heavy spindle, then another option is to place a block of wood under your cutting tool and jog down to it using the paper method. Once the bit is touching, you can note down the location where you left the machine, then when you resume you can type that location back in (see the end of [Set Zero and Go tos](#set-zero-and-go-tos)).

## Safety

gSender is set up to do many things by default to help keep you aware about things going on with your machine. Though we can't guarantee it can handle everything, you can access many safety items in one place. This includes:

![](/_images/_gsender/_using/gs_us_safetybasics1.jpg){.aligncenter .size-medium}

1. **G-code warnings**: reports back when it sees g-code lines that don't look correct when the file is loaded or once it's being sent to the machine. G-code has to follow specific 'grammatical rules' similar to other languages for the 'sentences' to be correct, so if the lines don't look correct then your machine might run into problems understanding what it's supposed to do.
1. **Soft limits warning**: enables gSender to tell you when a loaded file might exceed the cutting area of your machine. This requires that your machine has limit switches and soft limits enabled.
1. **Prompt when setting zero**: enable an optional popup that appears when you click to 'zero' just in case you mis-clicked it.
1. **Safe height movement**: this number is used when using the 'Go to' buttons in gSender to manually move your machine around (it's independent from a safe height you might set in your CAM software). For machines without homing, entering '5mm' will make it move 5mm upwards from the current position, make the Go to movement, then move 5mm back down. If your machine has homing, it'll move to 5mm from the max Z-axis travel, make the Go to movement, and then return back to where the bit started. This behaviour helps homing-capable machines to reach a more ideal safe height to avoid collisions during movements.
1. **History of Errors and Alarms**: great for tracking problems you might've recently run into to help troubleshooting or getting support. All entries are listed in-order and stamped with a date and time.

![](/_images/_gsender/_using/gs_us_alarms.jpg){.align-center size.medium}
