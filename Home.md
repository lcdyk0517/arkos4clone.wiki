# ArkOS4Clone Wiki

## 1. ArkOS4Clone 项目是什么？

这个项目的最初目标是让一系列 R36S 设备和 XiFan 品牌的硬件能够达到与 RG351MP 相同的 ArkOS 兼容性水平。

起初，项目远非完美——只有一个从 5.10 内核逆向工程得到的 DTS，而且还有众多问题。经过无数次迭代，项目最终达到了稳定状态。在那段时间里，我几乎没有接触任何用户空间组件，一切都与上游保持一致。

后来，一些使用单摇杆配置（每个轴一个 ADC 通道）的设备（如 XGB36 和 XF28）与使用多路复用单通道方式的克隆设备不同，导致某些硬件上的映射出现问题。我随后调整了驱动程序，使所有设备报告统一的值——具体来说，就是 odroidgo3 的值。

经过如此多的迭代，这个项目已经不仅仅是为克隆设备适配 ArkOS——现在是让 ArkOS 支持更广泛的硬件。此外，由于 ArkOS 已被归档，我将继续尽可能更新模拟器（PPSSPP、RetroArch 等）。

### 与 ArkOS R3XS 最终版本的比较

与 ArkOS R3XS 最终版本相比，ArkOS4Clone 添加了以下功能和改进：

#### 设备支持
- 添加了对克隆设备的支持
- 原始 DTB 文件已保留，可通过 https://r36s.dpdns.org/dtbTools.html 识别设备类型
- 请在开机前连接充电器。对于原版设备，请确保电池电压高于 3.3V 再启动

#### 驱动与系统
- 添加了 ArkOS4Clone 电池驱动，提供更准确的电池电量报告和更平滑的放电曲线
- 添加了 RK915 和 AIC8800DC 的 Wi-Fi 驱动支持，修复了 RK915 随机 MAC 地址问题
- 更新了 U-Boot，不再需要 arkos4clone-uboot.dtb，修复了关机充电自动开机问题
- 移除了大部分不必要的服务，LED 控制由内核驱动直接处理
- 设备检测由 console-detect 处理，请勿重命名 DTB 文件
- 添加了超频支持（仅用于测试）

#### EmulationStation (ES)
- 将模拟器设置移入每个模拟器菜单，按 Select 访问
- 用时钟显示替换了原始 ES Select 屏幕保护功能
- 添加了 ArkOS4Clone 菜单
- 添加了 ZRAM 支持，可选择在启动时自动应用

#### RetroArch
- 屏幕旋转根据检测到的设备自动处理
- 更新到 1.2.22
- 有 Fn 键的设备使用 Fn+键组合进行快捷操作
- 没有 Fn 键的设备使用 Select+键组合进行快捷操作

#### Retrorun
- 根据检测到的设备自动旋转屏幕
- 控制器映射与 RG351MP 布局匹配

#### PPSSPP
- 更新到最新版本同步上游，配置优先考虑性能

#### ScummVM
- 更新到最新版本同步上游

#### Flycast 系列
- FlycastSA 更新到 v2.6，添加自动英/中文菜单语言检测
- 添加了 Flycast-2022 独立模拟器
- 添加了 flycastsa-r7（更高性能，精度略有降低）

#### 其他模拟器
- 添加了 ONS、PYMO、Drastic-KK 独立模拟器
- 添加了 FBNeoPlus，支持 IPS 补丁
- 添加了 gpSP 核心，支持 EZODE 振动和 mGBA 金手指
- 更新了 PS 核心，内置中文金手指数据库
- 添加了 freej2me-sa 模拟器（更高性能），支持中文 ROM 文件名
- 添加了 GameTank-SA 和 GameTank 核心支持
- 添加了 Native32、BBK 游戏、Flash 游戏支持
- 添加了 SPMP8000、OpenBORLns、KrKr2、Retrorun-SDL 模拟器
- 更新了 EasyRPG 核心到 v0.8.1.1
- 更新了 parallel_n64_libretro 32 位核心，性能显著提升
- 更新了 snes9x 系列模拟器
- 添加了 yabasanshiro、yabasanshiro-pi4 和 yabasanshiro-1.11

#### 热键逻辑
- 有 FN 键的设备：FN 用作热键
- 没有 FN 键的设备：Select 用作热键

### freej2me-sa 按钮映射

**默认按钮映射**

| 控制器 | 键盘 |
|--------|------|
| A | A |
| B | S |
| X | U |
| Y | J |
| 方向键 | ↑ ↓ ← → |
| L1 | A |
| R1 | D |
| L2 | W |
| R2 | S |
| L3 | O |
| R3 | L |
| Start | I |
| Select | K |

**快捷键**

| 快捷键 | 功能 |
|--------|------|
| Select + X | 切换鼠标模式（Y = 鼠标左键） |
| Select + A | 切换 WASD 模式 |
| Select + Start | 退出模拟器 |

**WASD 模式**

| 控制器 | 键盘 |
|--------|------|
| 方向键 | W / A / S / D |
| L1 | A |
| R1 | D |
| L2 | W |
| R2 | S |

---

## 2. 支持的设备

### YMC

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| A10MINI | `480P` | `consoles/a10mini/` | 感谢 Mr.Wu |
| A10MINI V4 | `540P` | `consoles/a10miniv4/` | 感谢 Mr.Wu |

### UDT

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| R36Ultra | `720P` | `consoles/r36ultra/` | 感谢 Mr.Li |
| R36UltraX | `768P` | `consoles/r36ultrax/` | 感谢 Mr.Li |

### GUSGU

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| H7 | `768P` | `consoles/h7/` | 感谢 Mr.Li |

### AISLPC

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| K36S | `480P` | `consoles/k36s/` | 感谢 Mr.Yin |
| R36T | `480P` | `consoles/k36s/` | 感谢 Mr.Yin |
| R36T MAX | `720P` | `consoles/r36tmax/` | 感谢 Mr.Yin |

### Lenovo

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| GO2 | `768P` | `consoles/h7/` | 感谢 Mr.Li |

### MagicX

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| xu10 | `480P` | `consoles/xu10/` | |

### Batlexp

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| G350 | `480P` | `consoles/g350/` | |

### Kinhank

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| K36 (原版面板) | `480P` | `consoles/k36/` | |

### Ambernic

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| RG351MP | `480P` | `consoles/rg351mp/` | |
| RG351P | `320P` | `consoles/rg351p/` | |
| RG351V Panel 2 | `480P` | `consoles/rg351v/` | |
| RG351V Panel 2 | `480P` | `consoles/rg351v-v2/` | |

### RetroBox

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| P1 | `480P-270` | `consoles/rp1/` | |

### Powkiddy

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| RGB10 | `320P` | `consoles/rgb10/` | |
| RGBV10 | `320P` | `consoles/rgbv10/` | |
| RGB10X | `480P` | `consoles/rgb10x/` | |
| RGB10MAX1 | `854x480P` | `consoles/rgb10max1/` | |
| RGB10MAX2 | `854x480P` | `consoles/rgb10max2/` | |
| RGB20S | `480P` | `consoles/rgb20s/` | |

### Clone R36s 系列

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| Type 1 (有功放) | `480P` | `consoles/r36pro/` | 感谢 XiFan |
| Type 1 (无功放) | `480P` | `consoles/hg36/` | |
| Type 1 (无功放 + 右摇杆反转) | `480P` | `consoles/k36/` | |
| Type 2 (有功放) | `480P` | `consoles/clone type2 amp/` | 感谢 XiFan |
| Type 2 (无功放) | `480P` | `consoles/clone type2/` | 感谢 Mr.Li |
| Type 3 (Panel 1) | `480P` | `consoles/clone type3 panel1/` | 感谢 LangZi |
| Type 3 (Panel 2) | `480P` | `consoles/clone type3 panel2/` | |
| Type 4 | `480P` | `consoles/clone type4/` | |
| Type 5 | `480P` | `consoles/clone type5/` | |

### GameConsole

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| R36H ProMax | `768P` | `consoles/r45h/` | 感谢 Mr.Lang |
| R40XX | `768P` | `consoles/r40xx/` | 感谢 Mr.Lang |
| R40XX ProMax | `768P` | `consoles/r46h/` | 感谢 Mr.Lang |
| R45H | `768P` | `consoles/r45h/` | 感谢 Mr.Lang |
| R46H | `768P` | `consoles/r46h/` | 感谢 Mr.Lang |
| R36sPlus | `720P` | `consoles/r36splus/` | 感谢 Mr.Lang |
| R33s | `480P` | `consoles/r33s/` | |
| R36s Panel 0 | `480P` | `consoles/origin panel0/` | |
| R36s Panel 1 | `480P` | `consoles/origin panel1/` | |
| R36s Panel 2 | `480P` | `consoles/origin panel2/` | |
| R36s Panel 3 | `480P` | `consoles/origin panel3/` | |
| R36s Panel 4 | `480P` | `consoles/origin panel4/` | 感谢 海拉姆电玩 |
| R36s V22 | `480P` | `consoles/v22 panel4/` | |
| R36s V30 | `480P` | `consoles/v30 panel4/` | 感谢 海拉姆电玩和 Mr.Lang |
| R36XX | `480P` | `consoles/origin panel4/` | 感谢 Mr.Lang |
| R36H | `480P` | `consoles/r36h/` | 感谢 Mr.Lang |
| O30S | `480P` | `consoles/r36h/` | |
| R50S | `854x480P` | `consoles/r50s/` | 感谢 Mr.Lang |
| R50H | `720x1280P` | `consoles/r50h/` | 感谢 Mr.Lang |

### SoySauce R36s

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| Panel 1 | `480P` | `consoles/sauce panel1/` | |
| Panel 2 | `480P` | `consoles/sauce panel2/` | 感谢 QQ:2824907016 |
| Panel 3 | `480P` | `consoles/sauce panel3/` | |
| Panel 4 | `480P` | `consoles/sauce panel4/` | |
| Panel 5 | `480P` | `consoles/sauce panel5/` | 无设备修改，看起来像 SoySauce 换屏版本 |

### Diium / SZDiiER

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| Dr28s | `480P-270` | `consoles/dr28s/` | |
| D007 / D007 Plus | `480P` | `consoles/d007/` | |

### XiFan

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| Mymini | `480P` | `consoles/mymini/` | 感谢 XiFan |
| Mini40 | `720P` | `consoles/mini40/` | 感谢 XiFan |
| R36Max | `720P` | `consoles/r36max/` | 感谢 XiFan |
| R36Pro | `480P` | `consoles/r36pro/` | 感谢 XiFan |
| XF35H | `480P` | `consoles/xf35h/` | 感谢 XiFan |
| RF35H | `480P` | `consoles/rf35h/` | 感谢 XiFan |
| XF40H | `720P` | `consoles/xf40h/` | 感谢 XiFan |
| RF40H | `720P` | `consoles/rf40h/` | 感谢 XiFan |
| DC35V | `480P` | `consoles/dc35v/` | 感谢 XiFan |
| DC40V | `720P` | `consoles/dc40v/` | 感谢 XiFan |
| XF40V | `720P` | `consoles/dc40v/` | 感谢 XiFan |
| XF28 | `480P-1` | `consoles/xf28/` | 感谢 XiFan |
| R36Max2 | `768P` | `consoles/r36max2/` | 感谢 XiFan |
| XF45V | `768P` | `consoles/xf45v/` | 感谢 XiFan |
| DC45V | `768P` | `consoles/dc45v/` | 感谢 XiFan |
| RF45V | `768P` | `consoles/rf45v/` | 感谢 XiFan |
| RF55H | `720x1280P-90` | `consoles/rf55h/` | 感谢 XiFan |

### 其他设备

| 设备 | Logo | 配置文件 | 备注 |
|------|------|----------|------|
| HG36 (HG3506) | `480P` | `consoles/hg36/` | |
| RX6H | `480P` | `consoles/rx6h/` | 感谢 Mr.Yin |
| XGB36 (G26) | `480P` | `consoles/xgb36/` | |
| T16MAX | `720P` | `consoles/t16max/` | |
| U8 | `480P5-3` | `consoles/u8/` | 感谢 Mr.Yin |
| U8 V2 | `480P5-3` | `consoles/u8-v2/` | |
| RG36 | `480P` | `consoles/rg36/` | |
| R40S | `480P5-3` | `consoles/r40s/` | 感谢 Miss.Ding |
| R39S | `480P5-3` | `consoles/r40s/` | |

> **Logo 路径**: `consoles/logo/<Logo>/logo.bmp`
> **内核路径**: 用户在设置时可选择 `consoles/kernel/original/Image` 或 `consoles/kernel/arkos4clone_fix/Image`

---

## 3. 为了让 ArkOS4Clone 完美运行，做了哪些工作？

### 3.1 驱动程序补丁

#### 3.1.1 调整 odroidgo3 使用 amux-channel-mapping 进行轴映射

#### 3.1.2 编解码器驱动调整

- 添加了对放大器控制节点的支持
- 修复了正确的音频静音功能

#### 3.1.3 新的 LED 驱动

- 统一管理所有 LED
- 逆向工程了 r36ultrav2、mcu_led 和 ws2812 项目
- 开源了 joyled 控制支持

#### 3.1.4 RK915 驱动修复

- 修复了来自 BSP 5.10 的 RK915 驱动
- 使其在 4.4 内核上完美运行

#### 3.1.5 电池充电驱动移植

- ~~众所周知，ArkOS 在插入充电器后会立即显示异常高的电池百分比，即使实际为 0%~~
- ~~从 BSP 6.1 逆向移植了电池充电驱动~~
- ~~在我的测试中一切正常~~
- BSP 6.1 电池驱动在某些情况下仍有问题。为了解决这个问题，驱动已被调整以采用混合算法，确保在充电和放电期间更准确地显示电池电量。如果你对修改后的电池驱动没有信心，仍然可以切换到"原始"版本，该版本与 ArkOS R3XS 中的电池驱动完全相同。

#### 3.1.6 EmulationStation 修改

- 添加了个人功能偏好
- 将模拟器设置移动到每个模拟器的界面——按 Select 访问（个人偏好）

### 3.2 U-Boot 调整

- 调整了 U-Boot 以支持各种屏幕分辨率
- 修复了关机状态下连接充电器会立即启动设备的问题

### 3.3 设备检测 (console-detect)

- 这个项目严重依赖 [console-detect](https://github.com/lcdyk0517/console-detect) 程序来获取设备特定信息
- 检测逻辑读取 `/boot/boot.ini` 以获取设备名称进行处理
- **重要**：不要随意修改 DTB 名称，因为这可能会导致系统将你的设备默认为 R36S

---

## 5. 为什么有些设备可以关闭 LED，而有些只能切换？

| 设备类型 | LED 控制 | 原因 |
| ---------- | ------------------------------------- | ------------------------------------------------------------ |
| 克隆系列设备 | ✅ 可独立控制红/蓝 LED | 硬件支持独立控制 |
| 原版 R36S 系列 | ⚠️ 只能切换，无法关闭 | 硬件限制：使能引脚在开机后永久激活，用户只能进行片选操作 |

---

## 6. 电源 LED 逻辑

Arkos4Clone 的电源 LED 有两种硬件变体，每种在充电和非充电状态下有不同的显示逻辑。

### 6.1 双色 LED（原版 R36S 系列）

原版 R36S 使用单 GPIO 双色 LED (arkos4clone-led)，通过电平控制在红色和蓝色之间切换。

#### 充电时
充电状态强制执行充电逻辑，不受用户设置影响：

| 状态 | 双色 LED |
|-------|---------------|
| 充电中 | 红色（亮） |
| 已充满 | 蓝色（亮） |

#### 未充电时
LED 显示由 ES (EmulationStation) 设置控制。用户可以从 ES 界面选择 LED 颜色（红色/蓝色/关闭）。

### 6.2 独立红/蓝 LED（所有克隆设备）

克隆设备使用两个独立的 GPIO 分别控制红色 (led-red) 和蓝色 (led-blue) LED。

#### 充电时
充电状态强制执行充电逻辑，不受用户设置影响：

| 状态 | 红色 LED (led-red) | 蓝色 LED (led-blue) |
|-------|------------------|--------------------|
| 充电中 | 亮 | 灭 |
| 已充满 | 灭 | 亮 |

#### 未充电时
只有手动 ES 设置生效。用户可以独立控制红/蓝 LED——两者相互独立。

### 6.3 优先级

| 优先级 | 条件 | 描述 |
|----------|-----------|-------------|
| 最高 | 充电中/已充满 | 强制执行充电指示灯逻辑，忽略用户设置 |
| 中等 | 未充电 + 电池阈值 > 0 | 通过比较电池电量与阈值确定颜色 |
| 最低 | 未充电 + 电池阈值 = 0 | 用户控制（应用 ES 设置） |

> **电池阈值：** 每个电源 LED 都有自己独立的阈值（0 或 10-90）。设置为 0 禁用阈值模式并恢复用户控制；设置为非零值时，驱动程序会根据电池电量是否高于或低于阈值自动控制 LED。

### 6.4 挂起与恢复

| 状态 | LED 行为 |
|-------|-------------|
| 挂起 | 所有电源 LED 亮起，表示设备处于待机状态，而非完全关机 |
| 恢复 | 自动恢复用户逻辑（充电逻辑、阈值模式或用户模式，视情况而定） |

---

## 7. 模拟器按钮映射

设备实在太多，无法单独维护，因此我整理了按钮映射的汇总。

### 7.1 RetroArch / RetroArch32

| 快捷键 | 功能 |
| ----------- | ------------ |
| 热键 + X | 打开菜单 |
| 热键 + Y | 显示 FPS |
| 热键 + R1 | 快进 |
| 热键 + R2 | 保存状态 |
| 热键 + L2 | 加载状态 |

> 有 FN 键的设备默认使用 FN 作为热键，没有 FN 键的设备使用 Select 作为热键。所有支持设备上的所有按钮都完全正常工作。

### 7.2 PPSSPP

| 快捷键 | 功能 |
| ------------ | --------- |
| R3 / L2 + R2 | 打开菜单 |

> 菜单打开后，你可以随意重新映射按钮。

### 7.3 Drastic-KK

这是一款出色的 Drastic 模拟器。以下是快捷键：

| 快捷键 | 功能 |
| ---------- | --------------------------------------- |
| Select + Y | 打开迷你菜单（非常方便） |
| Select + B | 切换双屏/单屏布局 |
| Select + X | 打开主菜单 |

> 启动后，按一次 Select+B，然后按 Select+Y 即可访问大多数设置。还有更多功能等你自己探索！

### 7.4 全局热键

| 设备类型 | 全局热键 |
| ---------------------- | ------------- |
| 有 FN 键的设备 | FN |
| 没有 FN 键的设备 | Select |

**全局热键功能：**

| 快捷键 | 功能 |
| ------------------------- | ------------------ |
| 热键 + 方向键左/右 | 音量控制 |
| 热键 + 方向键上/下 | 亮度控制 |

> 所有其他模拟器按钮均遵循 RG351MP 默认设置。我相信 R36S 用户一旦能够访问菜单，就能按照自己的喜好配置按钮。

---

## 8. 如何重置 RetroArch/PPSSPP 按钮映射

**问：** 我不小心搞乱了按钮配置。如何恢复默认映射？

**答：** 如果你不小心弄乱了按钮配置，只需：
1. 关闭设备电源
2. 进入 `/boot` 分区
3. 删除 `.console` 文件
4. 重新开机

重启后按钮映射将恢复为默认值。