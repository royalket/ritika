# README: Fixing Japanese Keyboard Layout Issues on Windows

## Overview
This document explains how to fix issues with **Japanese keyboard layout recognition** on Windows laptops or PCs, especially when using **Japanese hardware with an English Windows setup**.  
Common problems include incorrect characters, unresponsive keys, and driver configuration errors due to mismatched input layouts.

***

## Problem Summary
Windows may incorrectly assign an English keyboard layout to Japanese hardware.  
The default **Standard PS/2 Keyboard** driver may be misconfigured or incompatible.  
Updating drivers automatically through Device Manager does not typically solve the issue because Windows reassigns the generic driver instead of the correct Japanese one.

***

## Step-by-Step Troubleshooting Guide

### Step 1: Verify Keyboard Driver in Device Manager
1. Press **Windows + X**, then select **Device Manager**.  
2. Expand **Keyboards**.  
3. Right-click the listed keyboard (for example, Standard PS/2 Keyboard) and choose **Update driver**.  
4. Click **Browse my computer for drivers**.  
5. Choose **Let me pick from a list of available drivers on my computer**.  
6. Make sure **“Show compatible hardware”** is **unchecked** (untick it).  
7. Scroll and select **Japanese PS/2 Keyboard (106/109 key)**.  
8. Click **Next**, then **Yes/Install** when prompted.  
9. Once complete, **restart** the computer.

***

### Step 2: Configure Language and Layout in Windows
1. Open **Settings > Time & Language > Language & region**.  
2. Click **Add a language** and install **Japanese** if it isn’t already installed.  
3. After installation, click on **Japanese**, then **Language options**.  
4. Under **Keyboards**, click **Change layout** and select **Japanese keyboard (106/109 key)**.  
5. **Restart** the system again to apply the layout properly.

***

### Step 3: Switch Input Method
After restarting:
1. On the **taskbar**, check the language input indicator (e.g., ENG or 日本語).  
2. If it shows English, press **Windows + Spacebar** to switch to **Japanese – Microsoft IME**.  
3. Alternatively, click the input icon and manually choose **Japanese (Microsoft IME)**.  

This should fully activate the Japanese keyboard mapping.

***

## Notes
This process resolves layout mismatches between physical Japanese keyboards and Windows input configurations.  
You may need administrator privileges to install or switch keyboard drivers.  
The fix applies to both **Windows 10** and **Windows 11**.  
After setup, IME settings can be customized under **IME Settings > General > Key customization** if key mapping deviations persist.

***

## FAQ

**Q1: My keyboard layout suddenly changed back to English. What do I do?**  
A: Press **Windows + Spacebar** to cycle through input methods, or click the taskbar language icon and reselect **Japanese – Microsoft IME**.

**Q2: I updated the driver and layout, but key presses still don’t match.**  
A: Check Device Manager again to ensure that the **Japanese PS/2 Keyboard (106/109 key)** is installed. If not, repeat Step 1 and deselect “Show compatible hardware” before installing.

**Q3: The IME icon doesn’t appear in my taskbar.**  
A: Go to **Settings > Time & Language > Typing > Advanced keyboard settings**, then enable **Use the desktop language bar when it’s available**.

**Q4: Does this work with external USB keyboards?**  
A: Yes, but ensure the external keyboard matches the selected layout (Japanese 106/109 key). You may need to reselect the layout if you connect or disconnect different keyboards.

***
