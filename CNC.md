# Overview
This repository contains information about UCCNC from a begineer researching while installing a AXBB-E on a gantry router.

- [Overview](#overview)
- [CNC \& Components](#cnc--components)
  - [CNC](#cnc)
  - [Pendant](#pendant)
  - [Spindle + VFD](#spindle--vfd)
  - [Touch Probe](#touch-probe)
  - [VFD Settings](#vfd-settings)
  - [AXBB-E Schematics](#axbb-e-schematics)
- [UCCNC](#uccnc)
  - [Program](#program)
  - [Screensets](#screensets)
  - [Plugins](#plugins)
---

# CNC & Components
## CNC

[Bulkman Ultimate Bee Mechanical Kit](https://www.aliexpress.com/item/1005003778767537.html?spm=a2g0o.order_list.order_list_main.111.155f18022s9teN)
- 1000x1000mm
- 3N.m Closed-Loop stepper motors

## Pendant

[WHB04B-6](https://www.aliexpress.com/item/32866215829.html?spm=a2g0o.detail.0.0.730fJpTGJpTGLa&mp=1)

## Spindle + VFD

- G-penny 2.2kW, 220V, 400Hz, 2-pole, 80mm Spindle
- [HuanYang HY02D223B](https://www.aliexpress.com/item/1005004141428618.html?spm=a2g0o.detail.0.0.4753VxN3VxN3iC&mp=1) \
Manual here: [VFD Manual](manuals/HY01D523B-VFD-Manual.pdf)

## Touch Probe
<img link="https://www.aliexpress.com/item/1005003466415556.html?spm=a2g0o.order_list.order_list_main.95.155f18022s9teN" src="images/touchprobe.webp" width=200px>

## VFD Settings

- Really good info from Robert Olechowski [here](https://github.com/RobertOlechowski/Huanyang_VFD?tab=readme-ov-file).

My parameters see documentation [here](CNC/VFD%20parameters.txt).

## AXBB-E Schematics

CNC Drive Shop has pre-built cabinets and provide the schematics which helped me get started. \
https://www.shop.cncdrive.com/index.php?categoryID=113

Links to files: \
https://cncdrive.com/downloads/Sch_closedloop4axis.pdf \
https://cncdrive.com/downloads/Sch_closedloop5axis.pdf \
https://cncdrive.com/downloads/Controlbox_4AX__Scheme.pdf \
https://cncdrive.com/downloads/4ax_ACservo_schematics.pdf

### My Schematic & Layout

[Schematic](CNC/control_box/CNC%20Control%20Box-REV%201.pdf) \
[Layout](CNC/control_box/CNC%20Control%20Box%20Layout-REV%201.pdf)

