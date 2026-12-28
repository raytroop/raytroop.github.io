---
title: SerDes PCB and Packaging
date: 2022-11-20 15:22:56
tags:
categories:
- sipi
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

## Ferrite Beads

> Basic Characteristics of Ferrite Beads and Inductors and Noise Countermeasures Using Them [[https://techweb.rohm.com/product/circuit-design/nowisee/8138/](https://techweb.rohm.com/product/circuit-design/nowisee/8138/)]
>
> AN-1368: Ferrite Bead Demystified [[https://www.analog.com/en/resources/app-notes/an-1368.html](https://www.analog.com/en/resources/app-notes/an-1368.html)]
>
> Zachariah Peterson |  Created: June 29, 2017  |  Updated: July 16, 2025, *How Do Ferrite Beads Work and How Do You Choose the Right One?* [[https://resources.altium.com/p/how-do-ferrite-beads-work-and-how-do-you-choose-right-one](https://resources.altium.com/p/how-do-ferrite-beads-work-and-how-do-you-choose-right-one)]

A ferrite bead is preferred over a standard inductor for noise suppression because it turns high-frequency noise into heat rather than storing and reflecting it, which prevents circuit ringing and resonance


![how-do-ferrite-beads-work-and-how-do-you-choose-right-one](packaging/how-do-ferrite-beads-work-and-how-do-you-choose-right-one.jpg)

Ferrite beads are used as a passive low-pass filter by **dissipating radio frequency (RF) energy as heat by design**


## Keep-out Zone (KOZ) Layout Rules for HD MIM Capacitor

![image-20261115160859736](packaging/image-20261115160859736.png)

![image-20261115161322993](packaging/image-20261115161322993.png)



## AC Coupling Capacitor

> Jim Choate (Senior Hardware Engineer at Intel Corporation), Board Design Guidelines for PCI Express® Architecture 2005
>
> Casey Morrison Chief Product Officer, Astera Labs, Design Considerations for PCIe® 6.0 Retimers 2023

<span style="background-color:yellow">**captive channel**</span>

![image-20261225231440291](packaging/image-20261225231440291.png)

![image-20261225231852266](packaging/image-20261225231852266.png)

![image-20261225232137492](packaging/image-20261225232137492.png)

![image-20261225234252771](packaging/image-20261225234252771.png)



## Bypass/Decoupling Capacitor

<span style="color:white; background-color:black">**Bypassing — current domain**</span>

According to current division, the transient current drawn from the upstream supply is

$$
I_s=\frac{Z_C}{Z_s+Z_C}I_{\mathrm{load}}
$$

At frequencies where $|Z_C|\ll |Z_s|$

$$
I_s\approx 0,\qquad I_{C,\mathrm{discharge}}\approx I_{\mathrm{load}}
$$

The capacitor supplies the transient current locally, **bypassing the inductive power delivery path**.

![image-20260125205518872](packaging/image-20260125205518872.png)

![image-20260125205941736](packaging/image-20260125205941736.png)

![image-20260125211108504](packaging/image-20260125211108504.png)

<span style="color:white; background-color:black">**Decoupling — voltage domain**</span>

The supply voltage disturbance induced by load switching is

$$
\Delta V_{\mathrm{DD}} =-(Z_s\parallel Z_C)\Delta I_{\mathrm{load}}
$$

Therefore, reducing the PDN impedance suppresses supply voltage fluctuations and reduces noise coupling to other circuits sharing the supply



![image-20250705175343498](packaging/image-20250705175343498-1751987296814-46.png)

<span style="background-color:yellow">**Both effects originate from the same capacitor**</span>



---

> Zachariah Peterson |  Created: April 5, 2020  |  Updated: September 25, 2020, *Decoupling Capacitor and Bypass Placement Guidelines* [[https://resources.altium.com/p/bypass-and-decoupling-capacitor-placement-guidelines#decoupling-capacitor-design-guidelines](https://resources.altium.com/p/bypass-and-decoupling-capacitor-placement-guidelines#decoupling-capacitor-design-guidelines)]

<span style="color:white; background-color:black">**Decoupling Capacitor and Bypass Placement**</span>

Capacitors intended for high-frequency decoupling should be placed as close as practicable to the package power and ground pins to **minimize current-loop inductance and preserve their high-frequency effectiveness**

![image-20261226002958497](packaging/image-20261226002958497.png)

<span style="color:blue">So why would we use smaller capacitors for high-frequency bypassing?</span>

<span style="background-color:yellow">The answer lies in **parasitic inductance and series resonance** — **A smaller capacitance shifts the minimum impedance toward higher frequencies**, assuming identical ESL</span>

Impedance of a real capacitor, including ESR and ESL,

$$
Z(j\omega)=R_{\mathrm{ESR}} +j\left(\omega L_{\mathrm{ESL}}-\frac{1}{\omega C}\right)
$$

Its impedance magnitude is

$$
|Z|=\sqrt{R_{\mathrm{ESR}}^2+ \left(\omega L_{\mathrm{ESL}}-\frac{1}{\omega C}\right)^2}
$$

The minimum impedance occurs when the capacitive and inductive reactances cancel each other.

$$
\omega L_{\mathrm{ESL}}=\frac{1}{\omega C}
$$

Therefore,

$$
\boxed{f_{\mathrm{SRF}}=\frac{1}{2\pi\sqrt{L_{\mathrm{ESL}}C}}}
$$

At resonance,

$$
|Z|_{\min}=R_{\mathrm{ESR}}
$$

Due to the parasitic inductance in the above circuit model, a bypass capacitor should be placed as closely as possible to the power and ground pins to minimize these inductances

![image-20261226003458179](packaging/image-20261226003458179.png)



## Bends and Small Serpentines

> Mohammad Abu Khater, ISCAS2019 tutorial: High-Performance Printed Circuit Boards (PCBs)
>
> Eric Bogatin, Should You Avoid 90-Degree Corners in PCB Traces? [[https://www.quilter.ai/blog/90-degree-corners-pcb-traces](https://www.quilter.ai/blog/90-degree-corners-pcb-traces)]
>
> Jim Choate (Senior Hardware Engineer at Intel Corporation), Board Design Guidelines for PCI Express® Architecture 2005

![image-20260923225838811](packaging/image-20260923225838811.png)

![image-20261226000203510](packaging/image-20261226000203510.png)



## Package Design Consideration for On-Chip Inductor

> DesignWare Cores SERDES PCB and Packaging Design Guide Application Note, 2021 [[https://bbs.eetop.cn/thread-932165-1-1.html](https://bbs.eetop.cn/thread-932165-1-1.html)]
>
> dwc_pcie7phy_tsmc3pff_x4ns_databook.pdf PHY Version: 1.05a February 23, 2026 [[https://bbs.eetop.cn/thread-1004193-1-1.html](https://bbs.eetop.cn/thread-1004193-1-1.html)]

 study of the impact of a metal plane on an on-chip inductor

![image-20261226010414008](packaging/image-20261226010414008.png)

![image-20261226010300721](packaging/image-20261226010300721.png)

---

Signals may be routed beneath an on-chip inductor on deeper substrate layers, provided that a GND or VPH shield separates the inductor from the signal traces

![image-20261226011548202](packaging/image-20261226011548202.png)



## reference

M. Swaminathan and A. E. Engin, *Power Integrity Modeling and Design for Semiconductors and Systems*. Pearson, 2007

Zhang, H., Krooswyk, S., & Ou, J. (2015). High speed digital design: Design of high speed interconnects and signaling. Morgan Kaufmann, Elsevier

Bogatin, E. (2018). *Signal and power integrity, simplified*. Prentice Hall. [[pdf](https://www.oldfriend.url.tw/article/SI_PI_book/Signal%20and%20Power%20Integrity%20-%20Simplified_2nd_Eric%20Bogatin_Prentice%20Hall%20PTR_2010.pdf)]

R. Tummala, *Fundamentals of Device & Systems Packaging*, 2nd ed. McGraw Hill Education, 2020

J. H. Lau and K.-N. Chiang, Cu-Interconnects, Glass, and AI-Assisted Simulation for Chiplets and Heterogeneous Integration. Singapore: Springer, 2026

socionextus, 224G / 448Gbps High‑Speed SerDes Realistic Package Design Analysis [[pdf](https://socionextus.com/wp-content/uploads/2026/02/Socionext-Whitepaper_Package-Analysis-for-224G-448Gbps-High%E2%80%91Speed-SerDes-1.pdf)]

DesignWare Cores SERDES PCB and Packaging Design Guide Application Note, 2021 [[https://bbs.eetop.cn/thread-932165-1-1.html](https://bbs.eetop.cn/thread-932165-1-1.html)]
