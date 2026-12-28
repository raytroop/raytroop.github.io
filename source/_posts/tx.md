---
title: Wireline Transmitter
date: 2025-06-07 08:33:38
tags:
categories:
- link
mathjax: true
---



![image-20261024112822262](tx/image-20261024112822262.png)

## Analog-based TX vs. DSP/DAC TX

![image-20261001085907790](tx/image-20261001085907790.png)





## SST vs. CML Driver

> Z. Toprak-Deniz et al., "A 128-Gb/s 1.3-pJ/b PAM-4 Transmitter With Reconfigurable 3-Tap FFE in 14-nm CMOS," in IEEE Journal of Solid-State Circuits, vol. 55, no. 1, pp. 19-26, Jan. 2020 [[https://sci-hub.st/10.1109/JSSC.2019.2939081](https://sci-hub.st/10.1109/JSSC.2019.2939081)]
>
> Design Challenges Of High-Speed Wireline Transmitters [[https://semiengineering.com/design-challenges-of-high-speed-wireline-transmitters/](https://semiengineering.com/design-challenges-of-high-speed-wireline-transmitters/)]

![image-20261024001902143](tx/image-20261024001902143.png)

![image-20260531080813258](tx/image-20260531080813258.png)


The source-series terminated (SST) drivers are more power-efficient than their current mode logic (CML) counterparts due to their lower termination power

differential output amplitude

$$
V_{ad,SST} = \frac{V_{DD}}{4R_T}\cdot 2R_T = \boxed{I_{DD}\cdot 2R_T} \qquad V_{ad,CML} = \frac{I_{DD}}{4}\cdot 2R_T = \boxed{\frac{1}{4} I_{DD}\cdot 2R_T}
$$

To achieve the same differential output amplitude, CML topologies consume $4$ times the current of SST topologies

<span style="background-color:yellow">**Differential Termination, Single-Ended Termination**</span>

![image-20261215221408536](tx/image-20261215221408536.png)

![image-20261215221419386](tx/image-20261215221419386.png)

---

![image-20240825194548697](tx/image-20240825194548697.png)

Current mode drivers become power competitive at very high data rates

- <span style="background-color:yellow">Dynamic power consumption **scales with frequency** $\Longrightarrow$ SST drivers lose power advantage</span>







## Serialization Approaches

> Z. Toprak-Deniz et al., "A 128-Gb/s 1.3-pJ/b PAM-4 Transmitter With Reconfigurable 3-Tap FFE in 14-nm CMOS," in IEEE Journal of Solid-State Circuits, vol. 55, no. 1, pp. 19-26, Jan. 2020 [[https://sci-hub.st/10.1109/JSSC.2019.2939081](https://sci-hub.st/10.1109/JSSC.2019.2939081)]



 ***triple-stacked 4:1 n-type MUX***

![image-20260530063153678](tx/image-20260530063153678.png)

![tripstack4to1MUX.drawio](tx/tripstack4to1MUX.drawio.svg)

<span style="color:white; background-color:black">**2-1 mux timing**</span>

![mux2-1_timing.drawio](tx/mux2-1_timing.drawio.svg)

The circuit alone does not fix the bit order. It depends on which clock edge arrives first:

- **First edge rising:** the a-flop captures first, and the output is a₀, b₀, a₁, b₁, …
- **First edge falling:** the b-flop captures first, and the output is b₀, a₀, b₁, a₁, …



![mux2-1_serializer_timing.drawio](tx/mux2-1_serializer_timing.drawio.svg)

The inverter chain sets the hold margin at the mux

- The first two inverters delay the flop clocks behind the select, so each flop updates only after the mux has switched away from it

- The third inverter mainly provides the inverted clock for the b-flop, and it adds a little extra hold margin to that path

Because t_su + t_hd ≈ T/2, every bit of delay added for hold comes out of setup. The chain should therefore be just long enough to guarantee **positive hold margin** across PVT.



<span style="color:white; background-color:black">**divider latch timing**</span>

![div2_mux_retime_latch.drawio](tx/div2_mux_retime_latch.drawio.svg)

The clk_d inverters set where the latch's transparent window sits inside di's stable window:

- d_div is the delay from the clk edge to di changing: t_inv + t_cq,FF + t_mux,sel.
- d_c is the delay of the clk_d path: 2·t_inv, plus the latch's internal delay.

From those:

t_hd ≈ d_div <span style="background-color:yellow">− d_c</span>
 t_su ≈ T/2 <span style="background-color:yellow">+d_c</span> − d_div

The sum is fixed at T/2, so **adding clk_d delay buys setup by spending hold, and removing it does the reverse**. The window is centred (t_su = t_hd = T/4) when d_c ≈ d_div − T/4



<span style="color:white; background-color:black">**Two latches**</span>

![two_latch_half_period_shift_1.drawio](tx/two_latch_half_period_shift_1.drawio.svg)





## 1-UI Data Stagger

> C. Menolfi *et al*., "6.2 A 112Gb/S 2.6pJ/b 8-Tap FFE PAM-4 SST TX in 14nm CMOS," *2018 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2018, pp. 104-106 [[https://sci-hub.ru/10.1109/ISSCC.2018.8310205](https://sci-hub.ru/10.1109/ISSCC.2018.8310205)]
>
> Z. Toprak-Deniz *et al*., "6.6 A 128Gb/s 1.3pJ/b PAM-4 Transmitter with Reconfigurable 3-Tap FFE in 14nm CMOS," *2019 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2019, pp. 122-124 [[https://sci-hub.ru/10.1109/ISSCC.2019.8662479](https://sci-hub.ru/10.1109/ISSCC.2019.8662479)]
>
> —, "A 128-Gb/s 1.3-pJ/b PAM-4 Transmitter With Reconfigurable 3-Tap FFE in 14-nm CMOS," in *IEEE Journal of Solid-State Circuits*, vol. 55, no. 1, pp. 19-26, Jan. 2020 [[https://sci-hub.ru/10.1109/JSSC.2019.2939081](https://sci-hub.ru/10.1109/JSSC.2019.2939081)]
>
> T. O. Dickson *et al*., "C3.2 A 72GS/s, 8-bit DAC-based Wireline Transmitter in 4nm FinFET CMOS for 200+Gb/s Serial Links," *2022 IEEE Symposium on VLSI Technology and Circuits (VLSI Technology and Circuits)*, Honolulu, HI, USA, 2022, pp. 28-29 [[https://sci-hub.ru/10.1109/VLSITechnologyandCir46769.2022.9830421](https://sci-hub.ru/10.1109/VLSITechnologyandCir46769.2022.9830421)]
>
> —, "A 72-GS/s, 8-Bit DAC-Based Wireline Transmitter in 4-nm FinFET CMOS for 200+ Gb/s Serial Links," in *IEEE Journal of Solid-State Circuits*, vol. 58, no. 4, pp. 1074-1086, April 2023, doi: 10.1109/JSSC.2022.3228632



a.k.a <span style="background-color:yellow">**Phase Aligner**</span>, <span style="background-color:yellow">**Tap Delay Generator**</span>

![image-20261001080205374](tx/image-20261001080205374.png)





---



![image-20261001151432789](tx/image-20261001151432789.png)



![quarter_rate_1ui_stagger.drawio](tx/quarter_rate_1ui_stagger.drawio.svg)

**D4'<0>** is launched by the **C4 0°** rising edge, **<1> by 90°**, **<2> by 180°** and **<3> by 270°**

**Why the chains have 2, 3, 3 and 4 latches:** 

- each latch passes data on to the next latch to open. That hop can only be **1 UI (a 90° step)** or **2 UI (a 180° step)**
- the **first 0°** latch opens at **2 UI**, and the outputs must launch at **4, 5, 6 and 7 UI.** 
  - one hop for <0> (**+2**) 
  - two for <1> (**+1 +2**)
  - two for <2> (**+2 +2**)
  - three for <3> (**+1 +2 +2**)

These match the slide's chains, which are the shortest possible for those targets

The two hop types also have different margins, which ties back to the earlier figures:

- **90° hop:** the input changes in the middle of the next latch's hold phase, so setup and hold are both about 1 UI.
- **180° hop:** this is the master–slave case. The input changes right after the next latch closes, so hold margin is only clock-to-Q, while setup gets 2 UI





---



![image-20261004170946701](tx/image-20261004170946701.png)

a **tap delay generator** retime the incoming data and provide **1-UI-staggered quarter-rate data (D0-D3)**

![image-20261004184022619](tx/image-20261004184022619.png)

![tap_delay_gen_fig9-Fig. 9 as drawn (7 latches).drawio](tx/tap_delay_gen_fig9-Fig.%209%20as%20drawn%20(7%20latches).drawio.svg)

Fig 9. works for D0–D2, but the D3 path races. So Fig. 9 is probably simplified

**Fix:** add one $\text{C4}_Q$ latch to the D3 path, giving $\text{C4}_I \to \text{C4}_Q \to \text{C4}_{QB}$ 

![tap_delay_gen_fig9-D3 path fixed (8 latches).drawio](tx/tap_delay_gen_fig9-D3%20path%20fixed%20(8%20latches).drawio.svg)



---

<span style="background-color:yellow">**timing diagram of latch and flipflop, output timing relationship**</span>

![latch_dff_0d5T.drawio](tx/latch_dff_0d5T.drawio.svg)



---

<span style="background-color:yellow">**8 to 4 and 1UI stagger using latch and 8 phase input clock**</span>

![8t4_1UI_stagger.drawio](tx/8t4_1UI_stagger.drawio.svg)



---

<span style="background-color:yellow">**4 to 2 and 1UI stagger**</span>

![4t2_1UI_stagger.drawio](tx/4t2_1UI_stagger.drawio.svg)





---

<span style="background-color:yellow">**Data path delay is usually longer than clock path delay**</span>

![why-stagger.drawio](tx/why-stagger.drawio.svg)



## 1-UI Pulse Generator

> Noman Hai, Synopsys. CMOS Circuit Techniques for Wireline Transmitters [[https://www.synopsys.com/webinars/wireline-transmitters-part-1.html](https://www.synopsys.com/webinars/wireline-transmitters-part-1.html)]
>

**1-UI Pulsegen Architectures**:

- Logic Gates Style
- Transmission Gates Style
- Triple, Double and Single Stack MUX
- 2-Stages 1-UI Generation
- Tail-less CML
- Dynamic Logic Style
- NOR-NAND



<span style="color:white; background-color:black">**Logic Gates Style**</span>

> F. Celik, A. Akkaya, A. Tajalli and Y. Leblebici, "A 32-Gb/s PAM-4 SST Transmitter With Four-Tap FFE Using High-Impedance Driver in 28-nm FDSOI," in *IEEE Transactions on Very Large Scale Integration (VLSI) Systems*, vol. 29, no. 6, pp. 1132-1140, June 2021, [[https://sci-hub.ru/10.1109/TVLSI.2021.3068242](https://sci-hub.ru/10.1109/TVLSI.2021.3068242)]
>
> P. -J. Peng, Y. -T. Chen, S. -T. Lai, C. -H. Chen, H. -E. Huang and T. Shih, "6.7 A 112Gb/s PAM-4 Voltage-Mode Transmitter with 4-Tap Two-Step FFE and Automatic Phase Alignment Techniques in 40nm CMOS," *2019 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2019, pp. 124-126, [[https://sci-hub.ru/10.1109/ISSCC.2019.8662361](https://sci-hub.ru/10.1109/ISSCC.2019.8662361)]
>
> —, "A 112-Gb/s PAM-4 Voltage-Mode Transmitter With Four-Tap Two-Step FFE and Automatic Phase Alignment Techniques in 40-nm CMOS," in *IEEE Journal of Solid-State Circuits*, vol. 56, no. 7, pp. 2123-2131, July 2021 [[https://sci-hub.ru/10.1109/JSSC.2020.3038818](https://sci-hub.ru/10.1109/JSSC.2020.3038818)]

![image-20261108211330206](tx/image-20261108211330206.png)

![image-20261108211230731](tx/image-20261108211230731.png)

![image-20261108221019436](tx/image-20261108221019436.png)

![image-20261108221343619](tx/image-20261108221343619.png)

<span style="color:white; background-color:black">**Transmission Gates Style**</span>

> C. Menolfi *et al*., "6.2 A 112Gb/S 2.6pJ/b 8-Tap FFE PAM-4 SST TX in 14nm CMOS," *2018 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2018, pp. 104-106 [[https://sci-hub.ru/10.1109/ISSCC.2018.8310205](https://sci-hub.ru/10.1109/ISSCC.2018.8310205)]
>
> T. O. Dickson *et al*., "C3.2 A 72GS/s, 8-bit DAC-based Wireline Transmitter in 4nm FinFET CMOS for 200+Gb/s Serial Links," *2022 IEEE Symposium on VLSI Technology and Circuits (VLSI Technology and Circuits)*, Honolulu, HI, USA, 2022, pp. 28-29 [[https://sci-hub.ru/10.1109/VLSITechnologyandCir46769.2022.9830421](https://sci-hub.ru/10.1109/VLSITechnologyandCir46769.2022.9830421)]
>
> —, "A 72-GS/s, 8-Bit DAC-Based Wireline Transmitter in 4-nm FinFET CMOS for 200+ Gb/s Serial Links," in *IEEE Journal of Solid-State Circuits*, vol. 58, no. 4, pp. 1074-1086, April 2023, doi: 10.1109/JSSC.2022.3228632

![image-20261109002159240](tx/image-20261109002159240.png)



![image-20261108225611269](tx/image-20261108225611269.png)

**Dual passgate logic (DPL)** $\text{OR}$ and $\text{AND}$ gates derive one-UI clock pulses from the quadrature C4 clocks

$\text{C4x}=1$ and $\text{C4X} + 90^\circ=0$ select the current transmission gate

![image-20261004153931893](tx/image-20261004153931893.png)







---

> J. Kim et al., “A 224Gb/s DAC-Based PAM-4 Transmitter with 8-Tap FFE in 10nm CMOS,” ISSCC 2021 [[https://sci-hub.jp/10.1109/ISSCC42613.2021.9365840](https://sci-hub.jp/10.1109/ISSCC42613.2021.9365840)]
>
> —, "A 224-Gb/s DAC-Based PAM-4 Quarter-Rate Transmitter With 8-Tap FFE in 10-nm FinFET," in *IEEE Journal of Solid-State Circuits*, vol. 57, no. 1, pp. 6-20, Jan. 2022 [[https://sci-hub.ru/10.1109/JSSC.2021.3108969](https://sci-hub.ru/10.1109/JSSC.2021.3108969)]

**duty correction** & **delay adjustment**

![image-20260921231822433](tx/image-20260921231822433.png)

![image-20260921231842187](tx/image-20260921231842187.png)



---

<span style="background-color:yellow">The 1-UI pulse must capture the latter half of the data eye in design to compensate for the delay mismatch between the data and clock paths</span>

![1UI_pulse_loc.drawio](tx/1UI_pulse_loc.drawio.svg)



## Full-rate TX architecture

> Sam Palermo, ECEN720: High-Speed Links Circuits and Systems Spring 2025 Lecture 5: Termination, TX Driver, & Multiplexer Circuits [[https://people.engr.tamu.edu/spalermo/ecen689/lecture5_ee720_termination_txdriver.pdf](https://people.engr.tamu.edu/spalermo/ecen689/lecture5_ee720_termination_txdriver.pdf)]
>
> J. Cao *et al*., "OC-192 transmitter and receiver in standard 0.18-/spl mu/m CMOS," in *IEEE Journal of Solid-State Circuits*, vol. 37, no. 12, pp. 1768-1780, Dec. 2002 [[https://sci-hub.jp/10.1109/JSSC.2002.804336](https://sci-hub.jp/10.1109/JSSC.2002.804336)]

![image-20261024143217254](tx/image-20261024143217254.png)

With the FFs, latches, and clocks unchanged, **reversing** the MUX selection still works, but adds **latency**

The bit order is preserved; each bit is selected later.

- Reversing **both first-stage MUXes** adds **2 UI**
- Reversing the **final MUX** adds **1 UI**.
- Reversing **all three** preserves \(D_0,D_1,D_2,D_3,\ldots\), with **3 UI additional latency**



---

![image-20261001145947746](tx/image-20261001145947746.png)

The **retimer** between the final stage of the MUX and the output driver is used to r**educe the data jitter** due to the bandwidth limitation of the selection circuit in the 2 : 1 MUX cell and duty cycle distortion of the half-rate clock driving that stage



---

![image-20261024162436538](tx/image-20261024162436538.png)






##  Half-rate TX architecture

> M. Meghelli *et al*., "A 10Gb/s 5-Tap-DFE/4-Tap-FFE Transceiver in 90nm CMOS," *2006 IEEE International Solid State Circuits Conference - Digest of Technical Papers*, San Francisco, CA, USA, 2006, pp. 213-222 [[https://sci-hub.ru/10.1109/ISSCC.2006.1696051](https://sci-hub.ru/10.1109/ISSCC.2006.1696051)]
>
> J. F. Bulzacchelli *et al*., "A 10-Gb/s 5-Tap DFE/4-Tap FFE Transceiver in 90-nm CMOS Technology," in *IEEE Journal of Solid-State Circuits*, vol. 41, no. 12, pp. 2885-2900, Dec. 2006 [[https://sci-hub.ru/10.1109/JSSC.2006.884342](https://sci-hub.ru/10.1109/JSSC.2006.884342)]
>
> Yang, Chih-Kong Ken. *Design of high-speed serial links in CMOS*. Stanford University, 1999. [[http://i.stanford.edu/pub/cstr/reports/csl/tr/98/775/CSL-TR-98-775.pdf](http://i.stanford.edu/pub/cstr/reports/csl/tr/98/775/CSL-TR-98-775.pdf)]
>
> Mark Horowitz, Chih-Kong Ken Yang, and Stefanos Sidiropoulos. 1998. High-Speed Electrical Signaling: Overview and Limitations. IEEE Micro 18, 1 (January 1998), 12–24. https://doi.org/10.1109/40.653013 [[https://people.engr.tamu.edu/spalermo/ecen689/hs_electrical_signaling_horowitz_micro_1998.pdf](https://people.engr.tamu.edu/spalermo/ecen689/hs_electrical_signaling_horowitz_micro_1998.pdf)]

<span style="color:white; background-color:black">**Five-latch 2:1 MUX**</span>

![image-20261024004405229](tx/image-20261024004405229.png)

![image-20261021232016291](tx/image-20261021232016291.png)

![halfrate_tamu.drawio](tx/halfrate_tamu.drawio.svg)



![image-20261213162617067](tx/image-20261213162617067.png)



---

![image-20261024162210709](tx/image-20261024162210709.png)

The DFFs in final 2-to-1 help masking the glitches at d<sub>02</sub>, d<sub>13</sub> by DFF's edge triggering property

![image-20261024162248410](tx/image-20261024162248410.png)

![halfrate_swap.drawio](tx/halfrate_swap.drawio.svg)



---



![image-20261001111219814](tx/image-20261001111219814.png)



![image-20261001170626200](tx/image-20261001170626200.png)

The half period that second-half selection "wastes" is deliberate slack: it lets each input settle fully before it is passed. You're trading a little latency for **robustness**, and designers almost always take that trade. If latency truly mattered, the better move would be to trim pipeline stages or the FIFO depth elsewhere, not to remove the settling slack from the highest-speed MUX.



## Quarter-rate TX architecture

> Z. Toprak-Deniz *et al*., "6.6 A 128Gb/s 1.3pJ/b PAM-4 Transmitter with Reconfigurable 3-Tap FFE in 14nm CMOS," *2019 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2019, pp. 122-124 [[https://sci-hub.ru/10.1109/ISSCC.2019.8662479](https://sci-hub.ru/10.1109/ISSCC.2019.8662479)]
>
> —, "A 128-Gb/s 1.3-pJ/b PAM-4 Transmitter With Reconfigurable 3-Tap FFE in 14-nm CMOS," in *IEEE Journal of Solid-State Circuits*, vol. 55, no. 1, pp. 19-26, Jan. 2020 [[https://sci-hub.ru/10.1109/JSSC.2019.2939081](https://sci-hub.ru/10.1109/JSSC.2019.2939081)]

**Quarter-Rate:** A clocking or sampling architecture where the internal circuit clock runs at one-fourth (1/4) of the total serial data rate

**Quadrature:** A relationship between two signals or clocks that have a **90<sup>o</sup> phase difference** (a quarter of a complete wave cycle), commonly used for I/Q modulation, directional tracking in encoders, or generating multi-phase clocks

<span style="background-color:yellow">**quadrature** **quarter-rate** (C4)</span>

![image-20261001154407300](tx/image-20261001154407300.png)

![image-20261001154438645](tx/image-20261001154438645.png)





---

**Fig. 5(c)**: The 2-UI pulse D1′ is carved by C4IB alone — it starts on **C4IB rising** and ends on **C4IB falling**. For the D1 → D1′ stage, the margins are 1.5 UI before and 0.5 UI after, which is **asymmetric**

**Fig. 5(d):** D1′ is the 1-UI pulse, C4IB isn't the only reference — It starts on **C4IB rising**, but it ends on **C4Q falling**, as the arrows in the figure show. The pulse generator is enabled only while C4IB *and* C4Q are both high

![image-20261001200238448](tx/image-20261001200238448.png)

| Case          | Window D1 must be stable over | Before | After  |
| ------------- | ----------------------------- | ------ | ------ |
| (c) D1 → D1′  | C4IB high (2 UI)              | 1.5 UI | 0.5 UI |
| (c) D1 → D_OP | C4IB high and C4Q high (1 UI) | 1.5 UI | 1.5 UI |
| (d) D1 → D1′  | C4IB high and C4Q high (1 UI) | 1 UI   | 2 UI   |



The 0.5 UI in Fig. 5(c) is an idealized drawing, not a real delay value. In silicon, the D1 edge occurs at the launching C4 edge plus the **latch clock-to-Q delay plus wiring delay**. The authors drew it at 0.5 UI to show the ideal centered placement with symmetric margin

The two sub-figures place D1 differently, which shows the data-to-clock offset is set by design and illustration choices. The real requirement is only that **D1 is stable, with margin**, whenever its carving gate is enabled

If the natural delay lands too close to an active edge, the designer can fix it by choosing a different launching clock phase or adding delay



---

![image-20261108092947736](tx/image-20261108092947736.png)

<span style="background-color:yellow">**Data Staggering**</span>

- Data may not have setup or hold margin
- Data is staggered so that 2-UI setup margin and a 1-UI hold margin

![image-20261108092820041](tx/image-20261108092820041.png)

![image-20261108093731862](tx/image-20261108093731862.png)



---

> A. A. Hafez, M. -S. Chen and C. -K. K. Yang, "A 32-to-48Gb/s serializing transmitter using multiphase sampling in 65nm CMOS," *2013 IEEE International Solid-State Circuits Conference Digest of Technical Papers*, San Francisco, CA, USA, 2013, pp. 38-39 [[https://sci-hub.ru/10.1109/ISSCC.2013.6487627](https://sci-hub.ru/10.1109/ISSCC.2013.6487627)]
>
> P. -J. Peng, Y. -T. Chen, S. -T. Lai, C. -H. Chen, H. -E. Huang and T. Shih, "6.7 A 112Gb/s PAM-4 Voltage-Mode Transmitter with 4-Tap Two-Step FFE and Automatic Phase Alignment Techniques in 40nm CMOS," *2019 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2019, pp. 124-126, [[https://sci-hub.ru/10.1109/ISSCC.2019.8662361](https://sci-hub.ru/10.1109/ISSCC.2019.8662361)]

![image-20261108214551856](tx/image-20261108214551856.png)

The timing examples below use **1 UI = one output symbol**: the 14-GHz clocks have a 4-UI period, and the 7-GHz clocks have an 8-UI period. For illustration, `CK0,14G` rises at 0 UI and `CK0,7G` rises at −1 UI; the 8:4 mux and each latch have a 0.25-UI propagation delay. The 1-UI select pulses are the overlaps of adjacent 14-GHz clock phases, occupying the latter half of each high phase. `Dout` shows ideal 4:1 selection, omitting the final mux's propagation delay.

**8 latches — simultaneous 8:4 outputs, followed by four master–slave pairs**

![Quarter-rate 4-to-1 mux timing with eight latches](tx/quarter-rate-mux-8-latches.svg)

`M0`–`M3` are transparent while their clocks are **low**; `Q0`–`Q3` are transparent while their clocks are **high**. The master latches prevent a new simultaneous input word from propagating through the later lanes while those lanes are selected.

**4 latches — staggered 8:4 outputs from an octal-phase divider**

![Quarter-rate 4-to-1 mux timing with four latches and an octal-phase divider](tx/quarter-rate-mux-4-latches.svg)

The 7-GHz phases `0°, 45°, 90°, 135°` stagger `R0`–`R3` by **0, 1, 2, 3 UI**; their complementary phases complete the octal clock set. Each lane now needs only one high-transparent latch. Both examples produce the same `a, b, c, d, …` output, with the selected data stable throughout every 1-UI pulse.

---

![image-20261213164630586](tx/image-20261213164630586.png)






## Synchronized divider

> M. A. Kossel *et al*., "8.3 An 8b DAC-Based SST TX Using Metal Gate Resistors with 1.4pJ/b Efficiency at 112Gb/s PAM-4 and 8-Tap FFE in 7nm CMOS," *2021 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2021, pp. 130-132 [[https://sci-hub.ru/10.1109/ISSCC42613.2021.9365784](https://sci-hub.ru/10.1109/ISSCC42613.2021.9365784)]
>
> —. (2023), Design of synchronous frequency dividers in 5-nm FinFET CMOS technology. Electron. Lett., 59: e13033. [[https://ietresearch.onlinelibrary.wiley.com/doi/epdf/10.1049/ell2.13033](https://ietresearch.onlinelibrary.wiley.com/doi/epdf/10.1049/ell2.13033)]
>
> Michael Perrott August 12, 2008, Short Course On Phase-Locked Loops and Their Applications Day 2, PM Lecture Basic Building Blocks (Part II) High Speed Frequency Dividers, Phase Detectors, Charge Pumps, and Loop Filter Design [[https://cppsim.org/PLL_Lectures/day2_pm.pdf](https://cppsim.org/PLL_Lectures/day2_pm.pdf)]
>
> Q. J. Gu and Z. Gao, "A CMOS High Speed Multi-Modulus Divider With Retiming for Jitter Suppression," in *IEEE Microwave and Wireless Components Letters*, vol. 23, no. 10, pp. 554-556, Oct. 2013, doi: 10.1109/LMWC.2013.2248080 [[https://www.ece.ucdavis.edu/hsics/wp-content/uploads/sites/4/2015/04/2013_A-CMOS-High-Speed-Multi-Modulus-Divider-With-Retiming-for-Jitter-Suppression.pdf](https://www.ece.ucdavis.edu/hsics/wp-content/uploads/sites/4/2015/04/2013_A-CMOS-High-Speed-Multi-Modulus-Divider-With-Retiming-for-Jitter-Suppression.pdf)]

![image-20261001082434120](tx/image-20261001082434120.png)

The lower speed sub-rate clocks are then obtained using a **synchronous divider** based on conventional master-slave flip-flops

![syndiv8](tx/syndiv8.svg)

![syndiv8_wv.drawio](tx/syndiv8_wv.drawio.svg)



The preceding synchronous divider is equivalent to the synchronous implementation described below

![image-20261001085428000](tx/image-20261001085428000.png)

Each stage's toggle decision is computed from **the states of all previous stages**, but its timing comes only from the common input clock





## SST Driver

<span style="color:white; background-color:black">sharing termination in SST transmitter</span>

![tx_leg.drawio](tx/tx_leg.drawio.svg)

Sharing termination keep a constant current through leg, which improve TX speed in this way.
On the other hand, the sharing termination facilitate drain/source sharing technique in layout.

<span style="color:white; background-color:black">pull-up and pull-down resistor</span>

![sst-evolution](tx/sst-evolution.png)

**Original stacked structure**

Pro's:

​	smaller static current when both pull up and pull down path is on

Con's:

​	slowly switching due to parasitic capacitance behind pull-up and pull-down resistor


**with single shared linearization resistor**

Pro's:

​	The parasitic capacitance behind the resistor still exists but is now always driven high or low actively

Con's:

​	more static current





### VM Driver Equalization - differential ended termination

$$
V_o = D_{n+1}C_{-1}+D_nC_0+D_{n-1}C_{+1}
$$

where $D_n \in \{-1, 1\}$

![vdrv.drawio](tx/vdrv.drawio.svg)
$$
V_{\text{rx}} = V_{\text{dd}} \frac{(R_2-R_1)R_T}{R_1R_T+R_2R_T+R_1R_2}
$$
With $\color{blue}R_u=(L+M+N)R_T$

Normalize above equation, obtain
$$
V_{\text{rx,norm}} = \frac{(R_2-R_1)R_T}{R_1R_T+R_2R_T+R_1R_2}
$$


|          | $D_{n-1}$ | $D_{n}$ | $D_{n+1}$ |
| -------- | --------- | ------- | --------- |
| $C_{-1}$ | 1         | -1      | -1        |
| $C_0$    | -1        | 1       | -1        |
| $C_{+1}$ | -1        | -1      | 1         |

Where precursor  $R_L = L\times R_T$, main cursor $R_M = M\times R_T$ and post cursor $R_N = N\times R_T$

![image-20220709151054840](tx/image-20220709151054840.png)

<span style="color:white; background-color:black">Equation-1</span>

> $D_{n-1}D_nD_{n+1}=1,-1,-1$

![pre.drawio](tx/pre.drawio.svg)

$$
R_1 = R_N = \frac{R_u}{N} \qquad\qquad R_2 = R_L\parallel R_M = \frac{R_u}{L+M}
$$

We obtain
$$
V_{L}= \frac{1}{2}\cdot\frac{N-(L+M)}{L+M+N}
$$

<span style="color:white; background-color:black">Equation-2</span>

> $D_{n-1}D_nD_{n+1}=-1,1,-1$

![main.drawio](tx/main.drawio.svg)

with $R_1=R_T$ and $R_2=+\infty$, we obtain
$$
V_M = \frac{1}{2}
$$

<span style="color:white; background-color:black">Equation-3</span>

> $D_{n-1}D_nD_{n+1}=-1,-1,1$

$$
R_1 = R_L = \frac{R_u}{L} \qquad R_2 = R_N\parallel R_M = \frac{R_u}{N+M}
$$

We obtain
$$
V_N = \frac{1}{2}\cdot\frac{L-(N+M)}{L+M+N}
$$

<span style="color:white; background-color:black">Obtain FIR coefficients</span>

We define
$$
l = \frac{L}{L+M+N} \qquad m = \frac{M}{L+M+N} \qquad n = \frac{N}{L+M+N}
$$

where $l+m+n=1$

Due to Eq1 ~ Eq3
$$
\left\{ \begin{array}{cl}
C_{-1}-C_0-C_1 & = \frac{1}{2}(n-l-m) \\
-C_{-1}+C_0-C_1 & = \frac{1}{2} \\
-C_{-1}-C_0+C_1 & = \frac{1}{2}(l-n-m)
\end{array} \right.
$$
After scaling, we get
$$
\left\{ \begin{array}{cl}
C_{-1}-C_0-C_1 & = -l-m+n \\
-C_{-1}+C_0-C_1 & = l+m+n \\
-C_{-1}-C_0+C_1 & = l-m-n
\end{array} \right.
$$
Then, **the relationship between FIR coefficients and legs is clear**, i.e.
$$
C_{-1} = -\frac{L}{L+M+N} \qquad C_{0} = \frac{M}{L+M+N} \qquad C_{1} = -\frac{N}{L+M+N}
$$

For example, $C_{-1}=-0.1$, $C_0=0.7$ and $C_1=-0.2$
$$
H(z) = -0.1+0.7z^{-1}-0.2z^{-2}
$$
![image-20220709185832444](tx/image-20220709185832444.png)

```matlab
w = [-0.1, 0.7, -0.2];
Fs = 32e9;
[mag, w] = freqz(w, 1, [], Fs);
plot(w/1e9, abs(mag));
xlabel('Freq(GHz)');
ylabel('mag');
grid on;
```

### VM Driver Equalization - single ended termination

<span style="color:white; background-color:black">Equation-1</span>

![pre_se.drawio](tx/pre_se.drawio.svg)

$$
V_{\text{rxp}} = \frac{1}{2} \cdot \frac{N}{L+M+N} \qquad V_{\text{rxm}} = \frac{1}{2} \cdot \frac{L+M}{L+M+N}
$$
So
$$
V_{L}= \frac{1}{2}\cdot\frac{N-(L+M)}{L+M+N}
$$
which is same with differential ended termination

<span style="color:white; background-color:black">Equation-2</span>

![main_se.drawio](tx/main_se.drawio.svg)

$$
V_{\text{rxp}} = \frac{1}{2} \qquad V_{\text{rxm}} = 0
$$

So
$$
V_{M}= \frac{1}{2}
$$
which is same with differential ended termination

<span style="color:white; background-color:black">Equation-3</span>
$$
V_{N}= \frac{1}{2}\cdot\frac{L-(N+M)}{L+M+N}
$$

<span style="color:white; background-color:black">Obtain FIR coefficients</span>

Same with differential ended termination driver.



## Tailless CML driver

> G. Steffan *et al*., "6.4 A 64Gb/s PAM-4 transmitter with 4-Tap FFE and 2.26pJ/b energy efficiency in 28nm CMOS FDSOI," *2017 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2017, pp. 116-117 [[https://sci-hub.ru/10.1109/ISSCC.2017.7870288](https://sci-hub.ru/10.1109/ISSCC.2017.7870288)]
>
> Z. Toprak-Deniz *et al*., "A 128-Gb/s 1.3-pJ/b PAM-4 Transmitter With Reconfigurable 3-Tap FFE in 14-nm CMOS," in *IEEE Journal of Solid-State Circuits*, vol. 55, no. 1, pp. 19-26, Jan. 2020 [[https://sci-hub.ru/10.1109/JSSC.2019.2939081](https://sci-hub.ru/10.1109/JSSC.2019.2939081)]
>
> J. Im *et al*., "6.1 A 112Gb/s PAM-4 Long-Reach Wireline Transceiver Using a 36-Way Time-Interleaved SAR-ADC and Inverter-Based RX Analog Front-End in 7nm FinFET," *2020 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2020, pp. 116-118 [[https://sci-hub.ru/10.1109/ISSCC19947.2020.9063081](https://sci-hub.ru/10.1109/ISSCC19947.2020.9063081)]
>
> —, "A 112-Gb/s PAM-4 Long-Reach Wireline Transceiver Using a 36-Way Time-Interleaved SAR ADC and Inverter-Based RX Analog Front-End in 7-nm FinFET," in IEEE Journal of Solid-State Circuits, vol. 56, no. 1, pp. 7-18, Jan. 2021 [[https://sci-hub.ru/10.1109/JSSC.2020.3024261](https://sci-hub.ru/10.1109/JSSC.2020.3024261)]

a.k.a. <span style="color:white; background-color:black">Pseudo - CML</span>

![image-20261021234731893](tx/image-20261021234731893.png)



![image-20261001180040383](tx/image-20261001180040383.png)

![image-20261017095055911](tx/image-20261017095055911.png)

![image-20261020001618501](tx/image-20261020001618501.png)







## Active Peaking CMOS Pre-Driver

> C. Menolfi *et al*., "A 112Gb/S 2.6pJ/b 8-Tap FFE PAM-4 SST TX in 14nm CMOS," *2018 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2018, pp. 104-106 [[https://sci-hub.ru/10.1109/ISSCC.2018.8310205](https://sci-hub.ru/10.1109/ISSCC.2018.8310205)]
>
> HungWen Lu, ChauChin Su and Chien-Nan Liu, "A scalable digitalized buffer for gigabit I/O," *2008 IEEE Custom Integrated Circuits Conference*, San Jose, CA, USA, 2008, pp. 241-244 [[https://sci-hub.ru/10.1109/CICC.2008.4672068](https://sci-hub.ru/10.1109/CICC.2008.4672068)]

![image-20261001072415008](tx/image-20261001072415008.png)

![active-peaking](tx/active-peaking.svg)
$$
I_\text{x} = g_\text{mfb}\cdot V_\text{x}\frac{1}{sR_\text{tg}C_\text{g}+1} \qquad \Longrightarrow \qquad R_\text{x}=\frac{V_\text{x}}{I_\text{x}}= \frac{1}{g_\text{mfb}} + s\frac{R_\text{tg}C_\text{g}}{g_\text{mfb}}
$$

i.e.
$$
R \approx \frac{1}{g_\text{mfb}} \qquad\qquad L \approx \frac{R_\text{tg}C_\text{g}}{g_\text{mfb}}
$$



![image-20251217231902887](tx/image-20251217231902887.png)



---

> U. Singh *et al*., "8.6 A 280mW 112Gb/s PAM-4/NRZ Transceiver for Low-Power IOs in 5nm FinFET Technology," *2026 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2026, pp. 144-146, doi: 10.1109/ISSCC49663.2026.11409174
>
> K. Thasari *et al*., "A 280-mW, 112-Gb/s PAM-4/NRZ Transceiver for Low-Power IOs in 5-nm FinFET Technology," in *IEEE Journal of Solid-State Circuits*, doi: 10.1109/JSSC.2026.3743919

![image-20261026213214551](tx/image-20261026213214551.png)





## Single-Ended-to-Differential (S2D)

> T. Dickson *et al*., "C3.2 A 72GS/s, 8-bit DAC-based Wireline Transmitter in 4nm FinFET CMOS for 200+Gb/s Serial Links," *2022 IEEE Symposium on VLSI Technology and Circuits (VLSI Technology and Circuits)*, Honolulu, HI, USA, 2022, pp. 28-29 [[https://sci-hub.ru/10.1109/VLSITechnologyandCir46769.2022.9830421](https://sci-hub.ru/10.1109/VLSITechnologyandCir46769.2022.9830421)]

![image-20261001151302086](tx/image-20261001151302086.png)



## FFE w/ Quarter-rate Clocks in Analog-TX

> J. Kim *et al*., "6.1 A 112Gb/s PAM-4 transmitter with 3-Tap FFE in 10nm CMOS," *2018 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2018, pp. 102-104, [[https://sci-hub.ru/10.1109/ISSCC.2018.8310204](https://sci-hub.ru/10.1109/ISSCC.2018.8310204)]
>
> — "A 112 Gb/s PAM-4 56 Gb/s NRZ Reconfigurable Transmitter With Three-Tap FFE in 10-nm FinFET," in *IEEE Journal of Solid-State Circuits*, vol. 54, no. 1, pp. 29-42, Jan. 2019 [[https://sci-hub.ru/10.1109/JSSC.2018.2874040](https://sci-hub.ru/10.1109/JSSC.2018.2874040)]

![image-20261108104105794](tx/image-20261108104105794.png)

> *Fig. 5 has inconsistent symbol labels with  Fig. 4(c)*



![image-20261108110840310](tx/image-20261108110840310.png)

<span style="color:blue">trade **latency** with **extra setup margin**</span>

![Quarter-rate FFE timing with three 3-UI retiming steps](tx/ffe-quarter-rate.svg)

The highlighted path is `D<1>` → `D<1>'` → `D<1>"` → `post<1>`, with <span style="color:blue">**3 UI** between successive sampling edges</span>



<span style="color:white; background-color:black">**Basic serializer unit — Fig. 4(b)**</span>

![image-20261108184523246](tx/image-20261108184523246.png)

![Basic serializer timing: divided clock, internal registers, mux, and output capture](tx/basic-serializer-timing.svg)

`Q0` is the upper flip-flop output; `Q1a` and `Q1b` are the first and second lower flip-flop outputs. `Q0` and `Q1a` capture on **↑CKdiv**, while `Q1b` captures on **↓CKdiv**. The mux selects **Q0 when CKdiv = 0** and **Q1b when CKdiv = 1**.

Delays are illustrative. The output flip-flop samples on **↑CK**, before the delayed divider transition changes the mux selection. The available setup interval is therefore $T_\mathrm{CK}-t_\mathrm{div}-t_\mathrm{mux}$:

$$
t_\mathrm{div}+t_\mathrm{mux}+t_\mathrm{su}<T_\mathrm{CK}
$$



<span style="color:white; background-color:black"> **3-UI timing path at interface**</span>

![image-20261108180223263](tx/image-20261108180223263.png)









## Pulse Generator RJ Filtering

> J. Kim et al., “8.1 A 224Gb/s DAC-Based PAM-4 Transmitter with 8-Tap FFE in 10nm CMOS,” ISSCC 2021 [[https://sci-hub.jp/10.1109/ISSCC42613.2021.9365840](https://sci-hub.jp/10.1109/ISSCC42613.2021.9365840)]
>
> —, "A 224-Gb/s DAC-Based PAM-4 Quarter-Rate Transmitter With 8-Tap FFE in 10-nm FinFET," in *IEEE Journal of Solid-State Circuits*, vol. 57, no. 1, pp. 6-20, Jan. 2022 [[https://sci-hub.ru/10.1109/JSSC.2021.3108969](https://sci-hub.ru/10.1109/JSSC.2021.3108969)]

*TODO* &#128197;









## DSP/Seralizer boundary

> Synopsys PHY IP PCIe7 PHY x4 for TSMC 3PFF Databook, *dwc_pcie7phy_tsmc3pff_x4ns* — Product Code: J132-0, PHY Version: 1.05a February 23, 2026 [[https://bbs.eetop.cn/thread-996408-1-1.html](https://bbs.eetop.cn/thread-996408-1-1.html)]

![image-20261024010318929](tx/image-20261024010318929.png)

![image-20261117234856759](tx/image-20261117234856759.png)

![image-20261117235124021](tx/image-20261117235124021.png)

### Word Clock Skew


![word_clk_rcv.drawio](tx/word_clk_rcv.drawio.svg)

![word-clock-skew](tx/word-clock-skew.svg)



### Divider reset synchronizer

![reset-divider](tx/reset-divider.svg)



<span style="color:white; background-color:black">**32 to 4 timing diagram**</span>

![reset-divider-timing.drawio](tx/reset-divider-timing.drawio.svg)




### Lane-to-Lane Output Skew & clock shift

> T. Pontius, "Alignment and deskew for multiple lanes of serial interconnect," WO Patent WO2007052229A2, May 10, 2007. [Online]. [[https://patents.google.com/patent/WO2007052229A2/en](https://patents.google.com/patent/WO2007052229A2/en)] 
>
> P. Novellini and G. Guasti, "Lane-to-lane de-skew for transmitters," U.S. Patent 9 331 724 B2, May 3, 2016. [Online]. [[https://patents.google.com/patent/US9331724B2/en](https://patents.google.com/patent/US9331724B2/en)]
>
> 70869 - TX Lane to Lane Alignment [[https://adaptivesupport.amd.com/s/article/70869?language=en_US](https://adaptivesupport.amd.com/s/article/70869?language=en_US)]

<span style="background-color:yellow">**After reset, each channel latency is unknown**. In a multi-lane link, the residual skew after reset can be many UIs. </span>

<span style="background-color:yellow">The **TX BUFFER**, that was originally removed for minimal and deterministic latency, is the key to guaranteeing the known latency and thus the lane **deskew**</span>

The writing and reading pointer positions are constantly measured, and when some particular conditions happen (buffer half full, buffer overflow, buffer empty ..) a flag raises.


![image-20261117220548864](tx/image-20261117220548864.png)

![image-20261117221603878](tx/image-20261117221603878.png)

> suppose READING CLOCK is word clock

By driving the TX Phase Interpolator, we can delay or increment the phase of the reading pointer. This is represented by Circuit 1

Thus, by **controlling the buffer state of fullness** it is possible to precisely **control the latency in the single channel** and as a consequence, the skew between lanes

---

![clk-shift-req-ack](tx/clk-shift-req-ack.svg)

![onepulse_swallow.drawio](tx/onepulse_swallow.drawio.svg)



---

![image-20261117222016396](tx/image-20261117222016396.png)



---

> PCI Express® Base Specification Revision 7.0 June 05, 2025 *Table 8-6 Data Rate Dependent Transmitter Parameters*
>
> Tektronix, "PCI Express® Transmitter Lane-to-Lane Skew Measurement," Tektronix, Inc., Beaverton, OR, USA, White Paper 55W-73900-0, Dec. 2023. [Online]. Available: [[https://download.tek.com/document/PCIe_Lane-to-Lane_Skew_WP_55W-73900-0.pdf](https://download.tek.com/document/PCIe_Lane-to-Lane_Skew_WP_55W-73900-0.pdf)]

![image-20261117230437385](tx/image-20261117230437385.png)

> The PCI Express® (PCIe®) serial communication standard supports up to 16 lanes of full-duplex data transfer. The standard requires receivers to tolerate some lane-to-lane skew, but exceeding this limit can be detrimental to the link stability and performance.


---

put word clock (asynchronous FIFO (afifo) read clock) sampling edge at known, fixed offset from write clock



## Peak Power Constraint of TX FIR

> Kevin Zheng , Circuit Insights @ ISSCC2025: Circuits for Wireline Communications [[https://youtu.be/8NZl81Dj45M&t=829](https://youtu.be/8NZl81Dj45M&t=829)]

![image-20250514215647905](tx/image-20250514215647905.png)

Due to circuit limitation, circuit cannot have arbitrarily large voltage on the output, i.e. a *limited maximum swing*. In order to create the high frequency shape, the best we can do is *lower DC gain* (low frequency gain < 1)

- FIR is not increasing the amplitude on the edges
- FIR is reducing the inner eye diagram

The maximum swing stays the same, $\sum_i |c_i|=1$



---







## 0.5b in segmented DAC

> Z. Guo et al., "6.2 A 112.5Gb/s ADC-DSP-Based PAM-4 Long-Reach Transceiver with >50dB Channel Loss in 5nm FinFET," 2022 IEEE International Solid-State Circuits Conference (ISSCC), San Francisco, CA, USA, 2022, pp. 116-118 [[https://sci-net.xyz/10.1109/ISSCC42614.2022.9731650](https://sci-net.xyz/10.1109/ISSCC42614.2022.9731650)]

![image-20261024205151890](tx/image-20261024205151890.png)

![image-20261024203740807](tx/image-20261024203740807.png)



totalX = 1 +2 + 4 + 8 + (1 + 2 + 4)\*16 + 4\*16 = 1 +2 + 4 + 8 + 16\***11** = 191

Therefore, the valid input range range is **0 ~ 191**, even though the input bit number is 8 (range 0~255)

If we apply $\log_2$ to  $\boxed{N+0.5}$ bit DAC
$$
\log_2 (2^N + 2^{N-1}) = N - 1 + 3\log_2(3) = N + 0.585
$$



## Receiver Detection

> Zhang, H., Krooswyk, S., & Ou, J. (2015). High speed digital design: Design of high speed interconnects and signaling. Morgan Kaufmann, Elsevier
>
> Synopsys PHY IP PCIe7 PHY x4 for TSMC 3PFF Databook, *dwc_pcie7phy_tsmc3pff_x4ns* — Product Code: J132-0, PHY Version: 1.05a February 23, 2026 [[https://bbs.eetop.cn/thread-996408-1-1.html](https://bbs.eetop.cn/thread-996408-1-1.html)]
>
> Lattice Avant SERDES/PCS User Guide Preliminary Technical Note FPGA-TN-02313-0.83 August 2024 [[https://0x04.net/~mwk/doc/lattice/avant/FPGA-TN-02313-0-83-Avant-SERDES-PCS-User-Guide.pdf](https://0x04.net/~mwk/doc/lattice/avant/FPGA-TN-02313-0-83-Avant-SERDES-PCS-User-Guide.pdf)]
>
> Samie B. Samaan, Dan Froelich, and Samuel Johnson, "High-speed Serial Bus Repeater Primer: Re-driver and Re-timer Micro-architecture, Properties, and Usage" (Revision 1.2, October 2015), [[https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/serial-bus-white-paper.pdf](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/serial-bus-white-paper.pdf)]
>
> TX Receiver Detect Support for PCI Express Designs [[https://docs.amd.com/r/en-US/am002-versal-gty-transceivers/TX-Receiver-Detect-Support-for-PCI-Express-Designs](https://docs.amd.com/r/en-US/am002-versal-gty-transceivers/TX-Receiver-Detect-Support-for-PCI-Express-Designs)]

1. DC-coupled link: voltage divider detection
2. AC-coupled link: time constant detection

![image-20261228223234403](tx/image-20261228223234403.png)

---



detect the receiver **with termination enabled**, the detection is an AC mechanism

![img](tx/contentFt-Calling-App=ft%252Fturnkey-portal&Ft-Calling-App-Version=5.4.36&filename=ikk1509745486295.png)

```
The receiver detection sequence starts with the assertion of CH*_TXDETECTRX. In response, the receiver detection logic drives TXN and TXP to (VDD - VSWING/2) and then releases them. The levels of TXN and TXP are compared with a threshold voltage. 
```

[[https://www.linkedin.com/posts/pcie-phy-pma-is-responsible-for-detecting-share-7507324666089213952-xVgH/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAD-cuiIBDJ62eh9q3qTSSdslYXr-XMd8TGw](https://www.linkedin.com/posts/pcie-phy-pma-is-responsible-for-detecting-share-7507324666089213952-xVgH/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAD-cuiIBDJ62eh9q3qTSSdslYXr-XMd8TGw)]

![img](tx/1789885678390.jpeg)

![image-20261215222426799](tx/image-20261215222426799.png)

![image-20261118000329319](tx/image-20261118000329319.png)

![image-20261215224208226](tx/image-20261215224208226.png)


After power-up (or after a certain input control pin is toggled), an Rx-Detect cycle is performed periodically (typically every **12ms**)



## TX Vcm hold

> PCI Express® Base Specification Revision 7.0 June 05, 2025
>
> F. Spagna et al., "20.4 A 78mW 11.8Gb/s serial link transceiver with adaptive RX equalization and baud-rate CDR in 32nm CMOS," 2010 IEEE International Solid-State Circuits Conference - (ISSCC), San Francisco, CA, USA, 2010, pp. 366-367 [[https://sci-hub.ru/10.1109/ISSCC.2010.5433823](https://sci-hub.ru/10.1109/ISSCC.2010.5433823)]

**maintain the DC common-mode bias at the transmitter output pins**

![image-20261121104525923](tx/image-20261121104525923.png)

![image-20261228205314487](tx/image-20261228205314487.png)


with output driver Hi-Z, output common mode voltage is foreced by common mode feedback loop

![vcm-hold.svg](tx/vcm-hold.svg)


---

<span style="color:white; background-color:black">**Steady-State DC Bias on Both Sides of an AC-Coupling Capacitor**</span>

In periodic steady state, the average current through the coupling capacitor is zero. **Each side therefore sets its own DC bias**

![image-20231121224940814](tx/image-20231121224940814.png)

| Node  | $V_{\min}$ (V) | $V_{\max}$ (V) | $V_{\mathrm{DC}}$ (V) |
| ----- | -------------: | -------------: | --------------------: |
| $V_m$ |           0.25 |           0.75 |                  0.50 |
| $V_o$ |          −0.25 |           0.25 |                  0.00 |

![image-20231121225358509](tx/image-20231121225358509.png)



---

**RX high-level envelope during startup**

time constant is

$$
\tau = (R_0 + R_1)C_0 = (50 + 50)\,\Omega \times 200\,\mathrm{nF} = 20\,\mu\mathrm{s}.
$$

With the capacitor initially uncharged, the upper envelope of $V_o$ decays exponentially from $500\,\mathrm{mV}$ to $250\,\mathrm{mV}$

![image-20231121230155083](tx/image-20231121230155083.png)

![image-20231121230225895](tx/image-20231121230225895.png)

---

> A. Szczepanek, “[SERDES Compatible FLP AN Proposal](https://www.ieee802.org/3/ap/public/jul04/szczepanek_01_0704.pdf#page=17),” IEEE 802.3ap, July 2004, slides 16–19.

<span style="color:white; background-color:black">**TX common-mode hold during electrical idle**</span>

![image-20261216002022719](tx/image-20261216002022719.png)

![image-20261216002124558](tx/image-20261216002124558.png)

For each leg, define the coupling-capacitor voltage as $V_C(t)=V_{\mathrm{RX}}(t)-V_{\mathrm{TX}}(t)$. With DC-balanced data, its average is

$$
\overline{V_C}=V_{\mathrm{CM,RX}}-V_{\mathrm{CM,TX}}=960\,\mathrm{mV}-800\,\mathrm{mV}=160\,\mathrm{mV}.
$$

With negligible channel loss and droop, an $800\,\mathrm{mV}$ peak-to-peak **single-ended swing at the loaded TX pin** produces the same swing at the RX pin, offset by $160\,\mathrm{mV}$.

| Pin | Low (mV) | High (mV) | Common mode (mV) |
| --- | -------: | --------: | ---------------: |
| TX  | 400      | 1200      | 800              |
| RX  | 560      | 1360      | 960              |

If disabling the TX pulls both outputs up to $1200\,\mathrm{mV}$, a sufficiently long idle interval changes $\overline{V_C}$ from $160\,\mathrm{mV}$ to $-240\,\mathrm{mV}$. When transmission resumes, the capacitor must recharge, temporarily lowering the RX common-mode voltage. **Holding both TX outputs at $800\,\mathrm{mV}$ during idle** preserves the capacitor bias and avoids this transient.

**AC ripple and phase shift**

Zero average current still allows AC ripple. For current flowing from TX to RX, $i_C(t)=-C\,dV_C(t)/dt$. In the differential-mode half-circuit, the AC phasors satisfy $j\omega C(v_{\mathrm{TX}}-v_{\mathrm{RX}})=v_{\mathrm{RX}}/R_{\mathrm{RX}}$, giving

$$
\frac{v_{\mathrm{RX}}}{v_{\mathrm{TX}}}
=\frac{j\omega R_{\mathrm{RX}}C}{1+j\omega R_{\mathrm{RX}}C},
\qquad
v_C=v_{\mathrm{RX}}-v_{\mathrm{TX}}
=\frac{j}{\omega R_{\mathrm{RX}}C}v_{\mathrm{RX}}.
$$

With this polarity, $v_C$ leads $v_{\mathrm{RX}}$ by $90^\circ$, whereas $v_{\mathrm{RX}}$ leads $v_{\mathrm{TX}}$ by $\tan^{-1}[1/(\omega R_{\mathrm{RX}}C)]$. The startup time constant includes both terminations. The pin-to-pin ratio depends only on $R_{\mathrm{RX}}$ and $C$ because $v_{\mathrm{TX}}$ is measured at the loaded pin.

For $R_{\mathrm{RX}}=50\,\Omega$ and $C=100\,\mathrm{nF}$, a $625\,\mathrm{MHz}$ sinusoid with a peak RX amplitude of $400\,\mathrm{mV}$ gives an RX phase lead of $0.00292^\circ$ and a peak capacitor ripple of $20.4\,\mu\mathrm{V}$. Thus, $V_C(t)\approx160\,\mathrm{mV}$ in steady state when $\omega R_{\mathrm{RX}}C\gg1$.




## FeedForward Equalization Theory

![image-20220709111229772](tx/image-20220709111229772.png)

![image-20220709112543338](tx/image-20220709112543338.png)

![image-20220709125046329](tx/image-20220709125046329.png)

> Pre-cursor FFE can compensate phase distortion through the channel



![image-20220709130050057](tx/image-20220709130050057.png)

> Single-ended termination
>
> Differential termination





## PAM4 TX

![image-20220717010007963](tx/image-20220717010007963.png)

Here, $d_{\text{LSB}} \in \{-1, 1\}$, $d_{\text{MSB}} \in \{-2, 2\}$ and $d' \in \{ -3, -1, 1, 3 \}$


Implementation-1 could potentially experience performance degradation due to

1. Clock skew, $\Delta t$, could make the eye misaligned horizontally
2. Gain mismatch, $\Delta G$, could cause eye nonlinearity
3. Bandwidth mismatch, $\Delta f_{\text{BW}}$, could make the eye misaligned vertically

![image-20220717011129124](tx/image-20220717011129124.png)



> Typically, a 3-tap FIR (pre + main + post) TX de-emphasis is used
>
> 3-tap FIR results in $4^3 = 64$ possible distinct signal levels


![msb_lsb.drawio](tx/msb_lsb.drawio.svg)

$$\begin{align}
R_U^M \parallel R_D^M &= \frac{3R_T}{2}\\
R_U^L \parallel R_D^L &= 3R_T
\end{align}$$

Thevenin Equivalent Circuit is 
![thevenin_1.drawio](tx/thevenin_1.drawio.svg)

Which can be simpified as
![thevenin_2.drawio](tx/thevenin_2.drawio.svg)
$$\begin{align}
V_{\text{rx}} &= \frac{1}{2}(V_p - V_m) \\
&= \frac{1}{2}(\frac{2}{3}(2V_{\text{MSB}}+V_{\text{LSB}})-1) \\
&=\frac{1}{3}(2V_{\text{MSB}}+V_{\text{LSB}})-\frac{1}{2}
\end{align}$$

The above eqations demonstrate that the output $V_{\text{rx}}$ is the linear sum of **MSB** and **LSB**; **LSB** and **MSB** have relative weight, i.e. *1* for LSB and *2* for MSB.

Assume pre cusor has $L$ legs, main cursor $M$ legs and post cursor $N$ legs, which is same with the convention in "Voltage-Mode Driver Equalization"

The number of legs connected with supply can expressed as
$$
n_{up} = (1-d_{n+1})L + d_{n}M + (1-d_{n-1})N
$$
Where $d_n \in \{0, 1\}$, or
$$
n_{up} = \frac{1}{2}(-D_{n+1}+1)L + \frac{1}{2}(D_{n}+1)M + \frac{1}{2}(-D_{n-1}+1)N
$$
Where $D_n \in \{-1, +1\}$

Then the number of legs connected with ground is
$$
n_{dn}=L+M+N-n_{up}
$$
where $n_{up}+n_{dn}=L+M+N$

Voltage resistor divider
$$\begin{align}
V_o &= \frac{\frac{R_{U}}{n_{dn}}}{\frac{R_U}{n_{dn}}+\frac{R_U}{n_{up}}} \\
&= \frac{1}{2}- \frac{1}{2}D_{n+1}\frac{L}{L+M+N}+ \frac{1}{2}D_{n}\frac{M}{L+M+N}-\frac{1}{2}D_{n-1}\frac{N}{L+M+N} \\
&= \frac{1}{2}-\frac{1}{2}D_{n+1}\cdot l+ \frac{1}{2}D_{n}\cdot m-\frac{1}{2}D_{n-1}\cdot n
\end{align}$$

where $l+m+n=1$ 

$V_{\text{MSB}}$ and $V_{\text{LSB}}$   can be obtained

$$\begin{align}
V_{\text{MSB}} &= \frac{1}{2}-\frac{1}{2}D^{\text{MSB}}_{n+1}\cdot l+ \frac{1}{2}D^{\text{MSB}}_{n}\cdot m-\frac{1}{2}D^{\text{MSB}}_{n-1}\cdot n \\
V_{\text{LSB}} &= \frac{1}{2}-\frac{1}{2}D^{\text{LSB}}_{n+1}\cdot l+ \frac{1}{2}D^{\text{LSB}}_{n}\cdot m-\frac{1}{2}D^{\text{LSB}}_{n-1}\cdot n
\end{align}$$

Substitute the above equation into $V_{\text{rx}}$, we obtain the relationship between driver legs and FFE coefficients

$$\begin{align}
V_{\text{rx}} &=\frac{1}{3}(2V_{\text{MSB}}+V_{\text{LSB}})-\frac{1}{2} \\
&= \frac{1}{3} \left\{  2\left( \frac{1}{2}-\frac{1}{2}D^{\text{MSB}}_{n+1}\cdot l+ \frac{1}{2}D^{\text{MSB}}_{n}\cdot m- \frac{1}{2}D^{\text{MSB}}_{n-1}\cdot n \right) + \left( \frac{1}{2}-\frac{1}{2}D^{\text{LSB}}_{n+1}\cdot l+ \frac{1}{2}D^{\text{LSB}}_{n}\cdot m- \frac{1}{2}D^{\text{LSB}}_{n-1}\cdot n \right) \right\}-\frac{1}{2} \\
&=  \left(-\frac{l}{6} \cdot 2 \cdot D^{\text{MSB}}_{n+1}+ \frac{m}{6} \cdot 2 \cdot D^{\text{MSB}}_{n}- \frac{n}{6} \cdot 2 \cdot D^{\text{MSB}}_{n-1}\right) + \left(-\frac{l}{6} \cdot D^{\text{LSB}}_{n+1}+ \frac{m}{6} \cdot D^{\text{LSB}}_{n}- \frac{n}{6} \cdot D^{\text{LSB}}_{n-1}\right) \\
&=  -\frac{l}{6}(2 \cdot D^{\text{MSB}}_{n+1}+D^{\text{LSB}}_{n+1})+ \frac{m}{6}(2\cdot D^{\text{MSB}}_{n}+D^{\text{LSB}}_{n}) -\frac{n}{6}(2\cdot D^{\text{MSB}}_{n-1}+D^{\text{LSB}}_{n-1})
\end{align}$$

After scaling, we obtain
$$
V_{\text{rx}}  = -l\cdot(2 \cdot D^{\text{MSB}}_{n+1}+D^{\text{LSB}}_{n+1})+ m\cdot(2\cdot D^{\text{MSB}}_{n}+D^{\text{LSB}}_{n}) - n \cdot(2\cdot D^{\text{MSB}}_{n-1}+D^{\text{LSB}}_{n-1})
$$
Where $C_{-1} = l$, $C_0 = m$ and $C_{1}=n$, which is same with that of NRZ



## Eye Linearity vs. RLM (Relative Level Mismatch)

> Chaowaroj (Max) Wanotayaroj. Introduction to PAM4 [[https://indico.cern.ch/event/979659/contributions/4127016/attachments/2159338/3642883/PAM4Eval%20-%20Dec2020%20Seminar.pdf](https://indico.cern.ch/event/979659/contributions/4127016/attachments/2159338/3642883/PAM4Eval%20-%20Dec2020%20Seminar.pdf)]

*TODO* &#128197;





## Tx Measurements

> PAM4 Transmitter Test Challenges [[https://harrisburg.psu.edu/files/pdf/16861/2019/05/06/tektronix_penn_state_si_april_12_2019.pdf](https://harrisburg.psu.edu/files/pdf/16861/2019/05/06/tektronix_penn_state_si_april_12_2019.pdf)]
>
> PAM4 Signaling in High Speed Serial Technology: Test, Analysis, and Debug [[https://download.tek.com/document/55W_60273_1_HR_Letter.pdf](https://download.tek.com/document/55W_60273_1_HR_Letter.pdf)]
>
> PCIe 7.0 Introduction PCIe 6.0 Anritsu/Tektronix Solution [[https://map-assets.tek.com/map-assets/emea/pdf-files/PCIe7_0_Intro_PCIe_6_0_Solution.pdf](https://map-assets.tek.com/map-assets/emea/pdf-files/PCIe7_0_Intro_PCIe_6_0_Solution.pdf)]
>
> Mike Hertz, Teledyne LeCroy: WEBINAR PAM4 Analysis and Measurement Considerations
>
> Brandon Gore, Samtec, DesignCon 2025, Transmitter Power Spectral Density Noise Impact for 200 Gb/s PAM 4 per lane [[pdf](https://suddendocs.samtec.com/notesandwhitepapers/samtec-dc25-paper-transmitter-power-spectral-density-noise-impact-for-200g-pam4-per-lane.pdf)] [[slides](https://suddendocs.samtec.com/notesandwhitepapers/samtec-dc25-ppt-transmitter-power-spectral-density-noise-impact-for-200g-pam4-per-lane.pdf)]



*TODO* &#128197;



### TX Jitter Measurement

> PCI-SIG, Update-on-PCIe8p0-Scope-bandwidth-study-and-jitter-measurement-Intel-2025-12-18_v3

![image-20260426211026901](tx/image-20260426211026901.png)



### Linear Fit Pulse Response (LFPR)

> Hsinho Wu, Intel. DesignCon 2021: SNDR Analysis & Its Impacts on Link Performance
>
> Christiaan Bil (Intel), DesignCon 2026. An Experimental Study of PCIe Transmitter Equalization Preset Measurement Methods for 64 and 128 GT/s PAM4 Signaling
>
> Dhruv Gupta, DesignCon 2026. PAM4 measurements through lossy channels – why oscilloscope CDR emulation matters

*TODO* &#128197;



### SNDR

> Marianne Nourzad, July 2nd, 2020 PCI-SIG ® EWG Meeting, *PCIE Gen6 TX SNDR Methodology Discussion*
>
> Pegah Alavi (Keysight Technologies) DesignCon 2025: *PCI Express & PAM4: Balancing Silicon and interconnect interdependencies for 128 GT/s*
>
> Rick Eads, Pegah Alavi, Randy Garrett, Keysight Technologies) DesignCon 2025, *The Road to PCIe 7.0: Advanced Testing Challenges at 64 GBaud PAM4*  [[https://www.keysight.com/us/en/assets/9925-01141/seminar-materials/KEF-DesignCon-2025-PCIe-Eads-Presentation.pdf](https://www.keysight.com/us/en/assets/9925-01141/seminar-materials/KEF-DesignCon-2025-PCIe-Eads-Presentation.pdf)]

![image-20260607090715624](tx/image-20260607090715624.png)

![image-20260427232519514](tx/image-20260427232519514.png)



### RLM Measurement Based on Multi-pulse Extraction

![image-20260427224538461](tx/image-20260427224538461.png)



![image-20260427224752487](tx/image-20260427224752487.png)



## reference

Jan Mulder, ISSCC2015 T5: High-Speed Current-Steering DACs

Jihwan Kim, ISSCC2019 F5: Design Techniques for a 112Gbs PAM-4 Transmitter

—, Intel, SNU Summer 2021 [Topic] "A 200Gb/s CMOS Transmitter: Challenges and Overcoming Design Techniques" [[https://youtu.be/w3lb_1TwdeE](https://youtu.be/w3lb_1TwdeE)]

—, CICC 2022, ES4-4: Transmitter Design for High-speed Serial Data Communications

Friedel Gerfers, ISSCC2021 T6: Basics of DAC-based Wireline Transmitters

Noman Hai, Synopsys. CICC 2025 Circuit Insights: Basics of Wireline Transmitter Circuits [[https://youtu.be/oofViBGlrjM](https://youtu.be/oofViBGlrjM)]

—, Synopsys. Design Challenges Of High-Speed Wireline Transmitters [[https://semiengineering.com/design-challenges-of-high-speed-wireline-transmitters/](https://semiengineering.com/design-challenges-of-high-speed-wireline-transmitters/)]

—, Synopsys. CMOS Circuit Techniques for Wireline Transmitters [[https://www.synopsys.com/webinars/wireline-transmitters-part-1.html](https://www.synopsys.com/webinars/wireline-transmitters-part-1.html)]

Vivek Gurumoorthy, Marvell, ISSCC 2025 Circuit Insights: *Circuits for Optical Communication*

Tod Dickson, IBM IEEE San Diego 2020. High-Speed CMOS Serial Transmitters for 56-112Gb/s Electrical Interconnects [[https://www.youtube.com/watch?v=g1pcZabsRNc](https://www.youtube.com/watch?v=g1pcZabsRNc)]

B. Razavi, "Design Techniques for High-Speed Wireline Transmitters," in IEEE Open Journal of the Solid-State Circuits Society, vol. 1, pp. 53-66, 2021 [[https://www.seas.ucla.edu/brweb/papers/Journals/BROJSSCSep21.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/BROJSSCSep21.pdf)]

T. Chan Carusone, T. O. Dickson, S. Palermo, S. Shekhar and M. Mansuri, "Modern Wireline Transceivers," in *IEEE Journal of Solid-State Circuits*, vol. 61, no. 2, pp. 395-422, Feb. 2026 [[https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11311714](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11311714)]

---

Yvain Thonnart, CEA-LIST. ISSCC2021 T8: On-Chip Interconnects: Basic Concepts, Designs and Future Opportunities

Mozhgan Mansuri. ISSCC2021 SC3: Clocking, Clock Distribution, and Clock Management in Wireline/Wireless Subsystems

Sam Palermo. High-Performance SERDES Design" Online Course (2025):  Current-Mode DAC TX [[https://youtu.be/A2VsvCPDWxk](https://youtu.be/A2VsvCPDWxk)]

PCIe® 6.0 Specification: The Interconnect for I/O Needs of the Future PCI-SIG® Educational Webinar Series, [[https://pcisig.com/sites/default/files/files/PCIe%206.0%20Webinar_Final_.pdf](https://pcisig.com/sites/default/files/files/PCIe%206.0%20Webinar_Final_.pdf)]

---

CC Chen, Why TX Driver in a SerDes? [[https://youtu.be/_3vJzohIcsA](https://youtu.be/_3vJzohIcsA)]

—, Why Voltage Mode Driver in a SerDes? [[https://youtu.be/QSyh94vZODA](https://youtu.be/QSyh94vZODA)]

—, Why Current Mode TX Driver in a SerDes? [[https://youtu.be/L0YF8Fi1QwA](https://youtu.be/L0YF8Fi1QwA)]

—, Why TXFFE? [[https://youtu.be/BVM3HMCVtuA](https://youtu.be/BVM3HMCVtuA)]

—, Why NOT TXFFE-Only? [[https://youtu.be/QLuV6HIm7kY](https://youtu.be/QLuV6HIm7kY)]

—, Why DAC-based TX Driver in a SerDes? [[https://youtu.be/yLnGF-fmq_Q](https://youtu.be/yLnGF-fmq_Q)]

—, Why A T-Coil for A Voltage-Mode Transmitter? [[https://youtu.be/2iCVcPA9-OU](https://youtu.be/2iCVcPA9-OU)]

—, Why Do CML Transmitters Use T-Coils? [[https://youtu.be/YrcAUYEu4gM](https://youtu.be/YrcAUYEu4gM)]

—, Why DC Coupling or AC Coupling between TX & RX in Serial Interface? [[https://youtu.be/f87cSjKhyrc](https://youtu.be/f87cSjKhyrc)]
