---
title: Multiphase Clock Generation
date: 2025-09-05 10:36:32
tags:
categories:
- link
mathjax: true
---

![image-20260920211450423](mpcg/image-20260920211450423.png)



## MPG using DLL

> Z. Wang,.*Efficient and High-Performance Clocking Circuits for High-Speed Data Links*. 2022. Columbia University, PhD dissertation. *Academic Commons*,[[https://academiccommons.columbia.edu/doi/10.7916/g3f1-4e71](https://academiccommons.columbia.edu/doi/10.7916/g3f1-4e71)]

![image-20261017145847473](mpcg/image-20261017145847473.png)

Each delay stage is an inverter, so it shifts phase by $180^\circ$ (inversion) plus its delay $\tau$. The QDLL locks $\tau = T/8$ ($45^\circ$), so each stage shifts by $225^\circ$: $CKDL_0 \to CKDL_{225} \to CKDL_{90} \to CKDL_{315}$. 

$T/8$ is the shortest stage delay that keeps all 8 outputs on the $45^\circ$ grid (the others are $3T/8$, $5T/8$, $7T/8$), so the minimum inverter delay $\tau_{min}$ sets the maximum frequency: $\tau_{min} \le T/8$, i.e. $f \le 1/(8\tau_{min})$.



## MPG using Divider

> J. Q. Wang *et al*., "7.1 A 2.69pJ/b 212Gb/s DSP-Based PAM-4 Transceiver for Optical Direct-Detect Application in 5nm FinFET," *2024 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2024, pp. 123-125, doi: 10.1109/ISSCC49657.2024.10454275.

![image-20260922000536069](mpcg/image-20260922000536069.png)



---

---



<span style="color:white; background-color:black">ph\<0:3\> 4UI clock to oph\<0:15> 16UI clock</span>

![image-20260929210507026](mpcg/image-20260929210507026.png)



![div4_4to16_cir.drawio](mpcg/div4_4to16_cir.drawio.svg)





![div4_4to16.drawio](mpcg/div4_4to16.drawio.svg)



| D / Db | Retiming clock (rising edge) | Q | Qb |
|---|---|---|---|
| QP1 / QN1 | ph<0> | oph<4> | oph<12> |
| VOP1 / VON1 | ph<0> | oph<8> | oph<0> |
| QP2 / QN2 | ph<2> | oph<6> | oph<14> |
| VOP2 / VON2 | ph<2> | oph<10> | oph<2> |
| QP1 / QN1 | ph<3> | oph<3> | oph<11> |
| VOP1 / VON1 | ph<3> | oph<7> | oph<15> |
| QP2 / QN2 | ph<1> | oph<5> | oph<13> |
| VOP2 / VON2 | ph<1> | oph<9> | oph<1> |




---

---

<span style="color:white; background-color:black">ph\<0:3\> 4UI clock to oph\<0:7\> 8UI clock</span>

![image-20260929211324839](mpcg/image-20260929211324839.png)

![div2_4to8.drawio](mpcg/div2_4to8.drawio.svg)



---

<span style="color:white; background-color:black">ph\<0:1\> 2UI clock to oph\<0:3\> 4UI clock</span>

![div2to4_rt.drawio](mpcg/div2to4_rt.drawio.svg)



---

<span style="color:white; background-color:black">clock divide  by 2 only</span>

![div2_ret.drawio](mpcg/div2_ret.drawio.svg)





**Retiming functionality**

- **Jitter removal**: the DFF re-samples the divider output with the input clock, so output edges are timed by the clock, not by the divider. The jitter and delay variation accumulated in the divider latches and logic are removed; only the DFF's clock-to-Q jitter is added. This works only while the divider output meets the DFF setup time, the critical constraint here.
- **Glitch masking**: the divider latches are level-sensitive, so glitches during reset and at reset release show up on their outputs. The DFF is edge-triggered: its output changes only on a clock edge, so glitches between edges never reach the output.

Note: the divider latches must be reset. They form a feedback loop that powers up in a random state, which leaves the output polarity (and the phase order across parallel dividers) undefined. The retiming DFF needs no reset: it has no feedback, so it picks up the divider's state on the first clock edge. Leaving reset out also keeps the DFF fast.



---

<span style="color:white; background-color:black">PH\<0:7\> 8UI clock to OC\<0:15> 16UI clock</span>

![div2_8to16.drawio](mpcg/div2_8to16.drawio.svg)





---

> J. Im *et al*., "6.1 A 112Gb/s PAM-4 Long-Reach Wireline Transceiver Using a 36-Way Time-Interleaved SAR-ADC and Inverter-Based RX Analog Front-End in 7nm FinFET," *2020 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2020, pp. 116-118 [[https://sci-hub.ru/10.1109/ISSCC19947.2020.9063081](https://sci-hub.ru/10.1109/ISSCC19947.2020.9063081)]
>
> —, "A 112-Gb/s PAM-4 Long-Reach Wireline Transceiver Using a 36-Way Time-Interleaved SAR ADC and Inverter-Based RX Analog Front-End in 7-nm FinFET," in IEEE Journal of Solid-State Circuits, vol. 56, no. 1, pp. 7-18, Jan. 2021 [[https://sci-hub.ru/10.1109/JSSC.2020.3024261](https://sci-hub.ru/10.1109/JSSC.2020.3024261)]

<span style="color:white; background-color:black">**IQ-divide-by-6**</span>

![image-20261031202600846](mpcg/image-20261031202600846.png)



![IQ-divide-by-6 architecture and illustrative logic implementation](mpcg/iq_div6_circuit.drawio.svg)



![IQ-divide-by-6 startup and timing diagram](mpcg/iq_div6_timing.drawio.svg)

For the plotted startup example, reset is released before the first active edge of each path: I starts at $t=0$, and Q starts at $t=1.5T$. The reset-release instants are placed away from those edges; the plot omits propagation delay and recovery/removal timing. The output rising-edge order is

$$
\underbrace{I}_{0}\ \to\ \underbrace{Q}_{1.5T}\ \to\ \underbrace{\overline I}_{3T}\ \to\ \underbrace{\overline Q}_{4.5T}\ \to\ \underbrace{I}_{6T},
\qquad
\Delta\phi_{IQ}=360^\circ\frac{1.5T}{6T}=90^\circ.
$$



**for low jitter, I would add final retiming by CK/CKb.** The circuit I drew is the divider core: its ÷2 stage is clocked by the ÷3 output, so its output edges include delay variation from both stages.

A suitable extension uses **two retiming DFFs with complementary outputs**:

| Raw divider output → D | Retiming clock | Retimed outputs   |
| ---------------------- | -------------- | ----------------- |
| I-path output          | CK ↑           | `clk_i`, `clk_ib` |
| Q-path output          | CKb ↑          | `clk_q`, `clk_qb` |

Capture each raw output on the **next corresponding input-clock edge**, after it has settled. Both paths then acquire one input period of latency, preserving their **1.5T separation = 90°**. Retiming all four phases on the same clock polarity would lose that half-cycle spacing




## MPG using PI

> Y. Segal et al., "6.1 A 1.41pJ/b 224Gb/s PAM-4 SerDes Receiver with 31dB Loss Compensation," 2022 IEEE International Solid-State Circuits Conference (ISSCC), San Francisco, CA, USA, 2022, pp. 114-116 [[https://sci-hub.ru/10.1109/ISSCC42614.2022.9731794](https://sci-hub.ru/10.1109/ISSCC42614.2022.9731794)]
>
> A. Khairi *et al*., "A 1.41-pJ/b 224-Gb/s PAM4 6-bit ADC-Based SerDes Receiver With Hybrid AFE Capable of Supporting Long Reach Channels," in *IEEE Journal of Solid-State Circuits*, vol. 58, no. 1, pp. 8-18, Jan. 2023, doi: 10.1109/JSSC.2022.3211475.
>
> J. Kim *et al*., "Design of 224Gb/s DSP-Based Transceiver in CMOS Technology: Signal Integrity, Architecture, Circuits, and Packaging," *2024 IEEE Custom Integrated Circuits Conference (CICC)*, Denver, CO, USA, 2024, pp. 1-8 [[https://sci-net.xyz/10.1109/CICC60959.2024.10528970](https://sci-net.xyz/10.1109/CICC60959.2024.10528970)]



![image-20261030223532737](mpcg/image-20261030223532737.png)

![image-20261030235317479](mpcg/image-20261030235317479.png)

![image-20261031005135403](mpcg/image-20261031005135403.png)

<span style="background-color:yellow"> **TH2 to TH1 clock timing**</span>

![image-20261031005344387](mpcg/image-20261031005344387.png)



![pi_th1.drawio](mpcg/pi_th1.drawio.svg)

> Fig. 4(b) as drawn is missing an inversion on the Prev-PI input to the mux
>
> ![image-20261031090718588](mpcg/image-20261031090718588.png)



## MPG using ILO

> D. Pfaff *et al*., "7.3 A 224Gb/s 3pJ/b 40dB Insertion Loss Transceiver in 3nm FinFET CMOS," *2024 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2024, pp. 128-130, doi: 10.1109/ISSCC49657.2024.10454537
>
> Y. Tian *et al*., "A 28-nm 8–28-GHz Eight-Phase Clock Generator Using an Injection-Locked Dual-Feedback Ring Oscillator," in *IEEE Journal of Solid-State Circuits*, vol. 61, no. 1, pp. 47-62, Jan. 2026, doi: 10.1109/JSSC.2025.3613940

![image-20260921232848373](mpcg/image-20260921232848373.png)


*TODO* &#128197;

## MPG using Polyphase Filter (PPF)

![image-20261029221128795](mpcg/image-20261029221128795.png)


*TODO* &#128197;

## Multiplying Delay-Locked-Loop (MDLL)

*TODO* &#128197;






## delay line based Skew Correction 

> D. Pfaff *et al*., "7.3 A 224Gb/s 3pJ/b 40dB Insertion Loss Transceiver in 3nm FinFET CMOS," *2024 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2024, pp. 128-130, doi: 10.1109/ISSCC49657.2024.10454537

![image-20260921232817281](mpcg/image-20260921232817281.png)

![image-20260921233136817](mpcg/image-20260921233136817.png)



## phase interpolator based Skew Correction

> J. Q. Wang *et al*., "7.1 A 2.69pJ/b 212Gb/s DSP-Based PAM-4 Transceiver for Optical Direct-Detect Application in 5nm FinFET," *2024 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2024, pp. 123-125, doi: 10.1109/ISSCC49657.2024.10454275

![image-20260929204119295](mpcg/image-20260929204119295.png)


##  XOR-based Quadrature Phase Detector

> S. Chen et al., "A 4-to-16GHz inverter-based injection-locked quadrature clock generator with phase interpolators for multi-standard I/Os in 7nm FinFET," 2018 IEEE International Solid-State Circuits Conference - (ISSCC), San Francisco, CA, USA, 2018, pp. 390-39 [[https://sci-hub.red/storage/twin/6715/2bc891863e9eac1eb1670deb776ff04d/chen2018.pdf](https://sci-hub.red/storage/twin/6715/2bc891863e9eac1eb1670deb776ff04d/chen2018.pdf)]
>
> Z. Wang, Y. Zhang, Y. Onizuka and P. R. Kinget, "11.4 A High-Accuracy Multi-Phase Injection-Locked 8-Phase 7GHz Clock Generator in 65nm with 7b Phase Interpolators for High-Speed Data Links," *2021 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2021, pp. 186-188, [[https://sci-hub.ru/10.1109/ISSCC42613.2021.9365800](https://sci-hub.ru/10.1109/ISSCC42613.2021.9365800)]
>
> —, "Multi-Phase Clock Generation for Phase Interpolation With a Multi-Phase, Injection-Locked Ring Oscillator and a Quadrature DLL," in IEEE Journal of Solid-State Circuits, vol. 57, no. 6, pp. 1776-1787, June 2022, doi: 10.1109/JSSC.2021.3124486.
>
> —, "A Very High Linearity Twin Phase Interpolator With a Low-Noise and Wideband Delta Quadrature DLL for High-Speed Data Link Clocking," in IEEE Journal of Solid-State Circuits, vol. 58, no. 4, pp. 1172-1184, April 2023, [[https://sci-hub.ru/10.1109/JSSC.2022.3197061](https://sci-hub.ru/10.1109/JSSC.2022.3197061)]
>
> —. *Efficient and High-Performance Clocking Circuits for High-Speed Data Links*. 2022. Columbia University, PhD dissertation. *Academic Commons*,[[https://academiccommons.columbia.edu/doi/10.7916/g3f1-4e71](https://academiccommons.columbia.edu/doi/10.7916/g3f1-4e71)]
>
> Shaokang ZHAO, 2025, "Multi-Phase Clock Generator for High-Speed Wireline Systems," [[paper](https://yuegroup.hkust.edu.hk/sites/default/files/Thesis/1.Thesis/2.Mphil/Shaokang%20Thesis.pdf), [slides](https://yuegroup.hkust.edu.hk/sites/default/files/Thesis/2.Slides/2.Mphil/Shaokang_Zhao%20Slides.pdf)]
>

![image-20261013003403829](mpcg/image-20261013003403829.png)
$$
V_{ip}=\mathrm{XNOR}(CKD_0,CKD_{90})\qquad \qquad V_{in}=\mathrm{XNOR}(CKD_{45},\textcolor{red}{CKD_{315}})
$$

> The loop settles where $V_{ip} = V_{in}$ on average, i.e. at a stage delay $\tau = T/8$ ($45^\circ$). Each inverter stage adds $180^\circ$ of inversion, so it shifts phase by $225^\circ$.  (see [MPG using DLL](#mpg-using-dll)).

![image-20260917225735471](mpcg/image-20260917225735471.png)


<span style="color:white; background-color:black">complementary of mixers-based QPD</span>


![QPD_C-2026-09-29_10-38](mpcg/QPD_C-2026-09-29_10-38.png)

---

A natural approach is to compare

$$
\mathrm{XOR}(CKD_0,CKD_{90})+\mathrm{XOR}(CKD_{45},CKD_{135})
$$

against

$$
\mathrm{XNOR}(CKD_0,CKD_{90})+\mathrm{XNOR}(CKD_{45},CKD_{135})
$$

Its main limitation is that accurate phase detection relies on the input clocks having a 50% duty cycle.



---

> J. Im et al., "6.1 A 112Gb/s PAM-4 Long-Reach Wireline Transceiver Using a 36-Way Time-Interleaved SAR-ADC and Inverter-Based RX Analog Front-End in 7nm FinFET," 2020 IEEE International Solid-State Circuits Conference - (ISSCC), San Francisco, CA, USA, 2020, pp. 116-11 [[https://sci-hub.ru/10.1109/ISSCC19947.2020.9063081](https://sci-hub.ru/10.1109/ISSCC19947.2020.9063081)]
>
> —, "A 112-Gb/s PAM-4 Long-Reach Wireline Transceiver Using a 36-Way Time-Interleaved SAR ADC and Inverter-Based RX Analog Front-End in 7-nm FinFET," in IEEE Journal of Solid-State Circuits, vol. 56, no. 1, pp. 7-18, Jan. 2021 [[https://sci-hub.ru/10.1109/JSSC.2020.3024261](https://sci-hub.ru/10.1109/JSSC.2020.3024261)]


<span style="color:white; background-color:black">**duty cycle detection**</span>

It is important to note that any DCD in the output of the PI will translate into the IQ error at the output of the divide-by-6 block.

IQ correction of the 2.333-GHz clocks is carried out by adjusting the **duty cycle** after the PI

An **analog-style XOR detection** is used to generate an error voltage which after processing with a dynamic comparator is used as an input to a digital control algorithm

![image-20261020203940248](mpcg/image-20261020203940248.png)

![image-20261020003914033](mpcg/image-20261020003914033.png)

![qed4dcd](mpcg/qed4dcd.svg)

![dcd_IQ.drawio](mpcg/dcd_IQ.drawio.svg)

$$
\boxed{\text{SP} - \text{SN} = \text{1Lo} - \text{1Hi}}
$$

---

<span style="color:blue">The XOR output is typically low-pass filtered at ~50 MHz before being fed to the calibration comparator</span>


## calibration ADC based skew detection

> J. Q. Wang *et al*., "7.1 A 2.69pJ/b 212Gb/s DSP-Based PAM-4 Transceiver for Optical Direct-Detect Application in 5nm FinFET," *2024 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2024, pp. 123-125, doi: 10.1109/ISSCC49657.2024.10454275.

*TODO* &#128197;




## DCC & AC-coupled buffer

The amount of correction can be set by intentional injection of an *offset current* into the summing input node of INV, ***threshold-adjustable inverter***

> Note that the change to the threshold is ***opposite in direction*** to the change to INV
>
> increasing DC of input signal is equivalent to lower down the threshold of INV

![image-20241215233057176](mpcg/image-20241215233057176.png)



---

![image-20241216205525818](mpcg/image-20241216205525818.png)

voltage at *INV1* will increased by:
$$
\frac{\Delta V_{DAC} - \Delta {INV1}}{R_{DAC}} = \frac{\Delta {INV1} +A_0 \Delta {INV1}}{R_{F}}
$$
therefore
$$
\Delta {INV1} = \Delta V_{DAC} \cdot \frac{R_F}{R_F+(A_0+1)R_{DAC}} \approx  \Delta V_{DAC} \cdot \frac{R_F}{A_0R_{DAC}}
$$

> variable $R_{DAC}$ can be used to tweak tuning resolution & range

If $R_{DAC} = R_F$
$$
\Delta {INV1}\approx \frac{\Delta V_{DAC}}{A_0}
$$

---

> C. Menolfi *et al*., "A 112Gb/S 2.6pJ/b 8-Tap FFE PAM-4 SST TX in 14nm CMOS," *2018 IEEE International Solid-State Circuits Conference - (ISSCC)* [[https://sci-hub.se/https://doi.org/10.1109/ISSCC.2018.8310205](https://sci-hub.se/https://doi.org/10.1109/ISSCC.2018.8310205)],[[visual](https://picture.iczhiku.com/resource/eetop/shiGDYTDYikLlnXv.pdf)]
>
> M. A. Kossel *et al*., "8.3 An 8b DAC-Based SST TX Using Metal Gate Resistors with 1.4pJ/b Efficiency at 112Gb/s PAM-4 and 8-Tap FFE in 7nm CMOS," *2021 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2021[[https://sci-hub.se/10.1109/ISSCC42613.2021.9365784](https://sci-hub.se/10.1109/ISSCC42613.2021.9365784)]
>
> C. Menolfi *et al*., "A 28Gb/s source-series terminated TX in 32nm CMOS SOI," *2012 IEEE International Solid-State Circuits Conference*, San Francisco, CA, USA, 2012
>
> Bob Lefferts, Navraj Nandra. SNUG Israel 2007

![image-20251014215409535](mpcg/image-20251014215409535.png)

![image-20251014220640238](mpcg/image-20251014220640238.png)



---

> Casper B, O'Mahony F. Clocking analysis, implementation and measurement techniques for high-speed data links: A tutorial. IEEE Transactions on Circuits and Systems I: Regular Papers. 2009;56(1):17-39 [[https://people.engr.tamu.edu/spalermo/ecen689/clocking_analysis_hs_links_casper_tcas1_2009.pdf](https://people.engr.tamu.edu/spalermo/ecen689/clocking_analysis_hs_links_casper_tcas1_2009.pdf)]

![image-20240720073616597](mpcg/image-20240720073616597.png)

> Since duty-cycle error is *high frequency* component, the high-pass filter suppresses the duty-cycle error propagating to the output

![image-20240720005226736](mpcg/image-20240720005226736.png)

- The AC-coupling capacitor blocks the low-frequency component of the input
- The feedback resistor sets common mode voltage to the crossover voltage





## Pulse Width Jitter (PWJ)


> [[Spectre Tech Tips: Measuring Noise in Digital Circuits](https://community.cadence.com/cadence_blogs_8/b/cic/posts/spectre-tech-tips-measuring-noise-in-digital-circuits)]

**Pnoise sampled: Edge Delay mode** measures the noise defined by two edges. Both edges are defined by a threshold voltage and rising or falling edges, which measures the noise of the pulse itself and direct plot calculate the variation of the **pulse width**

*TODO* &#128197;



## Delay-Code Sweeps for Clock Skew Correction

To minimize clock phase transients, the segment bias voltages should remain continuous as the DAC switches between adjacent segments.



![swp-seq](mpcg/swp-seq.svg)

| $S_i$ | $S_{i+1}$ | C    | OFF  | ON   | SELECT | State   |
| ----- | --------- | ---- | ---- | ---- | ------ | ------- |
| 0     | 0         | X    | 1    | 0    | 0      | ON      |
| 1     | 0         | 0    | 1    | 0    | 0      | OFF     |
| 1     | 0         | 1    | 0    | 0    | 1      | SELECT  |
| 1     | 1         | X    | 1    | 0    | 0      | OFF     |
| 0     | 1         | X    |      |      |        | Invalid |

The Gray-coded output of the digital control block is converted into thermometer code $S_i$, which, together with the control input $C$, determines the operating state (OFF, ON, or SELECT). The input combination $S_i=0$ and $S_{i + 1} = 1$ is considered invalid


![dly_code_swp_timing.drawio](mpcg/dly_code_swp_timing.drawio.svg)


## reference

Nicola Da Dalt, Intel. ISSCC 2017 Forum: High-Performance Clock Generation and Distribution in Very-High-Speed Wireline Transceivers

Jri Lee, NTU. ISSCC 2017 Forum: Fully-Integrated Millimeter-Wave Clock Generation — From DC to 300GHz

Jihwan Kim,Intel, ISSCC 2023 Forum *F1.5: Circuit Designs for 200+Gb/s Electrical Transceivers*

Heng Zhang, Broadcom, ISSCC 2025 - Forum *F4.2: High-speed ADCs for 100Gbps+ Wireline Transceivers*

**H. Zhang**, D. Cui, J. Cao, and A.Momtaz, *"Phase Adjustment Scheme for Time-interleaved ADCs"*, United States Patent. US 9065464 B2. Issued Jun.23, 2015. [[https://patentimages.storage.googleapis.com/c1/11/1f/6fb830d08b710b/US9065464.pdf](https://patentimages.storage.googleapis.com/c1/11/1f/6fb830d08b710b/US9065464.pdf)]

**H. Zhang**, D. Cui,  and J. Cao, *"Clock Generator for Use in A Time-interleaved ADC and Methods for Use therewith"*, United States Patent. US 8902094 B1. Issued Dec.2, 2014. [[https://patentimages.storage.googleapis.com/c7/0b/73/74e61515ddffa2/US8902094.pdf](https://patentimages.storage.googleapis.com/c7/0b/73/74e61515ddffa2/US8902094.pdf)]

E-Hung Chen, MTK, ISSCC 2026 Forum *F2.3: State-of-the-Art 200+ Gb/s Electrical and Optical Interconnects*

---

Rhee, W. (2020). Phase-locked frequency generation and clocking : architectures and circuits for modern wireless and wireline systems. The Institution of Engineering and Technology

Bae, Woorham; Jeong, Deog-Kyoon: 'Analysis and Design of CMOS Clocking Circuits for Low Phase Noise' (Materials, Circuits and Devices, 2020)

rfinsights, Quadrature Phase Detector: passive mixer vs XOR gate [[https://www.rfinsights.com/concepts/quadrature-phase-detector-passive-mixer-vs-xor/](https://www.rfinsights.com/concepts/quadrature-phase-detector-passive-mixer-vs-xor/)]

—, multiphase clock generation technique: a brief look into the history and the latest [[https://www.rfinsights.com/synthesizer/multiphase-clock-generation-techniques/](https://www.rfinsights.com/synthesizer/multiphase-clock-generation-techniques/)]

—, phase rotator in serdes - every major topology, explained [[https://www.rfinsights.com/synthesizer/phase-rotator/](https://www.rfinsights.com/synthesizer/phase-rotator/)]

