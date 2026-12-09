# FLSUN Bontec Upgrade

A modification of my FLSUN delta 3D printer from a Bowden setup to a Bontec direct-drive extruder, re-flashed with Klipper, for more accurate and responsive printing.

![Type: Personal project](https://img.shields.io/badge/Type-Personal%20project-blue)
![Status: In use](https://img.shields.io/badge/Status-In%20use-brightgreen)
![Category: Embedded](https://img.shields.io/badge/Category-Embedded-purple)
![Klipper](https://img.shields.io/badge/Firmware-Klipper-B12F36)
![Mainsail](https://img.shields.io/badge/UI-Mainsail-D51F26)

![FLSUN Bontec Upgrade poster: from Bowden to direct drive](project_poster.png)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [File guide](#files)
- [Installation and setup](#setup)
- [Project photos](#photos)
- [Authors and contributions](#authors)
- [Future work](#future)

<a id="project-description"></a>
## 🎯 Project Description

My FLSUN delta printer originally used a **Bowden** extruder. The motor sits on the frame and pushes filament through a long tube to the hot end, and that long, springy filament path makes retractions and fine details imprecise.

I replaced it with a **direct-drive** extruder mounted on the print head. I designed and printed the parts needed to mount it, and re-flashed the printer to run **Klipper**.

<a id="operation"></a>
## ⚙️ How It Works

- **Before (Bowden):** a motor on the side of the frame feeds the filament through a long tube. The filament can compress and bend inside the tube, so the hot end reacts late to the extruder's commands.
- **After (direct drive):** the extruder is on the print head, right next to the hot end. The filament path is very short, so when the printer says "push" or "retract", the plastic responds almost immediately. The result is cleaner retractions and more accurate prints.
- **Klipper firmware:** a separate computer calculates the motion, and the printer board only executes the step pulses. The printer is controlled from a web interface (Mainsail), so G-code files are uploaded and printed from the browser.

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| Bontec direct-drive extruder | Pushes filament directly into the hot end | Installed it on the delta effector |
| Custom 3D-printed housing | Mounts the extruder and fan on the FLSUN SR effector | Designed and printed it ([`Housing_flsun_sr_v1.1.stp`](Housing_flsun_sr_v1.1.stp)) |
| Cable holder and base | Strain relief and routing for the new wiring | Designed and printed them (`Cable_holder.stl`, `base.stl`) |
| Klipper | Printer firmware | Re-flashed the existing printer board and configured it |
| Mainsail | Web interface for Klipper | Set it up to manage and start prints from the browser |
| G-code | Printer instructions | Learned the basics while tuning the new setup |

### 🔍 Engineering Spotlight: Re-flashing existing hardware with Klipper

**Why I used it:** a direct drive changes how the extruder behaves (gear ratio, retraction distances). I wanted firmware that I could reconfigure easily and control remotely.

**Implementation:** instead of buying a new controller, I **re-flashed the printer's existing board** with Klipper and connected it to a host running the Mainsail web interface. Extruder parameters now live in a text configuration that I can edit and reload from the browser, without recompiling any firmware.

<a id="files"></a>
## 📁 File Guide

| File or folder | Why open it? |
| --- | --- |
| [`Housing_flsun_sr_v1.1.stp`](Housing_flsun_sr_v1.1.stp) | Editable CAD (STEP) of the extruder housing |
| [`Housing_flsun_sr_v1.1.stl`](Housing_flsun_sr_v1.1.stl) | Ready-to-print housing |
| [`Cable_holder.stl`](Cable_holder.stl) | Cable holder for the print-head wiring |
| [`base.stl`](base.stl) | Base part |
| [`flsun_upgrade.txt`](flsun_upgrade.txt) | Useful links (Mainsail and Klipper video guides) |

<a id="setup"></a>
## 🚀 Installation and Setup

**Requirements:** FLSUN SR delta printer, a Bontec direct-drive extruder, a 3D printer to make the parts, and a host computer for Klipper + Mainsail.

1. **Prepare:** print `Housing_flsun_sr_v1.1.stl`, `Cable_holder.stl` and `base.stl`.
2. **Assemble:** remove the Bowden tube and the frame-mounted extruder. Mount the Bontec extruder in the printed housing on the effector, and route the wires through the cable holder.
3. **Configure:** flash Klipper to the printer board and install Mainsail on the host (see the links in `flsun_upgrade.txt`). Set the new extruder's steps and retraction values.
4. **Verify:** extrude a measured length of filament to calibrate the steps, then print a small test part and check retractions and detail.

<a id="photos"></a>
## 🖼️ Project Photos

![The upgraded print head with the direct-drive extruder printing parts](5819073343804608896.jpg)

*The upgraded print head at work: the extruder sits directly on the effector, just above the hot end.*

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** designed and printed the housing and accessories, assembled the upgrade, re-flashed the board with Klipper and set up Mainsail.

<a id="future"></a>
## 🔭 Future Work

- **Status:** the upgraded printer is still in regular use today, even though I now have a better printer.
- **What I learned:** how to re-flash and reuse existing hardware instead of replacing it, the basics of G-code, and how web interfaces can control machines through Klipper.
