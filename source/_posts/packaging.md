---
title: SerDes PCB and Packaging
date: 2022-11-20 15:22:56
tags:
categories:
- dfm
mathjax: true
---



## Copper Pillar Bump vs Solder bump

> Copper Electroplating Fundamentals [[https://insulectro.com/wp-content/uploads/2022/02/Copper-pillar-electroplating-tutorial-Whitepaper-2.0.pdf](https://insulectro.com/wp-content/uploads/2022/02/Copper-pillar-electroplating-tutorial-Whitepaper-2.0.pdf)]
>

**Cu-pillar bumping** is a next-generation flip chip interconnection between chip & packages, especially for fine pitch applications

![img](packaging/pic_Cu-pillarBumping_01.svg)

![img](packaging/pic_Cu-pillarBumping_02.svg)

- On the wafer end, comparing to solder bump, cu-pillar bump provides the advantage of fine pitch; the die size can be reduced about 5~10%. 

- On the package end, the substrate layer can be reduced from 6 layers to 4 layers by fine pitch and bump on trace process and using simplified substrate process. 



![image-20250613233806417](packaging/image-20250613233806417.png)

![image-20261115162008427](packaging/image-20261115162008427.png)

Conventional <span style="background-color:yellow">**C4 (Controlled Collapse Chip Connection)**</span> bumping uses solder bumps rather than copper pillars

![image-20261115163740850](packaging/image-20261115163740850.png)



## Packaging Substrate

> Glass Core Substrate Sector Research: Part 2 [[https://aaig.substack.com/p/glass-core-substrate-sector-research-c2b](https://aaig.substack.com/p/glass-core-substrate-sector-research-c2b)]
>
> Glass Core Substrate [[https://eps.ieee.org/wp-content/uploads/2025/11/Glass_Substrates_Adv_Substrates_TC_UPDATED_Nov25.pdf](https://eps.ieee.org/wp-content/uploads/2025/11/Glass_Substrates_Adv_Substrates_TC_UPDATED_Nov25.pdf)]
>

![img](packaging/https%253A%252F%252Fsubstack-post-media.s3.amazonaws.com%252Fpublic%252Fimages%252F4daebd0e-2c38-4d93-921d-23c94c189380_1024x576.jpeg)

<span style="color:white; background-color:black">**Organic-core substrate, Glass-core substrate**</span>

![image-20261115163141057](packaging/image-20261115163141057.png)

![image-20261115164335318](packaging/image-20261115164335318.png)



---

> K. Thasari et al., "A 280-mW, 112-Gb/s PAM-4/NRZ Transceiver for Low-Power IOs in 5-nm FinFET Technology," in IEEE Journal of Solid-State Circuits, doi: 10.1109/JSSC.2026.3743919

<span style="background-color:yellow">silicon die: **bump-to-bump**</span>

<span style="background-color:yellow">package: **ball-to-ball**</span>

![image-20261126212718110](packaging/image-20261126212718110.png)

```mermaid
flowchart LR
    A["Bump (Silicon Die) @ TX"] --> B["Ball @TX Package (3dB)"]
    B --> C["Channel (24dB)"]
    C --> D["Ball @RX Package (3dB)"]
    D --> E["Bump (Silicon Die) @ RX"]

```



## Keep-out Zone (KOZ) Layout Rules for HD MIM Capacitor

![image-20261115160859736](packaging/image-20261115160859736.png)

![image-20261115161322993](packaging/image-20261115161322993.png)



## reference

M. Swaminathan and A. E. Engin, *Power Integrity Modeling and Design for Semiconductors and Systems*. Pearson, 2007

R. Tummala, *Fundamentals of Device & Systems Packaging*, 2nd ed. McGraw Hill Education, 2020

J. H. Lau and K.-N. Chiang, Cu-Interconnects, Glass, and AI-Assisted Simulation for Chiplets and Heterogeneous Integration. Singapore: Springer, 2026

socionextus, 224G / 448Gbps High‑Speed SerDes Realistic Package Design Analysis [[pdf](https://socionextus.com/wp-content/uploads/2026/02/Socionext-Whitepaper_Package-Analysis-for-224G-448Gbps-High%E2%80%91Speed-SerDes-1.pdf)]

DesignWare Cores SERDES PCB and Packaging Design Guide Application Note, 2020
