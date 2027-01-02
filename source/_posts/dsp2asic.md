---
title: DSP to ASIC
date: 2025-11-12 10:18:46
tags:
categories:
- link
mathjax: true
---

<span style="background-color:yellow">Fixed-point (FXP) hardware implementation</span>

![image-20261212210503567](dsp2asic/image-20261212210503567.png)


## digital FFE

> M. A. Kossel *et al*., "8.3 An 8b DAC-Based SST TX Using Metal Gate Resistors with 1.4pJ/b Efficiency at 112Gb/s PAM-4 and 8-Tap FFE in 7nm CMOS," *2021 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2021, pp. 130-132 [[https://sci-hub.ru/10.1109/ISSCC42613.2021.9365784](https://sci-hub.ru/10.1109/ISSCC42613.2021.9365784)]
>
> Z. Guo et al., "6.2 A 112.5Gb/s ADC-DSP-Based PAM-4 Long-Reach Transceiver with >50dB Channel Loss in 5nm FinFET," 2022 IEEE International Solid-State Circuits Conference (ISSCC), San Francisco, CA, USA, 2022, pp. 116-118 [[https://sci-net.xyz/10.1109/ISSCC42614.2022.9731650](https://sci-net.xyz/10.1109/ISSCC42614.2022.9731650)]
>
> Y. Choi, S. Jang and G. Kim, "Area Optimization of the Feed-Forward Equalizer for ADC-Based High-Speed Wireline Receiver Using Channel Characteristics," 2024 International Conference on Electronics, Information, and Communication (ICEIC), Taipei, Taiwan, 2024, pp. 1-3 [[https://sci-net.xyz/10.1109/ICEIC61013.2024.10457088](https://sci-net.xyz/10.1109/ICEIC61013.2024.10457088)]

**FFE is a symbol-by-symbol linear equalizer** with an architecture **independent of the modulation**
**format**. The digital FFE is implemented in a parallel manner with a slice count that often matches or exceeds the ADC time-interleaving factor

![image-20261028222012681](dsp2asic/image-20261028222012681.png)

![image-20261030002000362](dsp2asic/image-20261030002000362.png)



###  Parallel implementation

> Gain Kim, 2023. Equalization, Architecture, and Circuit Design for High-Speed Serial Link Receiver [[www.theise.org/...](https://www.theise.org/wp-content/uploads/2023/10/Analog_1_%EA%B9%80%EA%B0%80%EC%9D%B8%EA%B5%90%EC%88%98%EB%8B%98_DGIST_LectureNote-Min-Jae-Seo.pdf)]

![image-20261205155703119](dsp2asic/image-20261205155703119.png)

<span style="background-color:yellow">word boundary can be handled by flip-flops, which latch data from previous word</span>

![image-20261212210314371](dsp2asic/image-20261212210314371.png)

```systemverilog
// Register three consecutive 1-bit symbols at end of word
reg data0;
reg data1;
reg data2;

always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        data0 <= 1'b0;
        data1 <= 1'b0;
        data2 <= 1'b0;
    end else begin
        data0 <= din[29];
        data1 <= din[30];
        data2 <= din[31];
    end
end
```



### Floating-tap FFE

> M. Pisati et al., "6.3 A Sub-250mW 1-to-56Gb/s Continuous-Range PAM-4 42.5dB IL ADC/DAC-Based Transceiver in 7nm FinFET," 2019 IEEE International Solid-State Circuits Conference - (ISSCC), San Francisco, CA, USA, 2019, pp. 116-118 [[https://sci-hub.ru/10.1109/ISSCC.2019.8662428](https://sci-hub.ru/10.1109/ISSCC.2019.8662428)]
>
> —, "A 243-mW 1.25–56-Gb/s Continuous Range PAM-4 42.5-dB IL ADC/DAC-Based Transceiver in 7-nm FinFET," in IEEE Journal of Solid-State Circuits, vol. 55, no. 1, pp. 6-18, Jan. 2020 [[https://sci-hub.ru/10.1109/JSSC.2019.2936307](https://sci-hub.ru/10.1109/JSSC.2019.2936307)]

a.k.a <span style="background-color:yellow">**Reflection Canceller FFE (FFE-R)**</span>

![image-20261028220525560](dsp2asic/image-20261028220525560.png)

![image-20261204232807073](dsp2asic/image-20261204232807073.png)


In general, FFE output sample contains contributions from several transmitted symbols due to convolution operation, but the impulse response of a single-tap FFE can also approximate a discrete Dirac function

$$
h_\text{CTLE}[0] \cdot \text{FFE-R}[k] + h_\text{CTLE}[k] = 0 \quad \Longrightarrow \quad \text{FFE-R}[k] = -\frac{h_\text{CTLE}[k]}{h_\text{CTLE}[0]}
$$

where assuming $h_\text{CTLE}[k]$ is reflection cursor

![image-2026-12-05_10-25](dsp2asic/image-2026-12-05_10-25.png)

---

> A. Mostafa *et al*., "7.2: A 2.2pJ/b 212.5Gb/s PAM-4 Transceiver with >46dB Reach in 5nm FinFET," *2025 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2025, pp. 138-140 [[https://sci-net.xyz/10.1109/ISSCC49661.2025.10904591](https://sci-net.xyz/10.1109/ISSCC49661.2025.10904591)]

![image-20261212224931238](dsp2asic/image-20261212224931238.png)



## digital DFE

> Synopsys Italia, Tech Talk: Introduction to DSP-based SerDes [[https://youtu.be/puEP0DlVZGI](https://youtu.be/puEP0DlVZGI)]
>
> S. Jang, J. Lee, Y. Choi, D. Kim and G. Kim, "Recent Advances in Ultrahigh-Speed Wireline Receivers With ADC-DSP-Based Equalizers," in IEEE Open Journal of the Solid-State Circuits Society, vol. 4, pp. 290-304, 2024 [[https://ieeexplore.ieee.org/document/10767763](https://ieeexplore.ieee.org/document/10767763)]

**DFE is a nonlinear equalizer** that directly subtracts ISI based on previous symbol decisions. Unlike an FFE,
**meeting the critical timing paths in DFE is difficult due to the feedback paths** and the **inability to perform pipelining in a straightforward manner**

![image-20261205155621560](dsp2asic/image-20261205155621560.png)



### Loop-Unrolled DFE (LU-DFE)

> Y. Lu and E. Alon, "Design Techniques for a 66 Gb/s 46 mW 3-Tap Decision Feedback Equalizer in 65 nm CMOS," in IEEE Journal of Solid-State Circuits, vol. 48, no. 12, pp. 3243-3257, Dec. 2013 [[https://sci-hub.ru/10.1109/JSSC.2013.2278804](https://sci-hub.ru/10.1109/JSSC.2013.2278804)]
>
> S. Kasturia and J. H. Winters, "Techniques for high-speed implementation of nonlinear cancellation," in IEEE Journal on Selected Areas in Communications, vol. 9, no. 5, pp. 711-717, June 1991 [[http://www.jackwinters.com/00087640.pdf](http://www.jackwinters.com/00087640.pdf)]

![image-20261204203106621](dsp2asic/image-20261204203106621.png)

![image-20261205162303477](dsp2asic/image-20261205162303477.png)

<span style="color:blue">Note that the adders in the pre-computation part can be replaced by adding an offset to each comparator, however, this does not bring any practical difference in terms of logical complexity and area</span>

![image-20250525191101301](dsp2asic/image-20250525191101301.png)

Corresponding to the three distinct voltage thresholds in the *PAM4* systems, it would need *12 slicers, 3 multiplexers*, and *one thermometer-to-binary decoder* in each deserialized data path, even if only one tap of the DFE is unrolled

---

![image-20261205160212059](dsp2asic/image-20261205160212059.png)

---

> Gain Kim, 2023. Equalization, Architecture, and Circuit Design for High-Speed Serial Link Receiver [[www.theise.org/...](https://www.theise.org/wp-content/uploads/2023/10/Analog_1_%EA%B9%80%EA%B0%80%EC%9D%B8%EA%B5%90%EC%88%98%EB%8B%98_DGIST_LectureNote-Min-Jae-Seo.pdf)]

![image-20261212211130951](dsp2asic/image-20261212211130951.png)



### Look-Ahead DFE (LA-DFE)

> K. K. Parhi, "Pipelining of parallel multiplexer loops and decision feedback equalizers," 2004 IEEE International Conference on Acoustics, Speech, and Signal Processing, Montreal, QC, Canada, 2004, pp. V-21 [[https://sci-hub.ru/10.1109/ICASSP.2004.1327037](https://sci-hub.ru/10.1109/ICASSP.2004.1327037)]
>
> —, "Design of multigigabit multiplexer-loop-based decision feedback equalizers," in IEEE Transactions on Very Large Scale Integration (VLSI) Systems, vol. 13, no. 4, pp. 489-493, April 2005 [[https://sci-hub.ru/10.1109/TVLSI.2004.842935](https://sci-hub.ru/10.1109/TVLSI.2004.842935)]

a.k.a. <span style="background-color:yellow">**Look-Ahead Multiplexing DFE**</span>

To further **relax the timing constraint of a feedback loop involving multiplexers**, the lookahead multiplexing technique has been developed — <span style="color:blue">**Look-ahead** architecture **reduces the mux count in the loop critical path**</span>

![image-20261030001716855](dsp2asic/image-20261030001716855.png)



![image-20261205163037303](dsp2asic/image-20261205163037303.png)



![image-20261205163629869](dsp2asic/image-20261205163629869.png)

### Look-Break DFE (LB-DFE)

> D. Kim et al., "A Loop-Break Decision Feedback Equalizer for DAC/ADC-DSP-Based Wireline Transceivers," in IEEE Transactions on Circuits and Systems I: Regular Papers, vol. 71, no. 11, pp. 5115-5128, Nov. 2024 [[https://sci-net.xyz/10.1109/TCSI.2024.3435696](https://sci-net.xyz/10.1109/TCSI.2024.3435696)]

*TODO* &#128197;




### Sliding-Block DFE 

> J. Bailey *et al*., "8.8 A 112Gb/s PAM-4 Low-Power 9-Tap Sliding-Block DFE in a 7nm FinFET Wireline Receiver," *2021 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2021, pp. 140-142 [[https://sci-hub.ru/10.1109/ISSCC42613.2021.9365853](https://sci-hub.ru/10.1109/ISSCC42613.2021.9365853)]
>
> —, "A 112-Gb/s PAM-4 Low-Power Nine-Tap Sliding-Block DFE in a 7-nm FinFET Wireline Receiver," in IEEE Journal of Solid-State Circuits, vol. 57, no. 1, pp. 32-43, Jan. 2022 [[https://sci-hub.jp/10.1109/JSSC.2021.3109167](https://sci-hub.jp/10.1109/JSSC.2021.3109167)]

![image-20261028220525560](dsp2asic/image-20261028220525560.png)

![image-20261028220745240](dsp2asic/image-20261028220745240.png)







## 1+αD Partial Response

> D. Pfaff *et al*., "7.3 A 224Gb/s 3pJ/b 40dB Insertion Loss Transceiver in 3nm FinFET CMOS," *2024 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2024, pp. 128-130 [[https://sci-net.xyz/10.1109/ISSCC49657.2024.10454537](https://sci-net.xyz/10.1109/ISSCC49657.2024.10454537)]
>
> Synopsys PHY IP PCIe7 PHY x4 for TSMC 3PFF Databook, *dwc_pcie7phy_tsmc3pff_x4ns* — Product Code: J132-0, PHY Version: 1.05a February 23, 2026 [[https://bbs.eetop.cn/thread-996408-1-1.html](https://bbs.eetop.cn/thread-996408-1-1.html)]
>
> Y. Choi et al., "A Low-Latency Reconstruction-Based Symbol Error Correction for PAM-4 DSP-Based Wireline Receivers," in IEEE Transactions on Circuits and Systems I: Regular Papers, vol. 73, no. 11, pp. 7703-7716, Nov. 2026, doi: 10.1109/TCSI.2026.3722199.
>
> Hongming Yang and G. Mathew, "Joint design of optimum partial response target and equalizer for recording channels with jitter noise," in *IEEE Transactions on Magnetics*, vol. 42, no. 1, pp. 70-77, Jan. 2006 [[https://sci-hub.ru/10.1109/TMAG.2005.860308](https://sci-hub.ru/10.1109/TMAG.2005.860308)]



![image-20261117235950522](dsp2asic/image-20261117235950522.png)



---

> D. Kwon, D. Kim, Y. Choi, Y. Leblebici and G. Kim, "Fixed-Point Implementation Analysis of MLSE Receiver DSP for High-Speed Wireline Transceivers," *2026 IEEE International Symposium on Circuits and Systems (ISCAS)*, Shanghai, China, 2026, pp. 2076-2080, doi: 10.1109/ISCAS66217.2026.11562189.

![image-20261204233507039](dsp2asic/image-20261204233507039.png)

![image-20261204234359135](dsp2asic/image-20261204234359135.png)

For $(1+D)$ partial-response target, i.e. $h_0=h_1=-3,-1,1,3$
$$
y_o = h_0+h_1 \in \{-6,-4,-2,0,2,4,6\}
$$
therefore, there are **7** peak in normalized symbol amplitude distribution shown as Fig. 7(c)


For $(1+0.25D)$ partial-response target, i.e. $h_0=h_1=-3,-1,1,3$
$$
y_o = h_0+h_1 \in \{-3.75,-3.25,-2.75,-2.25,-1.75,-1.25,-0.75,-0.25,
0.25,0.75,1.25,1.75,2.25,2.75,3.25,3.75\}
$$

Thus, the original PAM4 signal has 4 amplitude levels, but considering one post-cursor ISI contribution, there are **16** possible output amplitudes.



---

Assuming *Zero-forcing FFE* are adapted for one-tap DFE with $1+b_1z^{-1}$, then FFE input response is

$$
X(z^{-1}) H_\text{FFE}(z^{-1}) = 1 + b_1 z^{-1} \quad \Longrightarrow \quad X(z^{-1}) = \frac{1 + b_1 z^{-1}}{H_\text{FFE}(z^{-1})}
$$

where $H_\text{FFE}$ and $1 + b_1 z^{-1}$ can be obtained from their coefficients



---

| Target           | Precursor | Main cursor | Postcursor 1 | Postcursor 2+ |
| ---------------- | --------- | ----------- | ------------ | ------------- |
| Conventional FFE | 0         | 1           | 0            | 0             |
| $1+0.5D$         | 0         | 1           | 0.5          | 0             |
| $1+D$            | 0         | 1           | 1            | 0             |

For conventional FFE adaptation,
$$
e_n=d_n-y_n \qquad \qquad  w_k(n+1)=w_k(n)+\mu e_nx_{n-k}
$$

For partial-response FFE adaptation, simply change the desired response to

$$
r_n=d_n+\alpha d_{n-1}
$$

Therefore,

$$
\boxed{e_n=d_n+\alpha d_{n-1}-y_n}
$$

The LMS update remains unchanged.

$$
\boxed{ w_k(n+1)=w_k(n)+ \mu\left(d_n+\alpha d_{n-1}-y_n\right)x_{n-k} }
$$

The corresponding objective function is
$$
J(\mathbf w)= E\left[\left(y_n-d_n-\alpha d_{n-1}\right)^2\right]
$$

**Only the error generation logic needs to change.**



### 1+D pulse shaping

> B. Zhang *et al*., "6.1 A 112Gb/s Serial Link Transceiver With 3-tap FFE and 18-tap DFE Receiver for up to 43dB Insertion Loss Channel in 7nm FinFET Technology," *2023 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2023, pp. 5-7 [[https://sci-net.xyz/10.1109/ISSCC42615.2023.10067657](https://sci-net.xyz/10.1109/ISSCC42615.2023.10067657)]
>
> —, "A 112-Gb/s Serial Link Transceiver With Three-Tap FFE and 18-Tap DFE Receiver for up to 43-dB Insertion Loss Channel in 7-nm FinFET Technology," in *IEEE Journal of Solid-State Circuits*, vol. 59, no. 1, pp. 8-18, Jan. 2024 [[https://sci-net.xyz/10.1109/JSSC.2023.3313524](https://sci-net.xyz/10.1109/JSSC.2023.3313524)]

![image-20261213002442962](dsp2asic/image-20261213002442962.png)





### 1+0.5D pulse shaping

> T. Toifl *et al*., "A 0.3PJ/Bit 112GB/S PAM4 1+0.5D TX-DFE Precoder and 8-Tap FFE in 14NM CMOS," *2018 IEEE Symposium on VLSI Circuits*, Honolulu, HI, USA, 2018, pp. 53-54 [[https://sci-hub.ru/10.1109/VLSIC.2018.8502302](https://sci-hub.ru/10.1109/VLSIC.2018.8502302)]
>
> Jihwan Kim, ISSCC2019 F5: Design Techniques for a 112Gbs PAM-4 Transmitter

**The first postcursor is intentionally retained at 50% of the main cursor.** More precisely, $1+0.5D$ is the target **end-to-end pulse response** at the RX slicer.
$$
\boxed{ H_{\mathrm{TX-FFE}}(D) H_{\mathrm{Channel}}(D) H_{\mathrm{RX-EQ}}(D) \approx 1+0.5D }
$$

The TX output pulse itself need not be $1+0.5D$

The advantage is that retaining $h_1=0.5$ relaxes the high-frequency equalization requirement, reducing noise enhancement while eliminating the critical 1-UI RX-DFE feedback loop



---

> A. Cevrero, P. A. Francese, M. A. Kossel, C. I. Menolfi, I. Özkaya, and T. H. Toifl, "PAM-4 transmitter precoder for 1+0.5D PR channels," U.S. Patent 10 205 525 B1, Feb. 12, 2019. [[https://patents.google.com/patent/US10205525B1/en](https://patents.google.com/patent/US10205525B1/en)]
>
> —, "6.1 A 100Gb/s 1.1pJ/b PAM-4 RX with Dual-Mode 1-Tap PAM-4 / 3-Tap NRZ Speculative DFE in 14nm CMOS FinFET," *2019 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2019, pp. 112-114 [[https://sci-hub.ru/10.1109/ISSCC.2019.8662495](https://sci-hub.ru/10.1109/ISSCC.2019.8662495)]

<span style="color:white; background-color:black">$1+0.5D$ pulse shaping generated by **TX FFE**</span>

![image-20261213180639879](dsp2asic/image-20261213180639879.png)

<span style="background-color:yellow">**Tomlinson-Harashima Precoding (THP)**</span>



---

> Y. -P. Lin, Y. -C. Jao, W. -H. Hsieh and P. -J. Peng, "7.6 A 2.06pJ/b 106.25Gb/s PAM-4 Receiver with 3-Tap FFE and 1-Tap Speculative DFE in 28nm CMOS," *2025 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2025, pp. 146-148 [[https://sci-net.xyz/10.1109/ISSCC49661.2025.10904743](https://sci-net.xyz/10.1109/ISSCC49661.2025.10904743)]

<span style="color:white; background-color:black">$1+0.5D$ pulse shaping generated by **RX FFE**</span>

using a 3-tap **RX FFE to adaptively** generate a $1+0.5D$ response for the 1-tap speculative DFE

![image-20261213175839394](dsp2asic/image-20261213175839394.png)

![image-20261213180513706](dsp2asic/image-20261213180513706.png)



![image-20261212230524455](dsp2asic/image-20261212230524455.png)



### 1+αD generation

> Mike Li, Hsinho Wu, Masashi Shimanouchi, Itamar Levin, Ariel Cohen, Ilia Radashkevich Intel Sept 4th, 2023, *Reference Receiver FFE with Floating Taps in COM Methodology* [[https://www.ieee802.org/3/dj/public/23_09/lim_3dj_05_2309.pdf](https://www.ieee802.org/3/dj/public/23_09/lim_3dj_05_2309.pdf)]

<span style="color:white; background-color:black">**Method A — Fixed partial-response target**</span>

For conventional full-response FFE adaptation,

$$
e_n=h_0a_n-y_n
$$

![image-20270102163930602](dsp2asic/image-20270102163930602.png)

For partial-response FFE adaptation, simply modify the error to

$$
\boxed{e_n=h_0(a_n+\alpha a_{n-1})-y_n}
$$

The LMS update remains unchanged.

$$
w_i[n+1]=w_i[n]+\mu e_nx_{n-i}
$$

| Mode          | LMS error                   |
| ------------- | --------------------------- |
| Full response | $h_0a_n-y_n$              |
| $1+0.5D$    | $h_0(a_n+0.5a_{n-1})-y_n$ |
| $1+D$       | $h_0(a_n+a_{n-1})-y_n$    |

During training, use known transmitted symbols. During decision-directed adaptation, use appropriately aligned recovered decisions.

![image-20270102163958544](dsp2asic/image-20270102163958544.png)



---

> Adam Healey Broadcom Inc. May 2023 (r0), *Considerations for use of the MLSE model in COM* [[https://www.ieee802.org/3/dj/public/23_05/healey_3dj_01_2305.pdf](https://www.ieee802.org/3/dj/public/23_05/healey_3dj_01_2305.pdf)]

<span style="color:white; background-color:black">**Method B — Reuse conventional FFE + DFE adaptation**</span>

![image-20270102173958292](dsp2asic/image-20270102173958292.png)

To enforce a specified partial response, impose

$$
\boxed{h_1=\alpha h_0}
$$

where $\alpha$ is a programmable constant.

The adaptation error becomes

$$
e_n=h_0(\hat a_n+\alpha\hat a_{n-1}) -y_{\mathrm{FFE},n}
$$

Since $h_1$ depends on $h_0$, applying the chain rule gives

$$
\frac{\partial e_n}{\partial h_0} =\hat a_n+\alpha\hat a_{n-1}
$$

Therefore, the LMS update equations become

$$
\boxed{ \begin{aligned} w_i[n+1]&=w_i[n]+\mu_w e_nx_{n-i},\quad i\ne0\\ h_0[n+1]&=h_0[n]-\mu_0e_n (\hat a_n+\alpha\hat a_{n-1})\\ h_1[n+1]&=\alpha h_0[n+1] \end{aligned} }
$$

**Only one independent cursor amplitude needs to be adapted**






## MLSD (MLSE) implementation

> D. Kwon, D. Kim, Y. Choi, Y. Leblebici and G. Kim, "Fixed-Point Implementation Analysis of MLSE Receiver DSP for High-Speed Wireline Transceivers," 2026 IEEE International Symposium on Circuits and Systems (ISCAS), Shanghai, China, 2026, pp. 2076-2080, doi: 10.1109/ISCAS66217.2026.11562189.
>
> D. Pfaff *et al*., "7.3 A 224Gb/s 3pJ/b 40dB Insertion Loss Transceiver in 3nm FinFET CMOS," *2024 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2024, pp. 128-130 [[https://sci-net.xyz/10.1109/ISSCC49657.2024.10454537](https://sci-net.xyz/10.1109/ISSCC49657.2024.10454537)]
>
> H. Yueksel et al., "Design Techniques for High-Speed Multi-Level Viterbi Detectors and Trellis-Coded-Modulation Decoders," in IEEE Transactions on Circuits and Systems I: Regular Papers, vol. 65, no. 10, pp. 3529-3542, Oct. 2018 [[https://sci-hub.ru/10.1109/TCSI.2018.2803735](https://sci-hub.ru/10.1109/TCSI.2018.2803735)]
>
> S. Song, K. D. Choo, T. Chen, S. Jang, M. P. Flynn and Z. Zhang, "A Maximum-Likelihood Sequence Detection Powered ADC-Based Serial Link," in IEEE Transactions on Circuits and Systems I: Regular Papers, vol. 65, no. 7, pp. 2269-2278, July 2018 [[https://sci-hub.ru/10.1109/TCSI.2017.2775619](https://sci-hub.ru/10.1109/TCSI.2017.2775619)]


<span style="color:white; background-color:black">**Full State MLSD**, **Reduced State MLSD**</span>

![image-20261030000416472](dsp2asic/image-20261030000416472.png)

![image-20261030000537331](dsp2asic/image-20261030000537331-1793290420270-3.png)





## Phase Accumulator in Custom-Logic

> G. R. Gangasani et al., "A 32 Gb/s Backplane Transceiver With On-Chip AC-Coupling and Low Latency CDR in 32 nm SOI CMOS Technology," in IEEE Journal of Solid-State Circuits, vol. 49, no. 11, pp. 2474-2489, Nov. 2014 [[https://sci-hub.ru/10.1109/JSSC.2014.2340574](https://sci-hub.ru/10.1109/JSSC.2014.2340574)]

![image-20261204220950876](dsp2asic/image-20261204220950876.png)



## Time-Division Data Conversion

<span style="color:white; background-color:black">**wide_to_narrow**</span>

![image-20261024105219428](dsp2asic/image-20261024105219428.png)

```verilog
module wide_to_narrow
(
    clk2x,
    clk1x,
    datain,
    dataout_clk2x
);

input         clk2x;
input         clk1x;
input  [31:0] datain;
output [15:0] dataout_clk2x;

// **********************************************

reg  [31:0] datain_sync;
reg  [15:0] dataout_clk2x;
wire [15:0] dataout_clk2x_nxt;

// Flop the data first with clk2x. Reset is not required as it is a datapath and
// default (reset) value of the flops are don't care.
// ************************************************

always @(posedge clk2x)
begin
    datain_sync <= datain;
end

// Select the lower and upper halves from datain_sync
// ************************************************

assign dataout_clk2x_nxt = !clk1x ? datain_sync[15:0] : datain_sync[31:16];

// Flop the selected 16 bit data with clk2x and drive out
// ************************************************

always @(posedge clk2x)
begin
    dataout_clk2x <= dataout_clk2x_nxt;
end

endmodule
```

![wide_to_narrow](dsp2asic/wide_to_narrow.svg)





<span style="color:white; background-color:black">**narrow_to_wide**</span>

![image-20261024105422220](dsp2asic/image-20261024105422220.png)

```verilog
module narrow_to_wide
(
    clk2x,
    clk1x,
    data16,
    data32_clk1x
);

input         clk2x;
input         clk1x;
input  [15:0] data16;
output [31:0] data32_clk1x;

// ************************************************

reg [15:0] data16_tmp;
reg [31:0] data32_clk1x, data32_clk1x_nxt;

/*
Store temporary data into a register so that we can use 16 bits
of incoming data along with the 16 bits of tmp data stored in
previous cycle to form 32 bits of data.

These 32 bits of data is flopped with clk1x, and this happens
for every two-clock periods of clk2x.

When data is passed from 2x (fast) to the 1x (slow) domain,
make sure that there is enough delay in the data path to avoid
set-up/hold violation in the immediate rising edge of 1x clock.
The data should have more delay in the path to pass beyond
the immediate rising edge of 1x clock.
*/

// ************************************************

always @(posedge clk2x)
begin
    data16_tmp <= #2 data16;
end

// Form the 32-bit data
assign data32_clk1x_nxt = {data16[15:0], data16_tmp[15:0]};

// Flop the selected 16 bit data with clk2x and drive out
always @(posedge clk1x)
begin
    data32_clk1x <= data32_clk1x_nxt;
end

endmodule
```

![narrow_to_wide](dsp2asic/narrow_to_wide.svg)







## RTL Examples

> Wei Yet, MakerCode RTL Challenge [[https://github.com/Weiyet/MakerCode_RTLChallenge](https://github.com/Weiyet/MakerCode_RTLChallenge)]

### decimation_filter

<span style="color:white; background-color:black">**Filter Equation**</span>

```
filtered[n] = (1*x[n] + 3*x[n-1] + 3*x[n-2] + 1*x[n-3]) / 8
y[k] = filtered[k*DECIMATION_FACTOR]
```

```bash
iverilog -g2012 -o sim.vvp solution.sv tb.sv

vvp sim.vvp +VCDFILE=output.vcd


```



```verilog
module decimation_filter #(
    parameter DATA_WIDTH = 8,
    parameter DECIMATION_FACTOR = 4
)(
    input  wire                       clk,
    input  wire                       reset,
    input  wire signed [DATA_WIDTH-1:0]    data_in,
    input  wire                       data_valid_in,
    output wire signed [DATA_WIDTH-1:0]    data_out,
    output wire                       data_valid_out
);

    localparam COUNTER_WIDTH = $clog2(DECIMATION_FACTOR);
    
    // FIR filter coefficients: [1, 3, 3, 1] (normalized by 8)
    reg signed [DATA_WIDTH-1:0] x1, x2, x3;
    reg signed [DATA_WIDTH+3:0] filtered;
    reg [COUNTER_WIDTH-1:0] sample_counter;
    reg valid_out_reg;
    reg signed [DATA_WIDTH-1:0] output_reg;
    
    always @(posedge clk) begin
        if (reset) begin
            x1 <= {DATA_WIDTH{1'b0}};
            x2 <= {DATA_WIDTH{1'b0}};
            x3 <= {DATA_WIDTH{1'b0}};
            sample_counter <= {COUNTER_WIDTH{1'b0}};
            valid_out_reg <= 1'b0;
            output_reg <= {DATA_WIDTH{1'b0}};
        end else if (data_valid_in) begin
            // Update delay line
            x3 <= x2;
            x2 <= x1;
            x1 <= data_in;
            
            // Apply FIR filter: (1*x[n] + 3*x[n-1] + 3*x[n-2] + 1*x[n-3]) / 8
            filtered = data_in + (x1 << 1) + x1 + (x2 << 1) + x2 + x3;
            
            // Increment sample counter
            if (sample_counter == DECIMATION_FACTOR - 1) begin
                sample_counter <= {COUNTER_WIDTH{1'b0}};
                valid_out_reg <= 1'b1;
                output_reg <= filtered >>> 3;  // Divide by 8
            end else begin
                sample_counter <= sample_counter + 1'b1;
                valid_out_reg <= 1'b0;
            end
        end else begin
            valid_out_reg <= 1'b0;
        end
    end
    
    assign data_out = output_reg;
    assign data_valid_out = valid_out_reg;

endmodule
```

Line 34 uses **non-blocking** assignment:

```systemverilog
x1 <= data_in;   // line 34: scheduled, NOT applied yet
...
filtered = data_in + (x1<<1) + x1 + ...;  // line 37: x1 still holds OLD value
```

Non-blocking assignments don't take effect until the **end** of the current time step (after all the blocking statements in the block have run). So at line 37:

- `x1` still holds its **previous** value — i.e. the sample from the *last* `data_valid_in` cycle, which is `x[n-1]`.
- `data_in` is the **current** sample, `x[n]`.

They are different values. That's deliberate and necessary for the FIR math to be correct:

```
filtered = 1*x[n]   + 3*x[n-1] + 3*x[n-2] + 1*x[n-3]
         = data_in  + 3*x1     + 3*x2     + 1*x3
```

| Symbol    | Value at line 37 | Filter tap |
| --------- | ---------------- | ---------- |
| `data_in` | x[n] (current)   | coeff 1    |
| `x1`      | x[n-1]           | coeff 3    |
| `x2`      | x[n-2]           | coeff 3    |
| `x3`      | x[n-3]           | coeff 1    |

![image-20260619230018566](dsp2asic/image-20260619230018566.png)



### gray-code



```verilog
function automatic logic [3:0] bin2gray(input logic [3:0] bin);
    bin2gray = bin ^ (bin >> 1);
endfunction
```



```verilog
function automatic logic [3:0] bin2gray(input logic [3:0] bin);
    assign bin2gray[3] = bin[3];
    assign bin2gray[2] = bin[3] ^ bin[2];
    assign bin2gray[1] = bin[2] ^ bin[1];
    assign bin2gray[0] = bin[1] ^ bin[0];
endfunction
```

### MASH 1-1-1

> MASH-1-1-1 Noise-Shaping Truncator (DLF → DAC) [[https://github.com/raytroop/dsmwk](https://github.com/raytroop/dsmwk)]

Digital block between a **20-bit digital loop filter (DLF) output** and an **8-bit DAC input**. The 12 truncated LSBs are pushed through a MASH-1-1-1 delta-sigma modulator so the truncation error is 3rd-order noise-shaped instead of lost:

```
dac(z) = dlf(z)/2^12  -  (1 - z^-1)^3 · q(z)              (× z^-1 latency)

q ≜ e3/2^12 ∈ [0,1) LSB₈,  σ² ≈ 1/12 LSB₈²
```

where `e3` is the stage-3 accumulator residue in raw 20-bit-LSB counts (0…4095, quantizer step 2¹²) and `q` is the same error referred to the 8-bit output grid — the unit-step quantization noise of the effective 1-LSB₈ quantizer.

> <span style="color:blue">dac(z) = dlf<sub>MSB8</sub> (z)/2<sup>12</sup> + dlf<sub>LSB12</sub> (z)/2<sup>12</sup>+ q(z) · (1 - z<sup>-1</sup>)<sup>3</sup> = dlf(z)/2<sup>12</sup> +   q(z) · (1 - z<sup>-1</sup>)<sup>3</sup></span>





```
 dlf_in[19:12] ─────────────────────────────────┐
                                                ▼
 dlf_in[11:0] ──► ACC1 ──c1──────────────────► (+) ──sat[0,255]──► reg ──► dac_out[7:0]
                   │r1                          ▲
                   └──► ACC2 ──c2──(1-z⁻¹)──────┤
                         │r2                    │
                         └──► ACC3 ──c3──(1-z⁻¹)²
```



```mermaid
flowchart LR
    IN["dlf_in<br/>20 bits"] -->|"upper 8 bits"| XMSB["x_msb<br/>coarse value"]
    IN -->|"lower 12 bits"| A1["Stage 1<br/>acc1 + x_frac"]

    R1[("acc1<br/>register")] --> A1
    A1 -->|"residue r1"| R1
    A1 -->|"r1"| A2["Stage 2<br/>acc2 + r1"]
    A1 -->|"carry c1"| NC["Noise cancellation<br/>c1 + c2 − c2_d1<br/>+ c3 − 2c3_d1 + c3_d2"]

    R2[("acc2<br/>register")] --> A2
    A2 -->|"residue r2"| R2
    A2 -->|"r2"| A3["Stage 3<br/>acc3 + r2"]
    A2 -->|"carry c2"| NC
    A2 -->|"c2"| C2D1[("c2_d1<br/>z⁻¹")]
    C2D1 -->|"−c2_d1"| NC

    R3[("acc3<br/>register")] --> A3
    A3 -->|"residue r3"| R3
    A3 -->|"carry c3"| NC
    A3 -->|"c3"| C3D1[("c3_d1<br/>z⁻¹")]
    C3D1 -->|"−2c3_d1"| NC
    C3D1 --> C3D2[("c3_d2<br/>z⁻²")]
    C3D2 -->|"+c3_d2"| NC

    NC -->|"signed correction y<br/>−3…+4"| ADD["x_msb + y"]
    XMSB --> ADD
    ADD --> SAT["Clamp to 0…255"]
    SAT --> OUTREG[("Output register")]
    OUTREG --> OUT["dac_out<br/>8 bits"]
```



| Branch    | Expression                             | Range        |
| --------- | -------------------------------------- | ------------ |
| stage 1   | `c1`                                   | {0, 1}       |
| stage 2   | `(1−z⁻¹)·c2` = `c2 − c2_d1`            | {−1, 0, +1}  |
| stage 3   | `(1−z⁻¹)²·c3` = `c3 − 2·c3_d1 + c3_d2` | [−2, +2]     |
| **total** | `y`                                    | **[−3, +4]** |



```verilog
 wire signed [5:0] y =
          $signed({5'b0, c1})
        + $signed({5'b0, c2})   - $signed({5'b0, c2_d1})
        + $signed({5'b0, c3})   - $signed({4'b0, c3_d1, 1'b0})  // 2*c3_d1
        + $signed({5'b0, c3_d2});
```

Each carry is a bare bit `{0,1}`. `{5'b0, c1}` zero-extends it to 6 bits (value unchanged), and `$signed(...)` marks it for signed arithmetic. The term `{4'b0, c3_d1, 1'b0}` is `c3_d1` with a zero appended — a shift-left-by-1, i.e. `2·c3_d1` (value 0 or 2) — so the multiply costs nothing.

The reachable values of `y` and their actual bit patterns:

| value | `y[5:0]` |      | value | `y[5:0]` |
| ----: | -------- | ---- | ----: | -------- |
|    +4 | `000100` |      |     0 | `000000` |
|    +3 | `000011` |      |    −1 | `111111` |
|    +2 | `000010` |      |    −2 | `111110` |
|    +1 | `000001` |      |    −3 | `111101` |

Worked example: `c1=0, c2=0, c2_d1=1, c3=0, c3_d1=1, c3_d2=0` → `y = 0 + (0−1) + (0−2+0) = −3` → `111101`.





***clamp [-3, 259] to [0, 255]***

For `msb ∈ [3, 251]`, `x_msb + y` never leaves [0,255], the mux always takes the pass-through leg, and `dac_sat ≡ dac_sum` bit-for-bit.

```verilog
//-------------------------------------------------------------------------
// Recombine and saturate: dac = clamp(x_msb + y, 0, 2^OUT_W-1)
//   sum range [-3, 2^OUT_W-1+4] -> (OUT_W+2)-bit signed is sufficient
//   (needs 2^(OUT_W+1) >= 2^OUT_W + 4, true for any OUT_W >= 2)
//-------------------------------------------------------------------------
// explicit sign-extension of y to adder width (assumes OUT_W >= 5)
wire signed [OUT_W+1:0] y_ext   = {{(OUT_W-4){y[5]}}, y};
wire signed [OUT_W+1:0] dac_sum = $signed({2'b0, x_msb}) + y_ext;

wire [OUT_W-1:0] dac_sat =
      dac_sum[OUT_W+1] ? {OUT_W{1'b0}} :   // negative  -> 0
      dac_sum[OUT_W]   ? {OUT_W{1'b1}} :   // > max     -> 2^OUT_W-1
      dac_sum[OUT_W-1:0];
```

In a locked PLL the DLF integrator sits mid-range and the **clamp never fires** — cost: zero. It engages only during acquisition/slew, where noise is irrelevant and its job is exactly right: drive the DAC monotonically to the rail without wrapping



---

---

<span style="color:blue">***overall ENOB calculation***</span>

```
SNR  = P_sig / (P_q,in + P_dsm)          (powers add — sources are independent)
ENOB = (SNR_dB − 1.76) / 6.02
```

with everything in the same units (<span style="color:blue">LSB₈²</span> is convenient) and — critically — **both noise terms integrated in-band only** (0 … f_bw, i.e. what survives the analog filter):

| Term                                | Expression (<span style="color:blue">LSB₈²</span>, fs = f_clk) |
| ----------------------------------- | ------------------------------------------------------------ |
| Signal (full-scale sine convention) | `P_sig = FS²/8 = 256²/8 = 8192`                              |
| DSM shaped noise, in-band           | `P_dsm = (1/12)·(π⁶/7)·OSR⁻⁷`                                |
| Input quantization noise, in-band   | <span style="color:blue">P_q,in = (2⁻¹²)²/12 · κ</span>      |

**Sanity check at OSR = 50** (static input, κ=1): `P_q,in = 4.97e-9`, `P_dsm = 1.47e-11` → SNR = 122.1 dB → **ENOB = 19.98** — the DSM costs only 0.13 dB against the ideal 20.00. At OSR = 10: DSM dominates, ENOB = 16.1 



## reference

S. Palermo, S. Hoyos, S. Cai, S. Kiran and Y. Zhu, "Analog-to-Digital Converter-Based Serial Links: An Overview," in IEEE Solid-State Circuits Magazine, vol. 10, no. 3, pp. 35-47, Summer 2018 [[https://sci-hub.ru/10.1109/MSSC.2018.2844603](https://sci-hub.ru/10.1109/MSSC.2018.2844603)]

Chen, Kuan-Chang (2022) *Energy-Efficient Receiver Design for High-Speed Interconnects.* Dissertation (Ph.D.), California Institute of Technology. [[https://thesis.caltech.edu/14318/09/chen_kuan-chang_2022_thesis_final.pdf](https://thesis.caltech.edu/14318/09/chen_kuan-chang_2022_thesis_final.pdf)]

—, "A 60-Gb/s PAM4 Wireline Receiver with 2-Tap Direct Decision Feedback Equalization Employing Track-and-Regenerate Slicers in 28-nm CMOS," 2020 IEEE Custom Integrated Circuits Conference (CICC), Boston, MA, USA, 2020, pp. 1-4, [[https://sci-hub.ru/10.1109/CICC48029.2020.9075948](https://sci-hub.ru/10.1109/CICC48029.2020.9075948)]

—, "A 60-Gb/s PAM4 Wireline Receiver With 2-Tap Direct Decision Feedback Equalization Employing Track-and-Regenerate Slicers in 28-nm CMOS," in IEEE Journal of Solid-State Circuits, vol. 56, no. 3, pp. 750-762, March 2021, [[https://sci-hub.ru/10.1109/JSSC.2020.3025285](https://sci-hub.ru/10.1109/JSSC.2020.3025285)]

Gain Kim, 2023. Equalization, Architecture, and Circuit Design for High-Speed Serial Link Receiver [[www.theise.org/...](https://www.theise.org/wp-content/uploads/2023/10/Analog_1_%EA%B9%80%EA%B0%80%EC%9D%B8%EA%B5%90%EC%88%98%EB%8B%98_DGIST_LectureNote-Min-Jae-Seo.pdf)]

E-Hung Chen, MTK, ISSCC 2026 Forum *F2.3: State-of-the-Art 200+ Gb/s Electrical and Optical Interconnects*

---

B. Parhami, Computer Arithmetic: Algorithms and Hardware Designs, 2nd ed. New York, NY, USA: Oxford Univ. Press, 2010.

K. K. Mishra, Advanced Chip Design: Practical Examples in Verilog. CreateSpace Independent Publishing Platform, 2013

Brown, Stephen, and Zvonko Vranesic. Fundamentals of Digital Logic with Verilog Design. 3rd ed., McGraw-Hill Higher Education, 2014. [[pdf](https://daskalakispiros.com/files/Ebooks/Fundamentals_of_Digital_Logic_with_Verilog_Design_(3rd_edition)__ebook3000.pdf)]

X. Yang, Integrated Circuit Design: IC Design Flow and Project-Based Learning, 1st edition. Boca Raton: CRC Press, 2024

---

Bevan Baas, EEC281 VLSI Digital Signal Processing,  [[https://www.ece.ucdavis.edu/~bbaas/281/](https://www.ece.ucdavis.edu/~bbaas/281/)]

Mark Horowitz. EE371: Advanced VLSI Circuit Design Spring 2006-2007 [[https://web.stanford.edu/class/archive/ee/ee371/ee371.1066/](https://web.stanford.edu/class/archive/ee/ee371/ee371.1066/)]

Tinoosh Mohsenin. CMPE 691: Digital Signal Processing Hardware Implementation [[https://userpages.cs.umbc.edu/tinoosh/cmpe691/](https://userpages.cs.umbc.edu/tinoosh/cmpe691/)]

Keshab K. Parhi [[http://www.ece.umn.edu/users/parhi/](http://www.ece.umn.edu/users/parhi/)]

謝秉璇. 2019 積體電路設計導論 [[link](https://nthuee.org/archive//%E7%A9%8D%E9%AB%94%E9%9B%BB%E8%B7%AF%E8%A8%AD%E8%A8%88%E5%B0%8E%E8%AB%96/2019%E8%AC%9D%E7%A7%89%E7%92%87/)]



