---
title: Resynchronization & metastability
date: 2025-08-14 21:11:08
tags:
categories:
- digital
mathjax: true
---



![image-20250814200158666](resync/image-20250814200158666.png)



![image-20250814185129279](resync/image-20250814185129279.png)



![image-20251211223949724](resync/image-20251211223949724.png)

> ![image-20251211224346954](resync/image-20251211224346954.png)



## MTBF Calculation

![image-20251210215011221](resync/image-20251210215011221.png)

![cassync_tr.drawio](resync/cassync_tr.drawio.svg)

> ![image-20251210213433116](resync/image-20251210213433116.png)





---

> Beer, Salomon & Priel, Michael & Dobkin, Rostislav & Kolodny, Avinoam. (2010). The Devolution of Synchronizers. Proceedings - International Symposium on Asynchronous Circuits and Systems. [[pdf](https://kolodny.net.technion.ac.il/files/2016/07/The-devolution-of-synchronizers-ASYNC-2010.pdf)]
>
> $T_W$, metastability window is defined differently among published paper
>
> ![image-20251209232205525](resync/image-20251209232205525.png)
>
> Some PDK provide $T_0$ and $\tau$ for the corresponding cascaded flip flop synchronizer stdcells
> $$
> \text{MTBF} = \frac{1}{T_W\times f_C\times f_D}\space \space \text{,where}\space\space T_W = T_0 e^{-T_r/\tau}
> $$
> and $T_r = T_C - T_{DLY} - T_{SU}$



---

> Synchronizers And Data FlipFlops are Different [[https://ee.usc.edu/async2015/web/wp-content/uploads/2015/03/S1_P4_ASYNC2015IndustrialPaperDFF.pdf](https://ee.usc.edu/async2015/web/wp-content/uploads/2015/03/S1_P4_ASYNC2015IndustrialPaperDFF.pdf)]

![image-20261219144119218](resync/image-20261219144119218.png)





## Ran Ginosar

> ISCAS 2008 tutorial:  Synchronization Circuits for Multiple Clock Domains SoCs

***Enter metastabilty***

![image-20260402210557862](resync/image-20260402210557862.png)



---

---

***Exit metastabilty***

![image-20260402211731588](resync/image-20260402211731588.png)



---

---

***MTBF (Mean Time Between Failures)***

![image-20260402211924586](resync/image-20260402211924586.png)

![image-20260402212255182](resync/image-20260402212255182.png)

![image-20260402212425616](resync/image-20260402212425616.png)

![image-20260402212648758](resync/image-20260402212648758.png)

![image-20260402211215546](resync/image-20260402211215546.png)

---

---

***MTBF of Many Synchronizers***

![image-20260402211014731](resync/image-20260402211014731.png)



## Synchronizer Characterization

> I. W. Jones, S. Yang and M. Greenstreet, "Synchronizer Behavior and Analysis," 2009 15th IEEE Symposium on Asynchronous Circuits and Systems, Chapel Hill, NC, USA, 2009 [[https://sci-hub.ru/10.1109/ASYNC.2009.8](https://sci-hub.ru/10.1109/ASYNC.2009.8)]
>
> Xprova. bisect-tau - EDA tool for characterizing the metastability resolution time constant (Tau) of bistable circuits [[https://github.com/xprova/bisect-tau](https://github.com/xprova/bisect-tau)]
>
> For *GNU Octave, version 8.4.0*, *ngspice-42 : Circuit level simulation program* @Ubuntu 24.04.3 LTS x86_64
>
> [[https://github.com/raytroop/bisect-tau](https://github.com/raytroop/bisect-tau)]

*TODO* &#128197;

![image-20251211232230119](resync/image-20251211232230119.png)






## DFF Simulation

![image-20250815012602436](resync/image-20250815012602436.png)

The typical flip-flops comprise master and slave latches and decoupling inverters.

In metastability, the voltage levels of nodes A and B of the *master latch* are roughly midway between logic 1 (VDD) and 0 (GND)

> *master latch* enter metastability


In fact, one popular definition says that if the output of a *flip-flop* changes later than the nominal clock-to-Q propagation delay, then the flip-flop must have been metastable


---

***sweep*** $\Delta t_{D \to \space \text{CK}}$

![image-20250815181257083](resync/image-20250815181257083.png)


---

***transient noise analysis*** @ $\Delta t_{D \to \space \text{CK}} = -3.444525p$

![image-20250815190341687](resync/image-20250815190341687.png)

> zoom out
>
> ![image-20250815190431960](resync/image-20250815190431960.png)

---



![image-20250815011210280](resync/image-20250815011210280.png)



> `Noise Seed`—Seed for the random number generator (used by the simulator to vary the noise sources internally). Specifying the *same seed* allows you to *reproduce* a previous experiment. The default value is `1`.




## Synchronizer effect – latency uncertainty

![image-20250814202542548](resync/image-20250814202542548.png)

## Reset Synchronizer

> [[https://vlsiuniverse.blogspot.com/2016/09/reset-synchronizer.html](https://vlsiuniverse.blogspot.com/2016/09/reset-synchronizer.html)]
>
> Clifford E. Cummings, Asynchronous & Synchronous Reset Design Techniques - Part Deux [[http://staff.ustc.edu.cn/~wyu0725/FPGA/snug_collection/2SNUG%20Design/Asynchronous%20and%20Synchronous%20Reset%20Design%20Techniques_ppt.pdf](http://staff.ustc.edu.cn/~wyu0725/FPGA/snug_collection/2SNUG%20Design/Asynchronous%20and%20Synchronous%20Reset%20Design%20Techniques_ppt.pdf)] [[https://trilobyte.com/pdf/CummingsSNUG2003Boston_Resets_rev1_2.pdf](https://trilobyte.com/pdf/CummingsSNUG2003Boston_Resets_rev1_2.pdf)]



The way most of the designs have been modelled needs asynchronous reset assertion and <span style="background-color:yellow">**synchronous de-assertion**</span>

![img](resync/reset_synchronizer.png)

![image-20261113111551243](resync/image-20261113111551243.png)

---

![image-20261219150117355](resync/image-20261219150117355.png)



---

![image-20261219151711889](resync/image-20261219151711889.png)



## Data Synchronizer

> [[https://vlsiuniverse.blogspot.com/2013/09/synchronization-schemes.html](https://vlsiuniverse.blogspot.com/2013/09/synchronization-schemes.html)]

![reset_data_synchronizer.drawio](resync/reset_data_synchronizer.drawio.svg)

**using `rst_sync_n` to reset all three data synchronizer stages is a standard, reasonable arrangement**, provided both synchronizers use the same `local_clk`. It implements **asynchronous reset assertion and synchronous reset deassertion**

![image-20261219150050082](resync/image-20261219150050082.png)



---

![image-20261219152359757](resync/image-20261219152359757.png)

![image-20261219152407298](resync/image-20261219152407298.png)

![image-20261219152417872](resync/image-20261219152417872.png)

## Recovery and Removal

![image-20261219202158430](resync/image-20261219202158430.png)

![image-20261219203611511](resync/image-20261219203611511.png)



## Clock Gating

> The Ultimate Guide to Clock Gating [https://anysilicon.com/the-ultimate-guide-to-clock-gating/ ](https://anysilicon.com/the-ultimate-guide-to-clock-gating/)

**Clock Gating** is defined as: "Clock gating is a technique/methodology to turn off the clock to certain parts of the digital design when not needed".

<span style="color:white; background-color:black">AND gate-based clock gating</span>

In *simplest form* a clock gating can be achieved by using an *AND gate* as shown in picture below

![clock gating](resync/AND-gate-based-clock-gating.png)

However, this simplest form of clock gating technique has some problem of generating **glitches** in the clock provide to the FF, which are not desirable.

![img](resync/Glitches-in-enable-gated-clock.png)

<span style="background-color:yellow">Glitches in enable/gated clock</span>



<span style="color:white; background-color:black">Latch based clock gating</span>

These glitches can be removed by introducing a negative edge triggered FF (assuming downstream FFs are positive edge) or low-level sensitive latch at the output of the clock enable signal.

![clock gating](resync/Latch-based-clock-gating.png)

This will make sure that any glitch in the clock enable signal will not be visible to the gated clock output. The Latch output will only be updated during the negative clock cycle and thus input to AND gate will be stable high.

![clock gating](resync/Glitch-Free-Gated-Clock.png)

<span style="background-color:yellow">Glitch Free Gated Clock</span>



![image-20261219195638933](resync/image-20261219195638933.png)



## reference

Yvain Thonnart, CEA-LIST. ISSCC2021 T8: On-Chip Interconnects: Basic Concepts, Designs and Future Opportunities

R. Ginosar, "Metastability and Synchronizers: A Tutorial," in IEEE Design & Test of Computers, vol. 28, no. 5, pp. 23-35, Sept.-Oct. 2011 [[https://webee.technion.ac.il/~ran/papers/Metastability-and-Synchronizers.IEEEDToct2011.pdf](https://webee.technion.ac.il/~ran/papers/Metastability-and-Synchronizers.IEEEDToct2011.pdf)] [[color](https://webee.technion.ac.il/~ran/papers/MetastabilitySynchronizersTutorialIEEEDT2011.pdf)]

Steve Golson. Synchronization and Metastability [[https://trilobyte.com/pdf/golson_snug14.pdf](https://trilobyte.com/pdf/golson_snug14.pdf)]

Kinniment, D. J. Synchronization and arbitration in digital systems. John Wiley & Sons Ltd (2007).

S. Beer, R. Ginosar, M. Priel, R. Dobkin and A. Kolodny, "The Devolution of Synchronizers," *2010 IEEE Symposium on Asynchronous Circuits and Systems*, Grenoble, France, 2010 [[pdf](https://kolodny.net.technion.ac.il/files/2016/07/The-devolution-of-synchronizers-ASYNC-2010.pdf)]

赵启林 klin, Metastability

Asad Abidi. ISSCC 2023: Circuit Insights "The CMOS Latch" [[https://youtu.be/sVe3VUTNb4Q&t=681](https://youtu.be/sVe3VUTNb4Q&t=681)]

Matt Venn. Inside a flip-flop: exploring metastability [[https://zerotoasiccourse.com/metastability/](https://zerotoasiccourse.com/metastability/)] [[https://github.com/mattvenn/flipflop_demo](https://github.com/mattvenn/flipflop_demo)]

Amr Adel Mohammady. Clock Domain Crossing [[linkedin](https://www.linkedin.com/posts/amradelm_clock-domain-crossing-all-parts-activity-7245373317526818816-tiO8?utm_source=share&utm_medium=member_desktop&rcm=ACoAAD-cuiIBDJ62eh9q3qTSSdslYXr-XMd8TGw)]

