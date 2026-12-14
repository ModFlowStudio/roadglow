<div align="center">

<img src="docs/img/icon.png" width="110" alt="RoadGlow icon">

# RoadGlow

**Path lines for Euro Truck Simulator 2**

Free · Windows 10 and 11 · ETS2 1.62

[![Version](https://img.shields.io/github/v/release/ModFlowStudio/roadglow?color=e0a22a&label=version)](https://github.com/ModFlowStudio/roadglow/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ModFlowStudio/roadglow/total?color=e0a22a&label=downloads)](https://github.com/ModFlowStudio/roadglow/releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-2b2f3a)

### [Download the latest version](https://github.com/ModFlowStudio/roadglow/releases/latest)

[Русский](README.md) · [Website](https://modflowstudio.com/en/) · [Telegram](https://t.me/ModFlowStudio) · [Discord](https://discord.gg/3wq4sZv55w) · [Support the project](https://donatepay.ru/don/ModFlowStudio)

</div>

---

RoadGlow shows on the road itself where your truck is going. The glowing lines are drawn inside the game: in the cab, on outside cameras and in the mirrors. No ReShade, overlays or other programs.

<p align="center">
  <img src="docs/img/promo.jpg" alt="RoadGlow">
</p>

## What it does

- **Navigator route:** a soft line along your lane, up to 230 metres ahead.
- **Path from the wheel:** where the wheels of the truck and trailer will go as you are steering.
- **Reversing:** colour distance zones like a reversing camera: red, amber, green. Pulsing red warns that the trailer is about to jackknife.
- **Coupling:** the lines help you back up to a trailer.
- **In-game settings panel** (Ctrl+Alt+T): colours, brightness, width, what to show, Russian and English.

| Route from the cab | Driving forward |
|---|---|
| ![](docs/img/route.jpg) | ![](docs/img/forward.jpg) |
| **Reversing** | **With a trailer** |
| ![](docs/img/reverse.jpg) | ![](docs/img/trailer-forward.jpg) |
| **Reversing with a trailer** | **Coupling** |
| ![](docs/img/trailer-reverse.jpg) | ![](docs/img/coupling.jpg) |

## Settings panel

<p align="center">
  <img src="docs/img/panel-en.jpg" width="340" alt="Settings panel">
</p>

## Requirements

- Windows 10 or 11, 64 bit.
- Euro Truck Simulator 2, version **1.62**, DirectX 11.
- Single player only. Do not use with TruckersMP. American Truck Simulator is not supported.

## Install

1. Close the game.
2. Download `RoadGlow_Setup.exe` from **Assets** of the [latest release](https://github.com/ModFlowStudio/roadglow/releases/latest) and run it.
3. The setup finds the game by itself, on any disk. If it does not, press Browse and pick the game folder. Press Install.
4. Start the game and press OK on the SDK question (the game asks this at every start).

**Keys:** Ctrl+Alt+T — settings panel, Ctrl+Alt+L — lines on or off.

**Uninstall:** run the same file and press Remove.

## FAQ

**Windows warns about the setup. Is it a virus?**
No. The warning appears because the program has no paid publisher signature. Press "More info" and "Run anyway". You can check the file on VirusTotal.

**The game updated and the route line is gone. What now?**
The route depends on the game version. Wait for a mod update.

**What does the mod put into the game?**
Two files in `bin\win_x64\plugins`: the mod `roadglow.dll` and licence texts. Settings are in `Documents\RoadGlow`. The mod only reads the camera and route from the game and changes nothing.

**Found a bug?**
Write in [Discord](https://discord.gg/3wq4sZv55w), attach a screenshot and `Documents\RoadGlow\roadglow.log`.

## Licence

The source code is closed; this repository holds only the description and ready setups. All rights belong to ModFlow Studio. The mod is free for personal use. It may be passed on only as the unchanged setup with a link to this page. Selling it, presenting it as your own, taking it apart, changing it or publishing changed copies is not allowed without written permission of the authors.

---

<sub>RoadGlow is not affiliated with SCS Software, Valve (Steam) or TruckersMP. Game and service names belong to their owners. © ModFlow Studio.</sub>
