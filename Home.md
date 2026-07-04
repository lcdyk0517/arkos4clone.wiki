# ArkOS4Clone Wiki

## 1. What is the ArkOS4Clone Project?

The original goal of this project was to enable a range of R36S devices and XiFan-branded hardware to achieve the same level of compatibility with ArkOS as the RG351MP.

In the beginning, it was far from perfect—there was only a single DTS reverse-engineered from the 5.10 kernel, and even that had numerous issues. After countless iterations, the project eventually reached a stable state. During that period, I barely touched any user-space components, keeping everything aligned with upstream.

Later on, some devices (such as XGB36 and XF28) that use single-joystick configurations with one ADC channel per axis differed from clone devices that use a multiplexed single-channel approach, causing mapping issues on certain hardware. I subsequently adjusted the drivers so that all devices report unified values—specifically, the odroidgo3 values.

After so many iterations, this project has evolved beyond just adapting ArkOS for clone devices—it's now about enabling ArkOS support for a wider range of hardware. Additionally, since ArkOS has been archived, I will continue to update emulators (PPSSPP, RetroArch, etc.) whenever possible.

### Comparison with ArkOS R3XS Final Release

Compared to the final release of ArkOS R3XS, ArkOS4Clone adds the following features and improvements:

1. **Broader device support**: Added support for a wider range of hardware devices.
2. **Extended Wi-Fi driver support**: Integrated additional Wi-Fi drivers for better compatibility.
3. **Adaptive resolution for 351Files**: Adjusted 351Files to automatically adapt to various screen resolutions.
4. **Enhanced SDL2 rotation in retrorun**: Modified retrorun to support more SDL2 rotation options.
5. **Adaptive device rotation in RetroArch (32)**: Adjusted RetroArch (32-bit) to support automatic device rotation, and updated to the latest version.
6. **FbneoPlus core with IPS support**: Added the FbneoPlus core, which supports IPS patches.
7. **ONS standalone emulator**: Added support for the ONS standalone emulator.
8. **PYMO standalone emulator**: Added support for the PYMO standalone emulator.
9. **Drastic-KK standalone emulator**: Added support for the Drastic-KK standalone emulator.
10. **Updated PPSSPP standalone emulator**: Updated the PPSSPP standalone emulator to the latest version.
11. **Updated ScummVM version**: Updated ScummVM to a newer version.
12. **Updated Flycast standalone emulator with bilingual menu**: Updated the Flycast standalone emulator and added Chinese/English menu support.
13. **Added Flycast-2022 standalone emulator**: Added the Flycast-2022 standalone emulator with Chinese/English menu support.
14. **Adjusted ogage hotkey logic**: For devices with an FN key, FN is used as the hotkey; for devices without an FN key, Select is used as the hotkey.
15. **Added cheat support for PS core**: Added cheat support (in Chinese) for the PlayStation core.
16. **Added gpsp_mod core**: Added the gpsp_mod core, which supports mgba cheat logic and ezode vibration for games.

### dArkOS4Clone vs Upstream

Compared to the upstream dArkOS project, dArkOS4Clone differs in the following ways:

- **Emulator update injection removed**: dArkOS4Clone removes the emulator update injection mechanism to keep emulator versions consistent with upstream.
- **RetroArch and retrorun binaries replaced**: Due to device rotation handling requirements, RetroArch and retrorun binaries must be replaced with those from my repository. Corresponding patches are provided for users to compile and build themselves.
- **Testing and refinement needed**: dArkOS4Clone requires more testing and adjustments. Due to limited personal time, further improvements will be made as time permits. Contributions via pull requests are welcome.

---

## 2. What Work Was Done to Make ArkOS4Clone Run Perfectly?

### 2.1 Driver Patches

#### 2.1.1 Adjusted odroidgo3 to use amux-channel-mapping for axis mapping

#### 2.1.2 Codec Driver Adjustments

- Added support for amplifier control nodes
- Fixed proper audio muting

#### 2.1.3 New LED Driver

- Unified management of all LEDs
- Reverse-engineered r36ultrav2, mcu_led, and ws2812 projects
- Open-sourced joyled control support

#### 2.1.4 RK915 Driver Fix

- Fixed the RK915 driver from BSP 5.10
- Made it work perfectly on the 4.4 kernel

#### 2.1.5 Battery Charging Driver Port

- ~~As is well known, ArkOS would display an abnormally high battery percentage immediately after plugging in the charger, even at 0%~~
- ~~Reverse-ported the battery charging driver from BSP 6.1~~
- ~~Everything works normally in my testing~~
- The BSP 6.1 battery driver still had issues under certain circumstances. To address this, the driver has been adjusted to incorporate a hybrid algorithm, ensuring more accurate battery level display during both charging and discharging. If you are not confident in the modified battery driver, you can still switch to the "original" version, which is identical to the battery driver in ArkOS R3XS.

#### 2.1.6 EmulationStation Modifications

- Added personal feature preferences
- Moved emulator settings to each emulator's interface—press Select to access (personal preference)

### 2.2 U-Boot Adjustments

- Adjusted U-Boot to support various screen resolutions
- Fixed the issue where connecting a charger while powered off would immediately boot the device

### 2.3 Device Detection (console-detect)

- This project heavily relies on the [console-detect](https://github.com/lcdyk0517/console-detect) program to retrieve device-specific information
- The detection logic reads `/boot/boot.ini` to obtain the device name for processing
- **Important**: Do not arbitrarily modify the DTB name, as this may cause the system to default your device to R36S

---

## 3. Why Can Some Devices Turn Off LEDs While Others Can Only Toggle?

| Device Type          | LED Control                           | Reason                                                       |
| -------------------- | ------------------------------------- | ------------------------------------------------------------ |
| Clone series devices | ✅ Individual control of red/blue LEDs | Hardware supports independent control                        |
| Original R36S series | ⚠️ Can only toggle, cannot turn off    | Hardware limitation: enable pin is permanently active after power-on, users can only perform chip selection |

---

## 4. Power LED Logic

The Arkos4Clone power LEDs come in two hardware variants, each with different display logic for charging and non-charging states.

### 4.1 Dual-Color LED (Original R36S Series)

The original R36S uses a single-GPIO dual-color LED (arkos4clone-led) that switches between red and blue via level control.

#### Charging
Charging state forces charging logic regardless of user settings:

| State | Dual-Color LED |
|-------|---------------|
| Charging | Red (on) |
| Full | Blue (on) |

#### Not Charging
LED display is controlled by ES (EmulationStation) settings. Users can choose the LED color (red/blue/off) from the ES interface.

### 4.2 Independent Red/Blue LEDs (All Clone Devices)

Clone devices use two independent GPIOs to control red (led-red) and blue (led-blue) LEDs separately.

#### Charging
Charging state forces charging logic regardless of user settings:

| State | Red LED (led-red) | Blue LED (led-blue) |
|-------|------------------|--------------------|
| Charging | On | Off |
| Full | Off | On |

#### Not Charging
Only manual ES settings take effect. Users can independently control red/blue LEDs—the two are independent of each other.

### 4.3 Priority

| Priority | Condition | Description |
|----------|-----------|-------------|
| Highest | Charging / Full | Forces charging indicator logic, ignores user settings |
| Medium | Not charging + battery threshold > 0 | Color determined by comparing battery level to threshold |
| Lowest | Not charging + battery threshold = 0 | User-controlled (ES settings apply) |

> **Battery threshold:** Each power LED has its own independent threshold (0 or 10-90). Setting it to 0 disables threshold mode and restores user control; when set to a non-zero value, the driver automatically controls the LED based on whether the battery level is above or below the threshold.

### 4.4 Suspend & Resume

| State | LED Behavior |
|-------|-------------|
| Suspend | All power LEDs turn on to indicate the device is in standby, not fully powered off |
| Resume | Automatically restores user logic (charging logic, threshold mode, or user mode as appropriate) |

---

## 5. Why Do V20 Motherboard Users Only See 650MB After Flashing ArkOS4Clone?

Many users have asked this question.

**The Reality:**

- Manufacturers, to cut costs, used memory chips with bad blocks masked out—actual usable memory is only around 750MB
- The original EE firmware displaying 965MB is fake, and not even convincingly so
- RetroArch's notification feature includes a memory usage display that shows the true memory size

**Tip:** After a reset, these units may show 1200MB.

**Recommendation:** If you've purchased such a device and can get a refund, please do so.

---

## 6. Emulator Button Mapping

There are simply too many devices to maintain individually, so I've compiled a summary of button mappings.

### 6.1 RetroArch / RetroArch32

| Shortcut    | Function     |
| ----------- | ------------ |
| Select + X  | Open Menu    |
| Select + Y  | Show FPS     |
| Select + R1 | Fast Forward |
| Select + R2 | Save State   |
| Select + L2 | Load State   |

> Since some devices lack an FN key, I've switched to using Select. If you prefer using FN as your hotkey, you can change this in RetroArch settings. All buttons on all supported devices are fully functional.

### 6.2 PPSSPP

| Shortcut     | Function  |
| ------------ | --------- |
| R3 / L2 + R2 | Open Menu |

> Once the menu is open, you can remap buttons however you like.

### 6.3 Drastic-KK

This is an excellent Drastic emulator. Here are the shortcuts:

| Shortcut   | Function                                |
| ---------- | --------------------------------------- |
| Select + Y | Open mini menu (very convenient)        |
| Select + B | Toggle dual-screen/single-screen layout |
| Select + X | Open main menu                          |

> After booting, press Select+B once, then Select+Y to access most settings. There's plenty more to discover on your own!

### 6.4 Global Hotkeys

| Device Type            | Global Hotkey |
| ---------------------- | ------------- |
| Devices with FN key    | FN            |
| Devices without FN key | Select        |

**Global Hotkey Functions:**

| Shortcut                  | Function           |
| ------------------------- | ------------------ |
| Hotkey + D-Pad Left/Right | Volume Control     |
| Hotkey + D-Pad Up/Down    | Brightness Control |

> All other emulator buttons follow the RG351MP defaults. I trust that R36S users, once they can access the menu, will be able to configure buttons to their liking.

---

## 7. How to Reset RetroArch/PPSSPP Button Mapping

**Q:** I accidentally messed up the button configuration. How do I restore the default mapping?

**A:** If you've accidentally scrambled your button configuration, simply:
1. Power off the device
2. Enter the `/boot` partition
3. Delete the `.console` file
4. Power on again

The button mapping will be restored to defaults after reboot.

---

## 8. Thoughts on R36S Clone Devices

### When to Keep the Device

| Situation                                                    | Recommendation  |
| ------------------------------------------------------------ | --------------- |
| Bought a 1GB clone at the same price as original R36S, with decent buttons and joystick | ✅ Worth keeping |
| Bought a 1GB clone at a very low price, buttons/joystick not great but acceptable | ✅ Worth keeping |

### When to Request a Refund

| Situation                                                    | Recommendation   |
| ------------------------------------------------------------ | ---------------- |
| Paid more than original R36S price and not satisfied with anything | ❌ Request refund |
| Purchased a 512MB clone R36S                                 | ❌ Request refund |
| Allwinner A33 clone device                                   | ❌ Request refund |
| GB350 clone device                                           | ❌ Request refund |