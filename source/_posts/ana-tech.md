---
title: Analog Techniques
date: 2024-09-21 21:08:12
tags:
categories:
- analog
mathjax: true
---



## Push-Pull

*TODO* &#128197;





> Rinaldo Castello, "LINEARIZATION TECHNIQUES FOR PUSH-PULL AMPLIFIERS" [[https://www.ieeetoronto.ca/wp-content/uploads/2020/06/AMPLIFIERS_Stanf_Tor_2016_Last.pdf](https://www.ieeetoronto.ca/wp-content/uploads/2020/06/AMPLIFIERS_Stanf_Tor_2016_Last.pdf)]


## Rail-to-Rail Op amp

> [[https://mixsignal.wordpress.com/wp-content/uploads/2013/03/689-604rail2rail.pdf](https://mixsignal.wordpress.com/wp-content/uploads/2013/03/689-604rail2rail.pdf)]
>
> [[https://toshiba.semicon-storage.com/ap-en/semiconductor/knowledge/faq/linear_opamp/what-does-rail-to-rail-mean.html](https://toshiba.semicon-storage.com/ap-en/semiconductor/knowledge/faq/linear_opamp/what-does-rail-to-rail-mean.html)]


*TODO* &#128197;



## self-biased active loading

![image-20251029213156015](ana-tech/image-20251029213156015.png)

---

> Vishal Saxena "CMOS Comparator Design Extra Slides" [[https://www.eecis.udel.edu/~vsaxena/courses/ece614/Handouts/Comparator%20Slides.pdf](https://www.eecis.udel.edu/~vsaxena/courses/ece614/Handouts/Comparator%20Slides.pdf)]

![preampSong202412181018](ana-tech/preampSong202412181018.PNG)



---

> W. Liu, P. Huang and Y. Chiu, "A 12b 22.5/45MS/s 3.0mW 0.059mm2 CMOS SAR ADC achieving over 90dB SFDR," *2010 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2010 [[https://sci-hub.se/10.1109/ISSCC.2010.5433830](https://sci-hub.se/10.1109/ISSCC.2010.5433830)]

![image-20250805230555464](ana-tech/image-20250805230555464.png)

---

> Additional notes on the Flipped Voltage Follower Courtesy of Prof. Jaime Ramirez‐ Angulo [[https://people.engr.tamu.edu/s-sanchez/607%20Lect%205%20BB%20FVF.pdf](https://people.engr.tamu.edu/s-sanchez/607%20Lect%205%20BB%20FVF.pdf)]

![image-20261022215830663](ana-tech/image-20261022215830663.png)

## Slewing in Folded-Cascode Op Amps



![image-20240817161915989](ana-tech/image-20240817161915989.png)

> In practice, we choose $I_P \approx I_{SS}$

---

![image-20240817162418938](ana-tech/image-20240817162418938.png)

![image-20240817162127452](ana-tech/image-20240817162127452.png)



---

![image-20240816175038971](ana-tech/image-20240816175038971.png)

**To avoid *zero current* in cascodes**

| left circuit  | right circuit  |
| ------------- | -------------- |
| $I_b \gt I_a$ | $I_b \gt 2I_a$ |



> Huijsing, J. H. (2017). Operational Amplifiers: Theory and Design. (3 ed.) Springer
>
> [[https://bbs.eetop.cn/forum.php?mod=redirect&goto=findpost&ptid=995502&pid=11548528](https://bbs.eetop.cn/forum.php?mod=redirect&goto=findpost&ptid=995502&pid=11548528)]
>
> ![image-20250922233947643](ana-tech/image-20250922233947643.png)





## Response Speed in Analog Circuits

> Hyun-Sik Kim, KAIST, A-SSCC 2024 Circuit Insights: **FT3 Accelerating Response Speed in Analog Circuits** [[link](https://youtu.be/Td0aacHQTFo)]

![image-20250105085449759](ana-tech/image-20250105085449759.png)

---

![image-20250105072433452](ana-tech/image-20250105072433452.png)

### Bandwidth limitation

![image-20250105072748483](ana-tech/image-20250105072748483.png)

![image-20250105073322162](ana-tech/image-20250105073322162.png)

![image-20250105090203938](ana-tech/image-20250105090203938.png)![image-20250105090204188](ana-tech/image-20250105090204188.png)

### slew rate limitation

![image-20250105083039901](ana-tech/image-20250105083039901.png)

Assume a ***linear response*** to a 1 V input step
$$
V_o(t) = 1 - e^{-\omega_T t}
$$

$$
\frac{\mathrm{d}V_o}{\mathrm{d}t} = \omega_Te^{-\omega_T t} = \frac{g_m}{C_L}e^{-\omega_T t} = \frac{g_m}{I_B}\cdot \frac{I_B}{C_L}\cdot e^{-\omega_T t} \gt \frac{I_B}{C_L}
$$

because $\frac{g_m}{I_B} e^{-\omega_T t} \gt 1$ near $t = 0$. The slope a linear response requires exceeds what $I_B$ can supply.

Therefore, the initial response is limited by ***SR*** ($I_B/C_L$), not by *$G_m$* (or *bandwidth*)

![image-20250105090105095](ana-tech/image-20250105090105095.png)



## MOS parasitic Rd&Rs, Cd&Cs

When reducing parasitic R and C, prioritize the source side: $R_s$ over $R_d$, $C_s$ over $C_d$



## Source Follower

> A. Sheikholeslami, "Voltage Follower, Part 1 [Circuit Intuitions]," in IEEE Solid-State Circuits Magazine, vol. 14, no. 3, pp. 13-15, Summer 2022, [[https://sci-hub.jp/10.1109/MSSC.2022.3182791](https://sci-hub.jp/10.1109/MSSC.2022.3182791)]
>
> —, "Voltage Follower, Part II [Circuit Intuitions]," in IEEE Solid-State Circuits Magazine, vol. 15, no. 1, pp. 17-19, winter 2023, [[https://sci-net.xyz/10.1109/MSSC.2022.3218083](https://sci-net.xyz/10.1109/MSSC.2022.3218083)]
>
> —, "Voltage Follower, Part III [Circuit Intuitions]," in IEEE Solid-State Circuits Magazine, vol. 15, no. 2, pp. 14-26, Spring 2023, doi: 10.1109/MSSC.2023.3269457
>
> —, "Voltage Follower, Part IV [Circuit Intuitions]," in IEEE Solid-State Circuits Magazine, vol. 15, no. 3, pp. 6-19, Summer 2023, doi: 10.1109/MSSC.2023.3287342
>
> —, ESSCIRC2023 Circuit Insights [[https://youtu.be/2xFIZM5_FPw](https://youtu.be/2xFIZM5_FPw)]
>
> —, CICC2025 Circuit Insights:  From Simple to Super Source Follower [[https://youtu.be/CWfMKltPIQ8](https://youtu.be/CWfMKltPIQ8)]
>
> Paul R. Gray. 2009. Analysis and Design of Analog Integrated Circuits (5th. ed.). Wiley Publishing.

![image-20261023225958339](ana-tech/image-20261023225958339.png)



### Flipped Voltage Follower (FVF)

> [[https://www.linkedin.com/posts/chembiyan-t-0b34b910_flipped-voltage-follower-fvf-basics-activity-7118482840803020800-qwyX?utm_source=share&utm_medium=member_desktop](https://www.linkedin.com/posts/chembiyan-t-0b34b910_flipped-voltage-follower-fvf-basics-activity-7118482840803020800-qwyX?utm_source=share&utm_medium=member_desktop)]
>
> Z. Guo et al., "A 112.5Gb/s ADC-DSP-Based PAM-4 Long-Reach Transceiver with >50dB Channel Loss in 5nm FinFET," 2022 IEEE International Solid-State Circuits Conference (ISSCC), San Francisco, CA, USA, 2022, pp. 116-118, [[https://sci-net.xyz/10.1109/ISSCC42614.2022.9731650](https://sci-net.xyz/10.1109/ISSCC42614.2022.9731650)]

![image-20261023231116421](ana-tech/image-20261023231116421.png)

Moving the bias current source from the source to the drain of the follower transistor is called **flipping**, hence the name **FVF**

![image-20261023231156998](ana-tech/image-20261023231156998.png)

![image-20240921110019881](ana-tech/image-20240921110019881.png)

![image-20240921113630249](ana-tech/image-20240921113630249.png)



$$
\boxed{G_m = g_{m1} r_{o1}\cdot g_{m2} \qquad \qquad R_{out} = \frac{1}{g_{m1}r_{o1}\cdot g_{m2}}}
$$





### Super-source follower (SSF)



![image-20240924213742877](ana-tech/image-20240924213742877.png)

![image-20240924213845608](ana-tech/image-20240924213845608.png)

![image-20240924213853954](ana-tech/image-20240924213853954.png)



### Class AB SSF (AB-SSF)

> Lopez-Martin, A.J., Acosta, L., Garcia-Alberdi, C., Carvajal, R.G. and Ramirez-Angulo, J. (2012), Power-efficient analog design based on the class AB super source follower. Int. J. Circ. Theor. Appl., 40: 1143-1163. [[https://sci-hub.st/10.1002/cta.776](https://sci-hub.st/10.1002/cta.776)]

All three followers (SVF, FVF, SSF) share a major limitation: an **asymmetric** response to rising and falling input steps

![image-20260928201215696](ana-tech/image-20260928201215696.png)
$$
SR^+_{SVF} \gt SR^-_{SVF} \qquad \qquad SR^+_{FVF} \lt SR^-_{FVF} \qquad \qquad SR^+_{SSF} \gt SR^-_{SSF}
$$



![image-20260929074441192](ana-tech/image-20260929074441192.png)

Assume R<sub>B</sub> is very large and C<sub>B</sub> acts as a **short circuit** over the frequency range of interest

![image-20260929074457503](ana-tech/image-20260929074457503.png)



### Folded Cascode FVF (CA-FVF)

> Mao, Xiangyu, Yan Lu, and Rui P. Martins. *Fully-Integrated Low-Dropout Regulators*. Springer, 2025.

![image-20261023223654148](ana-tech/image-20261023223654148.png)

The basic FVF LDO has limited **loop gain**. To increase it:

- (a) insert a **common-gate amplifier** (M<sub>2</sub>, biased by I<sub>2</sub>) between V<sub>D</sub> and V<sub>G</sub>
- (b) add a **common-source amplifier** (M<sub>3</sub> with current mirror M<sub>4</sub>–M<sub>5</sub>) for further gain





### built-in local negative feedback

> T. Y. Man, K. N. Leung, C. Y. Leung, P. K. T. Mok and M. Chan, "Development of Single-Transistor-Control LDO Based on Flipped Voltage Follower for SoC," in *IEEE Transactions on Circuits and Systems I: Regular Papers*, vol. 55, no. 5, pp. 1392-1401, June 2008, doi: 10.1109/TCSI.2008.916568 [[https://repository.hkust.edu.hk/ir/bitstream/1783.1-3269/1/044360751.pdf](https://repository.hkust.edu.hk/ir/bitstream/1783.1-3269/1/044360751.pdf)]

![image-20261023223541363](ana-tech/image-20261023223541363.png)

**Intuition**: building the loop from common-source stages and current mirrors keeps the internal nodes at low impedance, which pushes their poles to high frequency. The FVF can then drive a large capacitive load while its local negative feedback loop stays **stable**





---

<span style="color:white; background-color:black">**T&H buffer in ADC**</span>

The FVF has the same voltage gain as a simple voltage follower (SVF) but an output resistance $g_m r_o$ times lower, which gives fast settling at low power

![image-20240923200147070](ana-tech/image-20240923200147070.png)





## Differential pair

> Todd Brooks, Broadcom "Input Programmable Gain Amplifier (PGA) Design for ADC Signal Conditioning" [[https://classes.engr.oregonstate.edu/eecs/spring2021/ece627/Lecture%20Notes/OSU%20Classroom%20Presentaton%20042511.ppt](https://classes.engr.oregonstate.edu/eecs/spring2021/ece627/Lecture%20Notes/OSU%20Classroom%20Presentaton%20042511.ppt)]



### virtual ground?

![image-20260703224921011](ana-tech/image-20260703224921011.png)
$$
\color{blue}V_P = V_{CM} - V_{TH} - \frac{1}{2}
\sqrt{
-(2\Delta V)^2
+
4V_{ov,eq}^2
}
$$
![image-20260703225321502](ana-tech/image-20260703225321502.png)

### nonlinearity

![image-20260703220740683](ana-tech/image-20260703220740683.png)









### Resistive Degeneration

*Resistive degeneration* is a primary technique for linearizing a differential pair

![image-20240824132739726](ana-tech/image-20240824132739726.png)

Degeneration extends the input linear range by $\pm I_{SS}R/2$. At the edge, M<sub>2</sub> turns off and M<sub>1</sub> carries all of $I_{SS}$, so $I_{SS}/2$ flows through $R$:
$$
V_{in}^+ -V_{in}^-  = V_{OV} + V_{TH}+\frac{I_{SS}}{2}R - V_{TH} = \sqrt{\frac{2I_{SS}}{\mu_nC_{OX}\frac{W}{L}}} + \frac{I_{SS}R}{2}
$$




> Jri Lee, "Communication Integrated Circuits." [https://cc.ee.ntu.edu.tw/~jrilee/publications/Comm_IC.pdf](https://cc.ee.ntu.edu.tw/~jrilee/publications/Comm_IC.pdf)
>
> Figure 14.12, Design of Analog CMOS Integrated Circuits, Second Edition [[https://electrovolt.ir/wp-content/uploads/2014/08/Design-of-Analog-CMOS-Integrated-Circuit-2nd-Edition-ElectroVolt.ir_.pdf](https://electrovolt.ir/wp-content/uploads/2014/08/Design-of-Analog-CMOS-Integrated-Circuit-2nd-Edition-ElectroVolt.ir_.pdf)]



### Biasing Tradeoffs in Resistive-Degenerated Diff Pair

![image-20241027095520556](ana-tech/image-20241027095520556.png)





### w/ Current–Mirror Load

> S. Pavan, "Revisiting the CMOS Differential Pair With a Current–Mirror Load [CAS Education]," in *IEEE Circuits and Systems Magazine*, vol. 25, no. 2, pp. 74-78, Secondquarter 2025 [[pdf](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11007710)]

*TODO* &#128197;

## Double Differential pair

$V_\text{ip}$/$V_\text{im}$ are the differential input and $V_\text{rp}$/$V_\text{rm}$ the differential reference
$$
V_o = A_v(\overline{V_\text{ip} - V_\text{im}} - \overline{V_\text{rp} - V_\text{rm}})
$$


![2diffpair.drawio](ana-tech/2diffpair.drawio.svg)

In differential comparison mode, the feedback loop eventually forces $V_\text{ip} = V_\text{rp}$ and $V_\text{im} = V_\text{rm}$

> assuming the input and reference common-mode voltages are the **same**

Pros of *(b)*

- wider input range: *(a)* is limited to $\pm \sqrt{2}V_\text{ov}$, while *(b)* still works when one device of a pair is off
- larger $g_m$: each pair sees only a small differential input near balance

Cons of *(b)*

- sensitive to the common-mode difference between the input ($V_\text{ip}$, $V_\text{im}$) and the reference ($V_\text{rp}$, $V_\text{rm}$)


### common-mode voltage difference

![doublepair_cm.drawio](ana-tech/doublepair_cm.drawio.svg)

Repeated from above for convenience
$$
V_o = A_v(\overline{V_\text{ip} - V_\text{im}} - \overline{V_\text{rp} - V_\text{rm}})
$$

*(a) sample phase*

$V_\text{ip}= V_\text{im}= V_\text{cmi}$ and $V_\text{rp}= V_\text{rm}= V_\text{cmr}$

- $I_\text{ip0}= I_\text{im0} = I_\text{i0}$
- $I_\text{rp0}= I_\text{rm0} = I_\text{r0}$

so $\overline{I_\text{ip} + I_\text{rm}} - \overline{I_\text{im} + I_\text{rp}} = 0$



*(b) compare start*

- $V_\text{ip}= V_\text{im}= V_\text{cmi}$, $V_\text{rp}= V_\text{cmr}+\Delta$ and $V_\text{rm}= V_\text{cmr}-\Delta$
- $I_\text{ip}\lt I_\text{ip0}$, $I_\text{rp} \gt I_\text{rp0}$
- $I_\text{im}\gt I_\text{im0}$, $I_\text{rm} \lt I_\text{rm0}$

so $\overline{I_\text{ip} + I_\text{rm}} - \overline{I_\text{im} + I_\text{rp}} \lt 0$, and the loop must raise $V_\text{ip}$ and lower $V_\text{im}$



*(c) compare finish*

$$\begin{align}
V_\text{ip}= V_\text{cmi} + \Delta \\
V_\text{im}= V_\text{cmi} - \Delta
\end{align}$$

The currents return to their sample-phase values, $I_\text{ip}= I_\text{im} = I_\text{i0}$ and $I_\text{rp}= I_\text{rm} = I_\text{r0}$

so $\overline{I_\text{ip} + I_\text{rm}} - \overline{I_\text{im} + I_\text{rp}} = 0$


---

If $V_\text{cmr} - V_\text{cmi} = \sqrt{2}V_{OV} + \delta$ with $\delta \gt 0$, one transistor carries the entire tail current throughout the comparison

- $I_\text{ip} =0$ and $I_\text{rp} = I_{SS}$

The loop then settles at $V_\text{im} = V_\text{cmi} - (\Delta - \delta)$, an error of $\delta$

Correct operation therefore requires $V_\text{cmr} - V_\text{cmi} \lt \sqrt{2}V_{OV}$

In practice, the difference between $V_\text{cmr}$ and $V_\text{cmi}$ should be minimized further because of the **finite output impedance of the tail current source** and the **input-pair offset**, giving
$$
V_\text{cmr} - V_\text{cmi} \lt \sqrt{2}V_{OV} - V_{OS}
$$

Under this condition, all transistors in both pairs stay on at equilibrium

### pair mismatch

![diff_mismatch_connect.drawio](ana-tech/diff_mismatch_connect.drawio.svg)

$$\begin{align}
I_{SE} &= g_m(\sigma_{vth,0} + \sigma_{vth,1}) \\
I_{DE} &= g_m(\sigma_{vth,0} + \sigma_{vth,1})
\end{align}$$

The input-referred offset voltage
$$\begin{align}
V_{os,SE} &= \frac{I_{SE}}{2g_m} = \frac{\sigma_{vth,0} + \sigma_{vth,1}}{2} \\
V_{os,DE} &= \frac{I_{DE}}{g_m} = \sigma_{vth,0} + \sigma_{vth,1}
\end{align}$$

With independent mismatch, $\sigma_{vth,0} = \sigma_{vth,1} = \sigma_{vth}$
$$\begin{align}
\sigma_{vos,SE} &= \sqrt{\frac{2\sigma_{vth}^2}{4}} = \frac{\sigma_{vth}}{\sqrt{2}} \\
\sigma_{vos,DE} &= \sqrt{2\sigma_{vth}^2} = \sqrt{2}\sigma_{vth}
\end{align}$$

Therefore
$$
\sigma_{vos,DE} = 2\sigma_{vos,SE}
$$



## Gm/ID Approach in Transistor Sizing

> Hesham Omran, The Analog Designer's Toolbox (ADT) | Invited Talk by IEEE Santa Clara Valley Section CAS Society [[https://youtu.be/FT6kKC5OdE0](https://youtu.be/FT6kKC5OdE0)]
>
> Jespers, P. G. A., & Murmann, B. (2017). *Systematic Design of Analog CMOS Circuits: Using Pre-Computed Lookup Tables*. Cambridge: Cambridge University Press.
>
> Boris Murmann, February 26, 2016, Systematic Design of Analog Circuits Using Pre-Computed Lookup Tables [[https://www.ieeetoronto.ca/wp-content/uploads/2020/06/20160226toronto_sscs.pdf](https://www.ieeetoronto.ca/wp-content/uploads/2020/06/20160226toronto_sscs.pdf)]

![image-20230103220933081](ana-tech/image-20230103220933081.png)

Use a small $g_m/I_D$ (strong inversion) for high $r_o$, i.e., a high Early voltage $V_A$: the gate controls the channel better, so $V_{DS}$ has less effect



## C/ID Approach in Transistor Sizing

> Armin Tajalli, 27 August 2024, *Algorithmic Analog Design C/ID: A Design Oriented FET Modeling and Design Approach* [[https://lcas.ece.utah.edu/wp-content/uploads/sites/91/2024/10/Introduction-to-CID-Algorithm-in-Circuit-Design.pdf](https://lcas.ece.utah.edu/wp-content/uploads/sites/91/2024/10/Introduction-to-CID-Algorithm-in-Circuit-Design.pdf)]
>
> —, CICC 2026 Circuit Insights, *C over ID Approach in Transistor Sizing* [[https://youtu.be/GVUQUloctTc](https://youtu.be/GVUQUloctTc)]

![image-20260607141930767](ana-tech/image-20260607141930767.png)

*TODO* &#128197;
