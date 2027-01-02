---
title: Wireline Receiver
date: 2025-06-07 10:31:43
tags:
categories:
- link
mathjax: true
---



![image-20250703212349339](rx/image-20250703212349339.png)



---

![image-20250726092747147](rx/image-20250726092747147.png)

*VGA/attenuator: ensure a constant swing at the slicer input regardless of the channel variation*

---





## CTLE Linearity

*TODO* &#128197;

![image-20260328182645140](rx/image-20260328182645140.png)



## Front-End Noise

> [https://people.engr.tamu.edu/spalermo/ecen689/lecture6_ee720_rx_circuits.pdf](https://people.engr.tamu.edu/spalermo/ecen689/lecture6_ee720_rx_circuits.pdf)

![image-20250726180326659](rx/image-20250726180326659.png)

> ![image-20250726181859362](rx/image-20250726181859362.png)





## Decision Feedback Equalizer (DFE)

***speculative DFE*** is also known as ***loop unrolled DFE***, which solve the critical timing on first tap

### DFE architecture

> S. Ibrahim and B. Razavi, "Low-Power CMOS Equalizer Design for 20-Gb/s Systems," in *IEEE Journal of Solid-State Circuits*, vol. 46, no. 6, pp. 1321-1336, June 2011 [[https://sci-hub.se/10.1109/JSSC.2011.2134450](https://sci-hub.se/10.1109/JSSC.2011.2134450)]
>
> S. Ibrahim and B. Razavi, *Low-Power DFE Design*

![image-20260328182441169](rx/image-20260328182441169.png)



![image-20250607235201147](rx/image-20250607235201147.png)

Extensive work on DFEs has produced a multitude of architectures, which can be broadly categorized as "**direct**"" or "**unrolled**" (**speculative**) DFEs with "**full-rate**" or "**half-rate**" clocking



![image-20250608000306928](rx/image-20250608000306928.png)

![image-20250608000338808](rx/image-20250608000338808.png)

![image-20250608000357010](rx/image-20250608000357010.png)




### DFE Error Propagation

> Geoff Zhang. Preliminary Studies on DFE Error Propagation, Precoding, and their Impact on KP4 FEC Performance for PAM4 Signaling Systems [[https://www.ieee802.org/3/ck/public/18_09/zhang_3ck_01a_0918.pdf](https://www.ieee802.org/3/ck/public/18_09/zhang_3ck_01a_0918.pdf)]
>
> Cathy Liu, The Effect of DFE Error Propagation [[https://www.ieee802.org/3/ap/public/nov05/liu_01_1105.pdf](https://www.ieee802.org/3/ap/public/nov05/liu_01_1105.pdf)]
>
> Yuchun Lu, Huawei, Elimination of DFE Error Propagation and Post-FEC Error Floor (Precoding 2.0) [[https://www.ieee802.org/3/ck/public/19_03/lu_3ck_01_0319.pdf](https://www.ieee802.org/3/ck/public/19_03/lu_3ck_01_0319.pdf)]
>
> Z. Wu and J. -R. Guo, "Analysis of UCIe 48/64 GT/s Electrical Links," in *IEEE Open Journal of the Solid-State Circuits Society* [[pdf](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11150380)]

*TODO* &#128197;

![image-20260328182254717](rx/image-20260328182254717.png)




### PAM4 DFE

![image-20250525202236767](rx/image-20250525202236767.png)

![image-20250525210606180](rx/image-20250525210606180.png)



![image-20250525221556845](rx/image-20250525221556845.png)



![image-20250525221432513](rx/image-20250525221432513.png)

![image-20250525221148218](rx/image-20250525221148218.png)



> K. -C. Chen, W. W. -T. Kuo and A. Emami, "A 60-Gb/s PAM4 Wireline Receiver With 2-Tap Direct Decision Feedback Equalization Employing Track-and-Regenerate Slicers in 28-nm CMOS," in *IEEE Journal of Solid-State Circuits*, vol. 56, no. 3, pp. 750-762, March 2021 [[https://www.mics.caltech.edu/wp-content/uploads/2021/02/JSSC-2020-Xavier-PAM4-Receiver.pdf](https://www.mics.caltech.edu/wp-content/uploads/2021/02/JSSC-2020-Xavier-PAM4-Receiver.pdf)]
>
> Hongtao Zhang, DesignCon 2016. PAM4 Signaling for 56G Serial Link Applications − A Tutorial [[https://www.xilinx.com/publications/events/designcon/2016/slides-pam4signalingfor56gserial-zhang-designcon.pdf](https://www.xilinx.com/publications/events/designcon/2016/slides-pam4signalingfor56gserial-zhang-designcon.pdf)]



## Edge DFE

> K. -L. J. Wong, E. -H. Chen and C. -K. K. Yang, "Edge and Data Adaptive Equalization of Serial-Link Transceivers," in IEEE Journal of Solid-State Circuits, vol. 43, no. 9, pp. 2157-2169, Sept. 2008 [[https://sci-hub.ru/10.1109/JSSC.2008.2001876]*https://sci-hub.ru/10.1109/JSSC.2008.2001876]
>
> B. Brunn, “Edge equalization NRZ,” Jul. 2004 [Online]. Available: [[http://www.ieee802.org/3/ap/public/jul04/brunn_01_0704.pdf](http://www.ieee802.org/3/ap/public/jul04/brunn_01_0704.pdf)]
>
> CC Chen, "Why Edge DFE?" [[https://youtu.be/azkm7A9plyY](https://youtu.be/azkm7A9plyY)]

*TODO* &#128197;





## Peak to Main Ratio (PMR)

> Yohan Frans, CICC2019 ES3-3- "ADC-based Wireline Transceivers" [[pdf](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8780306)]
>
> Boesch, et.al., “A 0.003 mm2 5.2 mW/tap 20 GBd inductor-less 5-tap analog RX-FFE,” 2016 IEEE Symposium on VLSI Circuits (VLSI-Circuits), 2016 [[https://sci-hub.ru/10.1109/VLSIC.2016.7573522](https://sci-hub.ru/10.1109/VLSIC.2016.7573522)]
>
>  —, “Signal preconditioning using feedforward equalizers in ADC-based data links”, Ph.D. Dissertation, Stanford University, 2016 [[https://purl.stanford.edu/dk653rc7126](https://purl.stanford.edu/dk653rc7126)]
>
>  K. Zheng, “System-Driven Circuit Design for ADC-Based Wireline Data Links”, Ph.D. Dissertation, Stanford University, 2018 [[https://purl.stanford.edu/hw458fp0168](https://purl.stanford.edu/hw458fp0168)]

![image-20261001074247470](rx/image-20261001074247470.png)

![image-20261024195325839](rx/image-20261024195325839.png)

![image-20261024195306253](rx/image-20261024195306253.png)

![image-20261024200924921](rx/image-20261024200924921.png)





## Baseline Wander Compensation (BLWC)

> David A. Johns, ECE1392H - Integrated Circuits for Digital Communications - Fall 2001 [[Equalization](https://www.eecg.utoronto.ca/~johns/ece1392/slides/equalization.pdf)]
>
> Pete Anslow, Ciena. Baseline wander with FEC [[https://www.ieee802.org/3/bs/public/17_05/anslow_3bs_03_0517.pdf](https://www.ieee802.org/3/bs/public/17_05/anslow_3bs_03_0517.pdf)]
>
> Vladimir Dmitriev-Zdorov. Baseline Wander, its Time Domain and Statistical Analysis [[https://ibis.org/summits/feb19/dmitriev-zdorov.pdf](https://ibis.org/summits/feb19/dmitriev-zdorov.pdf)]
>
> Pavel Zivny, Tektronix. DesignCon 2019. Baseline Wander: Systematic Approach to Rapid Simulation and Measurement  [[pdf](https://swb.skku.edu/emc/infromation.do?mode=download&articleNo=21945&attachNo=19834)]
>
> Update on Performance Studies of 100 Gigabit Ethernet Enabled by Advanced Modulation Formats [[https://www.ieee802.org/3/bm/public/sep12/wei_01_0912_optx.pdf](https://www.ieee802.org/3/bm/public/sep12/wei_01_0912_optx.pdf)]
>
> N. Na, D. M. Dreps and J. A. Hejase, "DC wander effect of DC blocking capacitors on PCIe Gen3 signal integrity," *2013 IEEE 63rd Electronic Components and Technology Conference*, Las Vegas, NV, USA, 2013, pp. 2063-2068 [[https://sci-hub.ru/10.1109/ECTC.2013.6575863](https://sci-hub.ru/10.1109/ECTC.2013.6575863)]
>
> SERDES design in advanced CMOS technologies [[https://indico.dfa.unipd.it/event/749/contributions/833/attachments/1068/2139/DDays_D1_L2_Cervelli.pdf](https://indico.dfa.unipd.it/event/749/contributions/833/attachments/1068/2139/DDays_D1_L2_Cervelli.pdf)]
>
> A. Sheikholeslami, "AC Coupling and Baseline Wander [Circuit Intuitions]," in IEEE Solid-State Circuits Magazine, vol. 13, no. 3, pp. 13-16, Summer 2021 [[https://sci-hub.ru/10.1109/MSSC.2021.3088964](https://sci-hub.ru/10.1109/MSSC.2021.3088964)]
>
> U. Singh et al., "8.6 A 280mW 112Gb/s PAM-4/NRZ Transceiver for Low-Power IOs in 5nm FinFET Technology," 2026 IEEE International Solid-State Circuits Conference (ISSCC), San Francisco, CA, USA, 2026, pp. 144-146, doi: 10.1109/ISSCC49663.2026.11409174.
>
> —, "A 280-mW, 112-Gb/s PAM-4/NRZ Transceiver for Low-Power IOs in 5-nm FinFET Technology," in IEEE Journal of Solid-State Circuits, doi: 10.1109/JSSC.2026.3743919
>
> Why DC Coupling or AC Coupling between TX & RX in Serial Interface? [[https://youtu.be/f87cSjKhyrc](https://youtu.be/f87cSjKhyrc)]


![image-20260228231334894](rx/image-20260228231334894.png)

![image-20260228231511629](rx/image-20260228231511629.png)




<span style="color:white; background-color:black">**why on-die AC coupling**</span>

![image-20261128231855315](rx/image-20261128231855315.png)



The PCB-level AC-coupling capacitor is approximately $C_{\mathrm{AC,PCB}}=200~\mathrm{nF}$. Assuming equal TX and RX termination resistances of $R_{\mathrm{T,TX}}=R_{\mathrm{T,RX}}=50~\Omega$, the HPF corner frequency is given by

$$
f_{\mathrm{c,PCB}} =
\frac{1}{2\pi C_{\mathrm{AC,PCB}}
(R_{\mathrm{T,TX}}+R_{\mathrm{T,RX}})}.
$$

Substituting the component values,

$$
f_{\mathrm{c,PCB}} =
\frac{1}{2\pi(200~\mathrm{nF})(50+50)~\Omega}
\approx 7.96~\mathrm{kHz}.
$$

For the on-chip AC-coupling implementation, assuming an AC-coupling capacitance of $C_{\mathrm{AC,on-chip}}=10~\mathrm{pF}$ and a common-mode resistance of $R_{\mathrm{CM}}=400~\mathrm{k\Omega}$, the HPF corner frequency is expressed as

$$
f_{\mathrm{c,on-chip}} =
\frac{1}{2\pi R_{\mathrm{CM}}C_{\mathrm{AC,on-chip}}}.
$$

Substituting the component values,

$$
f_{\mathrm{c,on-chip}} =
\frac{1}{2\pi(400~\mathrm{k\Omega})(10~\mathrm{pF})}
\approx 39.8~\mathrm{kHz}.
$$



### analog domain compenstaion

> M. Pisati *et al*., "6.3 A Sub-250mW 1-to-56Gb/s Continuous-Range PAM-4 42.5dB IL ADC/DAC-Based Transceiver in 7nm FinFET," *2019 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2019, pp. 116-118 [[https://sci-hub.ru/10.1109/ISSCC.2019.8662428](https://sci-hub.ru/10.1109/ISSCC.2019.8662428)]
>
> —, "A 243-mW 1.25–56-Gb/s Continuous Range PAM-4 42.5-dB IL ADC/DAC-Based Transceiver in 7-nm FinFET," in *IEEE Journal of Solid-State Circuits*, vol. 55, no. 1, pp. 6-18, Jan. 2020 [[https://sci-hub.ru/10.1109/JSSC.2019.2936307](https://sci-hub.ru/10.1109/JSSC.2019.2936307)]
>
> N. Ghittori, C. Nani, and G. Cesura, "Baseline wander compensation in SerDes transceivers," U.S. Patent 10 554 449 B1, Feb. 4, 2020. [[https://patents.google.com/patent/US10554449B1/en](https://patents.google.com/patent/US10554449B1/en)]
>
> S. P. Kotagiri and A. V. Malipatil, “Adaptation of gain of baseline wander signal,” U.S. Patent 9 306 775, Apr. 5, 2016. [[https://patents.google.com/patent/US9306775B1/en](https://patents.google.com/patent/US9306775B1/en)]

![image-20261128223418886](rx/image-20261128223418886.png)



![image-20270102151345366](rx/image-20270102151345366.png)





### digtal domain compenstaion

> C. Liu, Y. Chen, Y. Guo and J. Wu, "A Fully Digital Baseline Wander Compensation Method in ADC-Based High-Speed Serdes Receiver," *2025 IEEE 68th International Midwest Symposium on Circuits and Systems (MWSCAS)*, Lansing/E. Lansing, MI, USA, 2025, pp. 961-965 [[https://sci-net.xyz/10.1109/MWSCAS53549.2025.11244440](https://sci-net.xyz/10.1109/MWSCAS53549.2025.11244440)]
>
> Y.-S. Chang, "Method and apparatus for baseline wander compensation in Ethernet application," U.S. Patent 8 107 573 B2, Jan. 31, 2012 [[https://patents.google.com/patent/US8107573B2/en](https://patents.google.com/patent/US8107573B2/en)]
>
> Baek, Jae Hyun, Ju Hyung Hong, Myung Hoon Sunwoo and Kyung U. Kim. “Efficient digital baseline wander algorithm and its architecture for fast Ethernet.” *IEEE Workshop onSignal Processing Systems, 2004. SIPS 2004.* (2004): 136-141. [[https://sci-hub.ru/10.1109/SIPS.2004.1363038](https://sci-hub.ru/10.1109/SIPS.2004.1363038)]
>
> S. A. Raghavan, "Digital baseline wander correction circuit," U.S. Patent 6,415,003 B1, Jul. 2, 2002. [[https://patents.google.com/patent/US6415003B1/en](https://patents.google.com/patent/US6415003B1/en)]

![image-20270102163240941](rx/image-20270102163240941.png)

<span style="color:white; background-color:black">**Error-based BLW estimation**</span>
$$
\boxed{V_{\mathrm{comp}}=\operatorname{LPF}(d-x)}
$$

The error itself contains amplitude information

![image-20270102160924093](rx/image-20270102160924093.png)

$$\begin{align}
y_k &= x_k + B_k \\
B_{k+1} &= B_{k} + \mu _b \sum_{n=0}^{N} e_n
\end{align}$$

Shift-average filtering usually refers to a moving average (MA) filter



---

> X. Zhang, D. Huang, J. Su, and C. Palusa, “Baseline wander correction gain adaptation,” U.S. Patent 9,917,607 B1, Mar. 13, 2018. [[https://patents.google.com/patent/US9917607B1/en](https://patents.google.com/patent/US9917607B1/en)]

<span style="color:white; background-color:black">**Decision-based BLW reconstruction**</span>
$$
\boxed{V_{\mathrm{comp}}=G_{\mathrm{BLW}}\operatorname{LPF}(d)}
$$

The decisions contain polarity and pattern information, but their physical voltage scale has been lost through slicing. Therefore, $G_{\mathrm{BLW}}$ must be determined separately

![image-20270102160316925](rx/image-20270102160316925.png)



## RXLOS (receiver loss of signal)

> M. Chen, L. Hsu, J. Natonio, K. D. Selander, M. A. Sorna, and S. J. Zier, "Signal detector with calibration circuit arrangement," U.S. Patent 7 486 114 B2, Feb. 3, 2009. [[https://patents.google.com/patent/US7486114B2/en](https://patents.google.com/patent/US7486114B2/en)]
>
> S. Dong, C. M. Chen, Y. Xu, D. H. Wang, and J. Tian, "Simplified and effective offset calibration circuit for RxLOS in serdes," U.S. Patent 9 444 660 B2, Sep. 13, 2016 [[https://patents.google.com/patent/US20150312068A1/en](https://patents.google.com/patent/US20150312068A1/en)]

*TODO* &#128197;



## input termination

> 7.0-1.0-PUB — PCI Express® Base Specification Revision 7.0
>
> dwc_pcie7phy_tsmc3pff_x4ns_databook.pdf PHY Version: 1.05a February 23, 2026 [[https://bbs.eetop.cn/thread-1004193-1-1.html](https://bbs.eetop.cn/thread-1004193-1-1.html)]
>
> Mike Dudek Marvell, *Differential-mode to Common-mode and Common-mode to Differential-mode reflection specifications* [[https://www.ieee802.org/3/dj/public/25_07/dudek_3dj_01_2507.pdf](https://www.ieee802.org/3/dj/public/25_07/dudek_3dj_01_2507.pdf)]
>
> Ali Ghiasi Ghiasi Quantum LLC, *Differential, Conversion, and Common Mode Return Losses* [[https://www.ieee802.org/3/ck/public/20_07/ghiasi_3ck_03a_0720.pdf](https://www.ieee802.org/3/ck/public/20_07/ghiasi_3ck_03a_0720.pdf)]



![image-20261224214917365](rx/image-20261224214917365.png)

![image-20261224214403186](rx/image-20261224214403186.png)

The bypass capacitor provide a low-impedance path to ground for common-mode noise and the AC component of the signal in the presence of skew

<span style="background-color:yellow">Moreover, the bypass capacitor is essential to improve $S_{CC11}$</span>

To establish a well-defined DC bias when the differential inputs (RXP/N) are floating, a large-value resistor can be placed in parallel with the bypass capacitor

---

> Differential Termination by Dr. Howard Johnson. First printed in EDN magazine, July 5, 2000 [[https://www.sigcon.com/Pubs/edn/DifferentialTermination.htm](https://www.sigcon.com/Pubs/edn/DifferentialTermination.htm)]

![Common-mode termination applied to a differential pair](rx/DifTermFig1.gif)

The **single-resistor scheme (a single 120-Ω resistor across the two lines)** terminates all differential-mode signals into an impedance of 120 Ω but **provides no termination for common-mode signals**.

The difference between these two styles matters only if a common-mode signal is present. 



## reference

T. Chan Carusone, T. O. Dickson, S. Palermo, S. Shekhar and M. Mansuri, "Modern Wireline Transceivers," in *IEEE Journal of Solid-State Circuits*, vol. 61, no. 2, pp. 395-422, Feb. 2026 [[https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11311714](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11311714)]

S. Jang, J. Lee, Y. Choi, D. Kim and G. Kim, "Recent Advances in Ultrahigh-Speed Wireline Receivers With ADC-DSP-Based Equalizers," in *IEEE Open Journal of the Solid-State Circuits Society*, vol. 4, pp. 290-304, 2024 [[https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10767763](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10767763)]

Miguel Gandara, MediaTek. CICC 2025 Circuit Insights: Basics of Wireline Receiver Circuits [[https://youtu.be/X4JTuh2Gdzg](https://youtu.be/X4JTuh2Gdzg)]

Tony Chan Carusone, Alphawave Semi. VLSI2025 SC2: Connectivity Technologies to Accelerate AI

Noman Hai, Synopsys, Canada CASS Talks 2025 - May 2, 2025: High-speed Wireline Interconnects: Design Challenges and Innovations in 224G SerDes [[https://www.youtube.com/live/wHNOlxHFTzY](https://www.youtube.com/live/wHNOlxHFTzY)]

Nhat Nguyen and Masum Hossain, ISSCC 2021 Forum *F6.7: 112Gb/s-and-Beyond Long-Reach and Short-Reach Electrical Interfaces*

Jihwan Kim, Intel, ISSCC 2023 Forum *F1.5: Circuit Designs for 200+Gb/s Electrical Transceivers*

Ariel Cohen, Intel, ISSCC 2024 Forum *F6.3: Beyond 200Gbps Electrical transceivers – Circuit Architecture, Design Implementation and Silicon Results*

Heng Zhang, Broadcom, ISSCC 2025 Forum *F4.2: High-speed ADCs for 100Gbps+ Wireline Transceivers*

E-Hung Chen, MTK, ISSCC 2026 Forum *F2.3: State-of-the-Art 200+ Gb/s Electrical and Optical Interconnects*
