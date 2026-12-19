<div align="center">

<img src="docs/screenshots/icone.png" alt="Icon" width="128">

# 🏜️ Naruto Shippuden: Ultimate Ninja Storm Generations — Native Port

**The Xbox 360 game running natively on Android (ARM64) and PC (Windows x64), with no CPU emulator.**

![Android](https://img.shields.io/badge/Android-11%2B-3DDC84?logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Architecture](https://img.shields.io/badge/arm64--v8a-64--bit-orange)
![Graphics](https://img.shields.io/badge/Vulkan-1.1-AC162C?logo=vulkan&logoColor=white)
![Version](https://img.shields.io/badge/version-0.4.16-blue)

[**⬇️ Android (Portuguese menu)**](https://github.com/Masterllgod/naruto-storm-generations-port-nativo/releases/latest) · [**⬇️ PC in English (v0.3.5)**](windows/NarutoStormGenerations-v0.3.5-windows-x64-english.zip) · [Requirements](#-requirements) · [Installation](#-installation) · [Settings](#%EF%B8%8F-settings) · [FAQ](#-frequently-asked-questions)

<img src="docs/screenshots/menu.jpg" alt="Start menu" width="90%">

</div>

---

## 📖 About

This port **is not an Xbox 360 emulator**. The game's executable (`default.xex`) was **statically recompiled** from PowerPC to ARM64 (phones) and x86-64 (PC): the result is native code that runs directly on the processor. Since v0.4.0, graphics are handled by **shadowZero**, a native renderer that takes the game's Direct3D commands and draws them directly in Vulkan, without emulating the Xbox 360 GPU: the game runs much lighter, and the internal resolution goes from **360p up to 4K**. On phones whose GPU lacks what shadowZero needs, the app automatically uses Xenia's Vulkan backend, as in earlier versions.

> [!IMPORTANT]
> **The APK and the PC package contain no game files.** You need your **own copy** of *Naruto Shippuden: Ultimate Ninja Storm Generations* for Xbox 360, in the version listed under [Game version](#-game-version-required).

> [!NOTE]
> This is an unofficial English version of [Masterllgod's port](https://github.com/Masterllgod/naruto-storm-generations-port-nativo). The PC download here is the original v0.3.5 build with its menu text changed to English; nothing else in the program was changed. The Android app and the original downloads are still in Portuguese, so this README also gives the Portuguese labels in parentheses.

### ✨ Highlights

- **Fights at 30 FPS** (the game's own limit), with the **native shadowZero renderer** (Direct3D → Vulkan).
- **Internal resolution of 360p, 480p, 720p, 900p, 1080p, 2K and 4K** (480p by default). **900p** is nearly as sharp as 1080p with far less GPU load.
- **Brightness and colors matching the Xbox 360**, with the video intro and logos as on the console.
- **⚡ Performance mode:** removes shadows **at whatever resolution you choose**.
- **FPS selectable in the menu:** 20, 24 or 30, with game logic running at the right speed (no slow motion).
- **FXAA and FXAA+ anti-aliasing** and AMD **FSR 1.0 / CAS scaling**, which can be turned on and off.
- **On-screen controls in the style of Naruto mobile games:** a Y/X/B/A diamond just like the controller's, colored badges with each button's letter, LT/RT/LB/RB, labeled START and SELECT, the **AWAKENING** (**DESPERTAR**) button, and shortcuts for **jutsu**, **secret jutsu** and **dash**.
- **Two controllers:** the first controller to connect is **player 1** and the second is **player 2**, automatically. Under **MAP** (**MAPEAR**) you can change each one's buttons (**Controller 1** and **Controller 2**) if you like; without mapping, both use the defaults.
- **Automatic physical controller support:** plug in a controller and the on-screen buttons disappear; unplug it and they come back. From the Shadow emblem in the corner of the screen you can **edit the buttons** or use **touch + controller** together.
- **Returns from the background without closing:** locking the screen or switching apps and coming back no longer crashes the game.
- **Frame generation (AMD FG):** Off / 2x / 3x / 4x. The game runs at 30 FPS and the screen receives 60, 90 or 120 frames per second. **Performance** mode (light, the same one used in Storm 4 on PC) or **Quality** mode, and **Screen (Hz)** set to Auto / 60 / 90 / 120. Built on AMD's optical flow, adapted for phones (Mali, Adreno and Xclipse), with no external files.
- **No more freezes on ARM:** fixed the GPU command ring that locked up the game after a few minutes (sometimes with the error `0x0BADF00D`) on phones and tablets.
- **Android 11 and 12:** the app no longer closes on launch when the internet is on.
- **Automatic updates:** when the menu opens, the app tells you when a new version is out on GitHub, then downloads and installs it (from v0.4.0 onward; v0.3.x users need to update manually once).
- **Custom GPU drivers (Turnip)** on **Snapdragon** phones, imported directly from the menu.
- **Performance panel:** FPS, resolution, and CPU, GPU and RAM usage. It can be dragged around the screen or collapsed.
- **16:9 or stretched mode** to fill the whole screen.
- Animated start menu with a **Gaara** theme 🏜️: full moon, dunes and the sand vortex around the 愛.
- **PC version** with windowed or fullscreen mode, keyboard, and Xbox or PlayStation controllers.

## 📸 Screenshots

| Title screen | Fight |
|:---:|:---:|
| <img src="docs/screenshots/titulo.jpg" width="100%"> | <img src="docs/screenshots/luta.jpg" width="100%"> |
| **On-screen controls** | **Another arena** |
| <img src="docs/screenshots/controles.jpg" width="100%"> | <img src="docs/screenshots/luta-vale.jpg" width="100%"> |
| **PC menu** | |
| <img src="docs/screenshots/menu-pc.jpg" width="100%"> | |

## 📱 Requirements

### Android

| | Minimum | Recommended |
|---|---|---|
| **Android** | 11 (API 30) | 13 or newer |
| **Processor** | ARM64 (arm64-v8a) | Snapdragon 8 Gen 1 / Dimensity 8000 or better |
| **GPU** | Vulkan 1.1 | Mali-G710 / Adreno 730 or better |
| **RAM** | 4 GB | 8 GB or more |
| **Storage** | ~6 GB (game files) | — |

Tested on the **Poco X7 Pro** (Dimensity 8400 Ultra, Mali-G720) and the **Poco F3** (Snapdragon 870, Adreno 650).

### 🖥️ PC

| | Minimum | Recommended |
|---|---|---|
| **System** | Windows 10 64-bit | Windows 11 |
| **Processor** | x86-64 with AVX | 4 cores or more |
| **Graphics card** | Vulkan 1.1 (up-to-date drivers) | GTX 1060 / RX 580 or better (2K and 4K: RTX 3060 / RX 6700 or better) |
| **RAM** | 4 GB | 8 GB or more |

## 💿 Game version (required)

The port was made for **one specific version** of the executable, the one from the **North American disc** 🇺🇸🇨🇦. The code was recompiled from this file, so what matters is that your `default.xex` is **identical**: check the hash below.

| Field | Value |
|---|---|
| Game | Naruto Shippuden: Ultimate Ninja Storm Generations (Xbox 360) |
| **Disc region** | **North America, NTSC-U** (`NA` folders in the data) |
| Title ID | `4E4D0842` |
| Media ID | `05438F06` |
| Executable version | `0.0.0.5` (base `0.0.0.5`) |
| Executable region lock | NTSC-U and NTSC-J (no PAL) |

| File | Size | SHA-1 | MD5 |
|---|---|---|---|
| `default.xex` | 11,120,640 bytes | `644359009af057b70fbdb0d48604222141416729` | `931f60becf8482617fefaf25ba23d856` |

<details>
<summary><b>How to check the hash</b></summary>

- **Windows (PowerShell):** `Get-FileHash default.xex -Algorithm SHA1`
- **Linux / macOS:** `sha1sum default.xex`
- **Android:** any "hash checker" app from the Play Store.

</details>

### Game folder structure

Extract the disc and copy **the entire folder** to your phone. It must contain:

```
Naruto Shippuden Ultimate Ninja Storm Generations/
├── default.xex        ← executable (must match the hash above)
├── nxeart
└── data/
    ├── cpk/           ← game data (CRI)
    ├── cpkAdx/        ← audio
    ├── save/
    ├── sound/
    ├── system/
    └── ui/
```

## 🚀 Installation

### Android

1. Download the **APK** from the [**Releases**](https://github.com/Masterllgod/naruto-storm-generations-port-nativo/releases/latest) page and install it. You may need to allow *"install apps from unknown sources"*.
2. Copy the game folder to your phone, for example `Internal storage/Games/Naruto Storm Generations`.
3. Open the app and tap **CHOOSE FOLDER** (**ESCOLHER PASTA**).
4. Grant **access to all files**: the game reads its data straight from the folder, without copying anything.
5. Choose the folder that contains `default.xex`.
6. Adjust the settings and tap **PLAY** (**JOGAR**) 🏜️

### 🖥️ PC (Windows)

1. Download the [**English Windows `.zip`**](windows/NarutoStormGenerations-v0.3.5-windows-x64-english.zip) and extract it to a folder. It is based on v0.3.5, the most recent PC build; the Portuguese original is in the [v0.3.5 release](https://github.com/Masterllgod/naruto-storm-generations-port-nativo/releases/tag/v0.3.5).
2. Open **`NarutoStormGenerations.exe`**.
3. Click **CHOOSE FOLDER** and pick the game folder, the one that contains `default.xex`. The app cannot open an `.iso`: extract it first.
4. Adjust the settings and click **PLAY**, or press Enter.

Settings, saves and the shader cache are stored in the folder where you extracted the port (`naruto.ini`, `data/`, `cache/`), not in the game folder.

> [!TIP]
> The first time each scene appears, the game compiles shaders and may stutter a little. After that they are already saved.

## ⚙️ Settings

| Option | What it does | Performance impact |
|---|---|---|
| **Resolution (Resolução) 360p / 480p** | Renders fewer pixels (480p is the default) | 🟢 More FPS: ideal for weaker phones |
| **Resolution 720p** | The Xbox 360's original resolution | ⚪ Medium |
| **Resolution 900p** | Nearly as sharp as 1080p with far fewer pixels (1600x900) | 🟡 A good balance for powerful phones |
| **Resolution 1080p** | Sharper image on the phone screen | 🟠 Slightly heavier |
| **Resolution 2K / 4K** | Renders 4x to 9x more pixels | 🔴 Much heavier |
| **FPS: 20 / 24 / 30** | Frames-per-second limit (30 is the game's own) | 🟢 20 and 24 give the device more headroom |
| **Screen (Tela): 16:9 / Stretch (Esticar)** | Keeps the original aspect ratio or stretches to fill the screen | ⚪ None |
| **Anti-aliasing (Antisserrilhado): FXAA / FXAA+** | Smooths jagged edges | 🟠 Slightly heavier |
| **Screen scaling (Escala na tela): FSR / CAS** | Upscales the image with more sharpness (AMD FidelityFX) | 🟠 Slightly heavier |
| **⚡ Performance mode (Modo desempenho)** | No shadows and no anti-aliasing, at the resolution you choose | 🟢 Lighter |
| **Brightness (Brilho): Normal / +1 / +2** | Brightens the midtones without blowing out whites or blacks | ⚪ None |
| **FPS panel (Painel de FPS)** | Shows FPS, resolution, CPU, GPU and RAM | ⚪ Almost none |
| **MAP (MAPEAR)** | Changes the buttons for **Controller 1** and **Controller 2** (optional) | ⚪ None |
| **GPU driver (Driver da GPU)** (Snapdragon only) | Uses the system driver or an imported **Turnip** driver (`.zip` in AdrenoTools format) | Depends on the device and driver |

> [!NOTE]
> If the FPS drops, turn on **⚡ Performance mode**, or use **Anti-aliasing: Off** and **Scaling: Normal** and lower the resolution.

## 🎮 Controls

- **Move:** touch the analog stick area (by default, the **left half** of the screen). The stick appears there and follows your finger.
- **Buttons:** a diamond just like the controller's (Y on top, X on the left, B on the right, A on the bottom), each with a colored letter badge (A green, B red, X blue, Y yellow), because the game's prompts say things like "press B".

| Button | In a fight |
|---|---|
| B (the largest) | Attack |
| A | Jump |
| X | Ninja tools |
| Y | Chakra |
| RT | Guard |
| LT | Substitution |
| LB / RB | Call supports |
| AWAKENING (DESPERTAR, 覚) | Right stick to the side (awakening) |
| JUTSU / OUGI (secret jutsu) / DASH (AVANÇO) shortcuts | Y B / Y Y B / Y A |
| D-pad ↑ ↓ ← → | Items |
| SELECT / START | Menu / pause |

- **Shadow emblem** (corner of the screen): tap it to open **Edit buttons** (**Editar botões**), where you drag the buttons ("Size" (**Tamanho**) with no button selected resizes them all at once; with one selected it resizes only that one), or to turn on **Touch + controller** (**Toque + controle**).
- **Physical controller:** Android-compatible Bluetooth and USB controllers are recognized automatically, and the on-screen buttons disappear while one is connected.
- **Two controllers:** the first to connect is player 1, the second is player 2. On the menu's **MAP** (**MAPEAR**) screen, choose **Controller 1** (**Controle 1**) or **Controller 2** (**Controle 2**) and tap an action to change that controller's button.

### 🖥️ PC

Xbox and PlayStation controllers work out of the box. On the keyboard:

| Key | Button | Key | Button |
|---|---|---|---|
| **W A S D** | Left stick | **Arrow keys** | Right stick |
| **I J K L** | D-pad | **Enter** / **Tab** | START / BACK |
| **Space** | A | **E** | B |
| **Q** | X | **F** | Y |
| **1** / **3** | LB / RB | **Z** / **C** | LT / RT |
| **Left / right Ctrl** | Press the sticks | **F11** / **Alt+Enter** | Fullscreen |

## ❓ Frequently asked questions

<details>
<summary><b>The game closes on launch / black screen</b></summary>

- Check that your `default.xex` matches the hash above.
- Check that the **access to all files** permission was granted.
- Check that the folder you chose is the one that contains `default.xex`, not a folder above it.
- If you changed the **GPU driver**, go back to **System** (**Sistema**).

</details>

<details>
<summary><b>Can I play at 60 FPS?</b></summary>

No. The original game counts time in frames, locked at 30 per second: at 60 it simply runs twice as fast. A stable 30 FPS is the same as on the Xbox 360.

</details>

<details>
<summary><b>Which Turnip driver should I use? Does it work on my Mali?</b></summary>

The **GPU driver** option only appears on **Snapdragon** (Adreno) phones: Turnip drivers are made for them. Import a `.zip` in AdrenoTools format from the menu itself. If the game closes with a new driver, the menu offers to go back to the system driver. On phones with a Mali GPU, the game always uses the system driver.

</details>

<details>
<summary><b>Does it work with the European (PAL) version or another disc?</b></summary>

The tested version is the **North American one (NTSC-U)**. The code was recompiled from that `default.xex`, so another disc only works if its `default.xex` is **identical** (same SHA-1 as in the table). If the hash is different, it does not work.

</details>

<details>
<summary><b>Does it work on 32-bit or x86 phones? What about Linux or macOS?</b></summary>

No. For now, only Android arm64-v8a and Windows x64.

</details>

<details>
<summary><b>Is the source code available?</b></summary>

No. This is a closed-source project. The open-source components it uses are listed below, with their respective licenses.

</details>

## 🙏 Credits

This project was only possible thanks to these open-source projects:

- [**XenonRecomp**](https://github.com/hedge-dev/XenonRecomp): static recompiler for PowerPC (Xbox 360)
- [**Xenia Canary**](https://github.com/xenia-canary/xenia-canary): Xbox 360 hardware reference and basis of the Vulkan backend
- [**SDL 3**](https://github.com/libsdl-org/SDL): windowing, input and audio
- [**FFmpeg**](https://ffmpeg.org): XMA audio decoding
- [**AMD FidelityFX FSR / CAS**](https://github.com/GPUOpen-Effects): scaling and sharpening
- [**AMD FidelityFX SDK**](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (MIT): optical flow and interpolation for frame generation
- [**libadrenotools**](https://github.com/bylaws/libadrenotools): custom GPU drivers on Android

The full licenses are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and also inside the app, under the **"Licenses"** (**"Licenças"**) link in the menu.

## ⚖️ Legal notice

This is a **non-profit** fan project with no connection to Bandai Namco, CyberConnect2, VIZ Media, Masashi Kishimoto or Microsoft. *Naruto* and *Naruto Shippuden: Ultimate Ninja Storm Generations* are trademarks and works of their respective owners.

The APK **does not include** any game files, videos, sounds or textures: you must have your own original copy. Do not ask for or share game files in the issues.

---

<div align="center">
Made with 🧡 and a lot of sand.
</div>
