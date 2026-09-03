# ArkOS4Clone Wiki

**Quick Links:** [Installation Guide](Installation.md)| [Community-Apps](Community-Apps.md) | [Supported Devices](#2-supported-devices) | [Technical Details](Technical.md) | [Contributing](Contributing.md)

---

## 1. What is the ArkOS4Clone Project?

The original goal of this project was to enable a range of R36S devices and XiFan-branded hardware to achieve the same level of compatibility with ArkOS as the RG351MP.

In the beginning, it was far from perfect—there was only a single DTS reverse-engineered from the 5.10 kernel, and even that had numerous issues. After countless iterations, the project eventually reached a stable state. During that period, I barely touched any user-space components, keeping everything aligned with upstream.

Later on, some devices (such as XGB36 and XF28) that use single-joystick configurations with one ADC channel per axis differed from clone devices that use a multiplexed single-channel approach, causing mapping issues on certain hardware. I subsequently adjusted the drivers so that all devices report unified values—specifically, the odroidgo3 values.

After so many iterations, this project has evolved beyond just adapting ArkOS for clone devices—it's now about enabling ArkOS support for a wider range of hardware. Additionally, since ArkOS has been archived, I will continue to update emulators (PPSSPP, RetroArch, etc.) whenever possible.

### Comparison with ArkOS R3XS Final Release

Compared to the final release of ArkOS R3XS, ArkOS4Clone adds the following features and improvements:

#### Device Support
- Added support for clone devices
- Original DTB files are preserved. You can identify your device type via https://r36s.dpdns.org/dtbTools.html
- Please connect the charger before powering on. For original devices, make sure the battery voltage is above 3.3V before booting

#### Drivers & System
- Added ArkOS4Clone battery driver, providing more accurate battery level reporting and smoother discharge curve
- Added RK915 and AIC8800DC Wi-Fi driver support, fixed RK915 random MAC address issue
- Updated U-Boot to no longer require arkos4clone-uboot.dtb, fixed charger auto-boot issue
- Removed most unnecessary services, LED control handled directly by kernel driver
- Device detection handled by console-detect, do not rename DTB files
- Added overclocking support (for testing only)

#### EmulationStation (ES)
- Moved emulator settings into each emulator menu, accessible by pressing Select
- Replaced original ES Select screensaver with clock display
- Added ArkOS4Clone menu to ES
- Added ZRAM support with optional auto-apply at boot

#### RetroArch
- Screen rotation automatically handled based on detected device
- Updated to 1.2.22
- Devices with Fn key use Fn+key for shortcuts
- Devices without Fn key use Select+key for shortcuts

#### Retrorun
- Automatic screen rotation based on detected device
- Controller mapping matches RG351MP layout

#### PPSSPP
- Updated to latest version synced with upstream, config prioritizes performance

#### ScummVM
- Updated to latest version synced with upstream

#### Flycast Series
- FlycastSA updated to v2.6, added automatic English/Chinese menu language detection
- Added Flycast-2022 standalone emulator
- Added flycastsa-r7 (higher performance, slightly reduced accuracy)

#### Other Emulators
- Added ONS, PYMO, Drastic-KK standalone emulators
- Added FBNeoPlus with IPS patch support
- Added gpSP core with EZODE rumble and mGBA cheat support
- Updated PS core with built-in Chinese cheat database
- Added freej2me-sa emulator (higher performance), supports Chinese ROM filenames
- Added GameTank-SA and GameTank core support
- Added Native32, BBK game, Flash game support
- Added SPMP8000, OpenBORLns, KrKr2, Retrorun-SDL emulators
- Updated EasyRPG core to v0.8.1.1
- Updated parallel_n64_libretro 32-bit core with significant performance improvements
- Updated snes9x series of emulators
- Added yabasanshiro, yabasanshiro-pi4 and yabasanshiro-1.11

#### Hotkey Logic
- Devices with FN key: FN used as hotkey
- Devices without FN key: Select used as hotkey

### freej2me-sa Button Mapping

**Default Button Mapping**

| Controller | Keyboard |
|------------|----------|
| A | A |
| B | S |
| X | U |
| Y | J |
| D-Pad | ↑ ↓ ← → |
| L1 | A |
| R1 | D |
| L2 | W |
| R2 | S |
| L3 | O |
| R3 | L |
| Start | I |
| Select | K |

**Hotkeys**

| Hotkey | Function |
|--------|----------|
| Select + X | Toggle Mouse Mode (Y = Left Mouse Button) |
| Select + A | Toggle WASD Mode |
| Select + Start | Exit Emulator |

**WASD Mode**

| Controller | Keyboard |
|------------|----------|
| D-Pad | W / A / S / D |
| L1 | A |
| R1 | D |
| L2 | W |
| R2 | S |

---

## 2. Supported Devices

### YMC

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| A10MINI | `480P` | `consoles/a10mini/` | Thanks to Mr.Wu |
| A10MINI V4 | `540P` | `consoles/a10miniv4/` | Thanks to Mr.Wu |

### UDT

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| R36Ultra | `720P` | `consoles/r36ultra/` | Thanks to Mr.Li |
| R36UltraX | `768P` | `consoles/r36ultrax/` | Thanks to Mr.Li |

### GUSGU

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| H7 | `768P` | `consoles/h7/` | Thanks to Mr.Li |

### AISLPC

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| K36S | `480P` | `consoles/k36s/` | Thanks to Mr.Yin |
| R36T | `480P` | `consoles/r36t/` | Thanks to Mr.Yin |
| R36T MAX | `720P` | `consoles/r36tmax/` | Thanks to Mr.Yin |

### Lenovo

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| GO2 | `768P` | `consoles/go2/` | Thanks to Mr.Li |

### MagicX

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| xu10 | `480P` | `consoles/xu10/` | |

### Batlexp

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| G350 | `480P` | `consoles/g350/` | |

### CoolBoy

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| RS16 | `480P` | `consoles/rs16/` | |

### Kinhank

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| K36 (Origin Panel) | `480P` | `consoles/k36/` | |

### Anbernic

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| RG351MP | `480P` | `consoles/rg351mp/` | |
| RG351P | `320P` | `consoles/rg351p/` | |
| RG351V Panel 2 | `480P` | `consoles/rg351v panel1/` | |
| RG351V Panel 2 | `480P` | `consoles/rg351v panel2/` | |

### RetroBox

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| P1 | `480P-270` | `consoles/rp1/` | |

### Powkiddy

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| RGB10 | `320P` | `consoles/rgb10/` | |
| RGBV10 | `320P` | `consoles/rgbv10/` | thanks 66 |
| RGB10X | `480P` | `consoles/rgb10x/` | thanks 66 |
| RGB10MAX1 | `854x480P` | `consoles/rgb10max1/` | |
| RGB10MAX2 | `854x480P` | `consoles/rgb10max2/` | thanks Kyle |
| RGB20S | `480P` | `consoles/rgb20s/` | |

### Clone R36s Series

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| Type 1 (With Amplifier) | `480P` | `consoles/clone type1 amp/` | |
| Type 1 (Without Amplifier) | `480P` | `consoles/clone type1/` | |
| Type 1 (No Amp + Invert Right Joystick) | `480P` | `consoles/clone type1 invert/` | |
| Type 2 (With Amplifier) | `480P` | `consoles/clone type2 amp/` | Thanks to XiFan |
| Type 2 (Without Amplifier) | `480P` | `consoles/clone type2/` | Thanks to Mr.Li |
| Type 3 (Panel 1) | `480P` | `consoles/clone type3 panel1/` | Thanks to LangZi |
| Type 3 (Panel 2) | `480P` | `consoles/clone type3 panel2/` | |
| Type 3 (Panel 3) | `480P` | `consoles/clone type3 panel3/` | |
| Type 5 | `480P` | `consoles/clone type5/` | |

### GameConsole

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| R46H | `768P` | `consoles/r46h/` | Thanks to Mr.Lang |
| R40XX ProMax | `768P` | `consoles/r40xxpromax/` | Thanks to Mr.Lang |
| R40XX | `768P` | `consoles/r40xx/` | Thanks to Mr.Lang |
| R36H ProMax | `768P` | `consoles/r36hpromax/` | Thanks to Mr.Lang |
| R45H | `768P` | `consoles/r45h/` | Thanks to Mr.Lang |
| R36sPlus | `720P` | `consoles/r36splus/` | Thanks to Mr.Lang |
| R33s | `480P` | `consoles/r33s/` | |
| R36s Panel 0 | `480P` | `consoles/origin panel0/` | |
| R36s Panel 1 | `480P` | `consoles/origin panel1/` | |
| R36s Panel 2 | `480P` | `consoles/origin panel2/` | |
| R36s Panel 3 | `480P` | `consoles/origin panel3/` | |
| R36s Panel 4 Type 1 | `480P` | `consoles/origin panel4 type1/` | Thanks to 海拉姆电玩 |
| R36s Panel 4 Type 2 | `480P` | `consoles/origin panel4 type2/` | Thanks to 海拉姆电玩 |
| R36XX | `480P` | `consoles/r36xx/` | Thanks to Mr.Lang |
| R36H | `480P` | `consoles/r36h/` | Thanks to Mr.Lang |
| O30S | `480P` | `consoles/o30s/` | |
| R50S | `854x480P` | `consoles/r50s/` | Thanks to Mr.Lang |
| R50H | `720x1280P` | `consoles/r50h/` | Thanks to Mr.Lang |

### SoySauce R36s

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| Panel 1 | `480P` | `consoles/sauce panel1/` | |
| Panel 2 | `480P` | `consoles/sauce panel2/` | Thanks to QQ:2824907016 |
| Panel 3 | `480P` | `consoles/sauce panel3/` | |
| Panel 4 | `480P` | `consoles/sauce panel4/` | |
| Panel 5 | `480P` | `consoles/sauce panel5/` | No device modifications, looks like a SoySauce screen-swapped version |

### Diium / SZDiiER

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| Dr28s | `480P-270` | `consoles/dr28s/` | |
| D007 / D007 Plus | `480P` | `consoles/d007/` | |

### XiFan

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| Mymini | `480P` | `consoles/mymini/` | Thanks to XiFan |
| Mini40 | `720P` | `consoles/mini40/` | Thanks to XiFan |
| R36Max Type1 | `720P` | `consoles/r36max type1/` | Thanks to XiFan |
| R36Max Type2 | `720P` | `consoles/r36max type2/` | Thanks to XiFan |
| R36Max Type3 | `720P` | `consoles/r36max type3/` | Thanks to XiFan |
| R36Pro | `480P` | `consoles/r36pro/` | Thanks to XiFan |
| XF35H | `480P` | `consoles/xf35h/` | Thanks to XiFan |
| RF35H | `480P` | `consoles/rf35h/` | Thanks to XiFan |
| XF40H | `720P` | `consoles/xf40h/` | Thanks to XiFan |
| RF40H | `720P` | `consoles/rf40h/` | Thanks to XiFan |
| DC35V | `480P` | `consoles/dc35v/` | Thanks to XiFan |
| DC40V | `720P` | `consoles/dc40v/` | Thanks to XiFan |
| XF40V | `720P` | `consoles/xf40v/` | Thanks to XiFan |
| XF28 | `480P-1` | `consoles/xf28/` | Thanks to XiFan |
| R36Max2 | `768P` | `consoles/r36max2/` | Thanks to XiFan |
| XF45V | `768P` | `consoles/xf45v/` | Thanks to XiFan |
| DC45V | `768P` | `consoles/dc45v/` | Thanks to XiFan |
| RF45V | `768P` | `consoles/rf45v/` | Thanks to XiFan |
| RF45H | `768P` | `consoles/rf45h/` | Thanks to XiFan |
| RF55H | `720x1280P-90` | `consoles/rf55h/` | Thanks to XiFan |

### Other Devices

| Device | Logo | Config Files | Notes |
|--------|------|--------------|-------|
| HG36 (HG3506) | `480P` | `consoles/hg36/` | |
| RX6H | `480P` | `consoles/rx6h/` | Thanks to Mr.Yin |
| XGB36 (G26) | `480P` | `consoles/xgb36/` | |
| T16MAX | `720P` | `consoles/t16max/` | |
| U8 panel 1 | `480P5-3` | `consoles/u8 panel1/` | Thanks to Mr.Yin |
| U8 panel 2 | `480P5-3` | `consoles/u8 panel2/` | |
| RG36 | `480P` | `consoles/rg36/` | |
| RG36Pro | `480P` | `consoles/rg36pro/` | |
| R40S | `480P5-3` | `consoles/r40s/` | Thanks to Miss.Ding |
| R39S | `480P5-3` | `consoles/r40s/` | |

> **Logo Path**: `consoles/logo/<Logo>/logo.bmp`
> **Kernel Path**: User selects during setup: `consoles/kernel/original/Image` or `consoles/kernel/arkos4clone_fix/Image`

---

## 3. What Work Was Done to Make ArkOS4Clone Run Perfectly?

### 3.1 Driver Patches

#### 3.1.1 Adjusted odroidgo3 to use amux-channel-mapping for axis mapping

#### 3.1.2 Codec Driver Adjustments

- Added support for amplifier control nodes
- Fixed proper audio muting

#### 3.1.3 New LED Driver

- Unified management of all LEDs
- Reverse-engineered r36ultrav2, mcu_led, and ws2812 projects
- Open-sourced joyled control support

#### 3.1.4 RK915 Driver Fix

- Fixed the RK915 driver from BSP 5.10
- Made it work perfectly on the 4.4 kernel

#### 3.1.5 Battery Charging Driver Port

- ~~As is well known, ArkOS would display an abnormally high battery percentage immediately after plugging in the charger, even at 0%~~
- ~~Reverse-ported the battery charging driver from BSP 6.1~~
- ~~Everything works normally in my testing~~
- ~~The BSP 6.1 battery driver still had issues under certain circumstances. To address this, the driver has been adjusted to incorporate a hybrid algorithm, ensuring more accurate battery level display during both charging and discharging. If you are not confident in the modified battery driver, you can still switch to the "original" version, which is identical to the battery driver in ArkOS R3XS.~~
##### Based on the original rk817_battery driver from kernel 4.4.189, completely refactored with the following enhancements to display battery capacity more accurately:
    - 3.1.5.1 Hybrid Battery Algorithm (Hybrid)
        - **Dynamic blending**: Combines coulomb counting (short-term accuracy) with voltage-based estimation (long-term stability) using weighted fusion.
        - **Zone‑optimized calibration**: In the SOC 20%~80% voltage plateau region, performs a light calibration every 30 minutes; below 20% or above 80%, recalibrates every 15 minutes to correct drift.
    - 3.1.5.2 Intelligent Full‑Charge Detection
        - **Peak dwell**: Requires the charging voltage to remain stable within a ±30 mV window at the peak for **15 minutes** before considering the battery fully charged, solving the "stuck at 99%" problem.
        - **Timeout override**: If the charging current stays below 150 mA while at 99% for more than 20 minutes, forces the SOC to 100%.
    - 3.1.5.3 Voltage Anchor Self‑Learning and Persistence
        - Dynamically learns the `charge‑full voltage (V_FULL_CHG)` and the `post‑unplug drop voltage (V_FULL_DIS)`.
        - Calibrated values are stored in hardware registers, so no recalibration is needed after reboot.
    - 3.1.5.4 Battery Aging Compensation (FCC)
        - Automatically fine‑tunes (±0.5%) the Full Charge Capacity (FCC) during deep discharge cycles, adapting to actual battery degradation to avoid overestimating remaining capacity.
    - 3.1.5.5 Smooth Sleep/Wake Transitions
        - Resets the algorithm state upon wake‑up and directly reads the hardware coulomb counter value, preventing SOC jumps caused by voltage sag during sleep.

#### 3.1.6 EmulationStation Modifications

- Added personal feature preferences
- Moved emulator settings to each emulator's interface—press Select to access (personal preference)

### 3.2 U-Boot Adjustments

- Adjusted U-Boot to support various screen resolutions
- Fixed the issue where connecting a charger while powered off would immediately boot the device

### 3.3 Device Detection (console-detect)

- This project heavily relies on the [console-detect](https://github.com/lcdyk0517/console-detect) program to retrieve device-specific information
- The detection logic reads `/boot/boot.ini` to obtain the device name for processing
- **Important**: Do not arbitrarily modify the DTB name, as this may cause the system to default your device to R36S

---

## 4. Why Can Some Devices Turn Off LEDs While Others Can Only Toggle?

| Device Type | LED Control | Reason |
|-------------|-------------|--------|
| Clone series devices | ✅ Individual control of red/blue LEDs | Hardware supports independent control |
| Original R36S series | ⚠️ Can only toggle, cannot turn off | Hardware limitation: enable pin is permanently active after power-on, users can only perform chip selection |

---

## 5. Power LED Logic

The Arkos4Clone power LEDs come in two hardware variants, each with different display logic for charging and non-charging states.

### 5.1 Dual-Color LED (Original R36S Series)

The original R36S uses a single-GPIO dual-color LED (arkos4clone-led) that switches between red and blue via level control.

#### Charging
Charging state forces charging logic regardless of user settings:

| State | Dual-Color LED |
|-------|----------------|
| Charging | Red (on) |
| Full | Blue (on) |

#### Not Charging
LED display is controlled by ES (EmulationStation) settings. Users can choose the LED color (red/blue/off) from the ES interface.

### 5.2 Independent Red/Blue LEDs (All Clone Devices)

Clone devices use two independent GPIOs to control red (led-red) and blue (led-blue) LEDs separately.

#### Charging
Charging state forces charging logic regardless of user settings:

| State | Red LED (led-red) | Blue LED (led-blue) |
|-------|-------------------|---------------------|
| Charging | On | Off |
| Full | Off | On |

#### Not Charging
Only manual ES settings take effect. Users can independently control red/blue LEDs—the two are independent of each other.

### 5.3 Priority

| Priority | Condition | Description |
|----------|-----------|-------------|
| Highest | Charging / Full | Forces charging indicator logic, ignores user settings |
| Medium | Not charging + battery threshold > 0 | Color determined by comparing battery level to threshold |
| Lowest | Not charging + battery threshold = 0 | User-controlled (ES settings apply) |

> **Battery threshold:** Each power LED has its own independent threshold (0 or 10-90). Setting it to 0 disables threshold mode and restores user control; when set to a non-zero value, the driver automatically controls the LED based on whether the battery level is above or below the threshold.

### 5.4 Suspend & Resume

| State | LED Behavior |
|-------|--------------|
| Suspend | All power LEDs turn on to indicate the device is in standby, not fully powered off |
| Resume | Automatically restores user logic (charging logic, threshold mode, or user mode as appropriate) |

---

## 6. Emulator Button Mapping

There are simply too many devices to maintain individually, so I've compiled a summary of button mappings.

### 6.1 RetroArch / RetroArch32

| Shortcut | Function |
|----------|----------|
| Hotkey + X | Open Menu |
| Hotkey + Y | Show FPS |
| Hotkey + R1 | Fast Forward |
| Hotkey + R2 | Save State |
| Hotkey + L2 | Load State |

> Devices with FN key use FN as hotkey by default. Devices without FN key use Select as hotkey. All buttons on all supported devices are fully functional.

### 6.2 PPSSPP

| Shortcut | Function |
|----------|----------|
| R3 / L2 + R2 | Open Menu |

> Once the menu is open, you can remap buttons however you like.

### 6.3 Drastic-KK

This is an excellent Drastic emulator. Here are the shortcuts:

| Shortcut | Function |
|----------|----------|
| Select + Y | Open mini menu (very convenient) |
| Select + B | Toggle dual-screen/single-screen layout |
| Select + X | Open main menu |

> After booting, press Select+B once, then Select+Y to access most settings. There's plenty more to discover on your own!

### 6.4 Global Hotkeys

| Device Type | Global Hotkey |
|-------------|---------------|
| Devices with FN key | FN |
| Devices without FN key | Select |

**Global Hotkey Functions:**

| Shortcut | Function |
|----------|----------|
| Hotkey + D-Pad Left/Right | Volume Control |
| Hotkey + D-Pad Up/Down | Brightness Control |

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