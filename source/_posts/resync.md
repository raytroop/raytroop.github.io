---
title: Resynchronization & metastability
date: 2025-08-14 21:11:08
tags:
categories:
- digital
mathjax: true
---



<span style="background-color:yellow">*Only synchronize a signal **once** per clock domain*</span>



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



---

<span style="color:white; background-color:black">**DFF Simulation**</span>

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



---

<span style="color:white; background-color:black">**latency uncertainty effect**</span>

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



## Gray Encoder
> September 30, 2014 by EDN, Clock Domain Crossing Techniques & Synchronizers [[https://www.edn.com/synchronizer-techniques-for-multi-clock-domain-socs-fpgas/](https://www.edn.com/synchronizer-techniques-for-multi-clock-domain-socs-fpgas/)]
>
> SpyGlass® CDC Customer Training Release 5.1.0 [[https://www.myfpga.cn/zb_users/upload/2022/09/202209121662916142108366.pdf](https://www.myfpga.cn/zb_users/upload/2022/09/202209121662916142108366.pdf)]

**Gray encoding for multi bits signal (data coherency)**

In order to synchronize multi bit signal using 2 flip flop synchronizer method, only a single bit change must be guaranteed at a particular clock cycle. This can be achieved by **gray encoding**

![contenteetimes-images-01mdunn-ic-synctechf7](resync/contenteetimes-images-01mdunn-ic-synctechf7.webp)

![contenteetimes-images-01mdunn-ic-synctechf8](resync/contenteetimes-images-01mdunn-ic-synctechf8.webp)

![image-20261231200836462](resync/image-20261231200836462.png)



## Recirculation Mux Synchronizer

> December 24, 2007 by EDN, Understanding Clock Domain Crossing Issues [[https://www.edn.com/understanding-clock-domain-crossing-issues/](https://www.edn.com/understanding-clock-domain-crossing-issues/)]
>
> IN3160 IN4160 Metastability and Clock domain crossing [[https://www.uio.no/studier/emner/matnat/ifi/IN3160/v23/forelesninger/in3160-clock-domains.pdf](https://www.uio.no/studier/emner/matnat/ifi/IN3160/v23/forelesninger/in3160-clock-domains.pdf)]

**Problem**: Using 2DFF (double flopping) synchronizer for data wider than 1-bit may lead to functional error – Some bits arrive before others

![media-1071287-apafig7](resync/media-1071287-apafig7.webp)

<span style="background-color:yellow">***Data coherency** is lost in this case*</span>

**Solution**: A control signal **EN**, generated in the source domain is synchronized in the destination domain using a multi-flop synchronizer.

![image-20261219152417872](resync/image-20261219152417872.png)



![media-1071289-apafig8](resync/media-1071289-apafig8.webp)



![image-20261231190328484](resync/image-20261231190328484.png)



---



![image-20261231200558350](resync/image-20261231200558350.png)

![recirculation-mux-timing](resync/recirculation-mux-timing.svg)



---

<span style="color:white; background-color:black">**Enable Synchronizer**</span>

![image-20261231190256143](resync/image-20261231190256143.png)





## Edge-detecting Synchronizer

> F. Meddi, **notes on synchronizer** [[https://www.roma1.infn.it/~meddif/ElettronicaDigitale-MaterialeDidattico/note_su_sincronizzatore_191117.pdf](https://www.roma1.infn.it/~meddif/ElettronicaDigitale-MaterialeDidattico/note_su_sincronizzatore_191117.pdf)]
>
> Synchronization and Edge-detection [[https://www.doulos.com/knowhow/fpga/synchronization-and-edge-detection/](https://www.doulos.com/knowhow/fpga/synchronization-and-edge-detection/)]

synchronous notification of an asynchronous edge

![image-20261231202018576](resync/image-20261231202018576.png)

![img](resync/edge_detect.gif)





---

 combine the **edge-detecting synchronizer** with the **recirculation MUX synchroniz**

| `clk2` edge | C1   | C2   | RISE  | Operation     |
| ----------- | ---- | ---- | ----- | ------------- |
| E1          | 0    | 0    | 0     | Hold A        |
| E2          | 0    | 0    | 0     | Hold A        |
| E3          | 1    | 0    | **1** | **Capture B** |
| E4          | 1    | 1    | 0     | Hold B        |
| E5          | 1    | 1    | 0     | Hold B        |

![edge-detect-mux](resync/edge-detect-mux.svg)

![rising-edge](resync/rising-edge.svg)



## Pulse synchronizer

> F. Meddi, **notes on synchronizer** [[https://www.roma1.infn.it/~meddif/ElettronicaDigitale-MaterialeDidattico/note_su_sincronizzatore_191117.pdf](https://www.roma1.infn.it/~meddif/ElettronicaDigitale-MaterialeDidattico/note_su_sincronizzatore_191117.pdf)]
>
> Synchronizers & Clock Domain Crossing [[https://chipverify.com/digital-fundamentals/synchronizers-clock-domain-crossing](https://chipverify.com/digital-fundamentals/synchronizers-clock-domain-crossing)]

motivation: A one-cycle pulse from a fast domain can fall entirely between two edges of a slow clock and be missed.

![image-20261231231818629](resync/image-20261231231818629.png)

![Toggle synchronizer: a toggle flip-flop in the clk_a domain flips once per source pulse, the level passes through two clk_b flops and one more register, and an XOR of the last two samples produces one clk_b pulse per change, shown with waveforms](resync/8.6-toggle-synchronizer.svg)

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

N. Sharif, N. Ramzan, F. K. Lodhi, O. Hasan and S. R. Hasan, "Quantitative analysis of State-of-the-Art synchronizers: Clock domain crossing perspective," *2011 7th International Conference on Emerging Technologies*, Islamabad, Pakistan, 2011, pp. 1-6 [[https://sci-hub.ru/10.1109/ICET.2011.6048485](https://sci-hub.ru/10.1109/ICET.2011.6048485)]

N. H. E. Weste and D. M. Harris, *CMOS VLSI Design: A Circuits and Systems Perspective*, 4th ed. Boston, MA, USA: Addison-Wesley, 2011.
