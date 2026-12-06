---
title: Low-Dropout Regulator
date: 2023-10-21 10:31:41
tags:
categories:
- analog
mathjax: true
---



![image-20260803110501438](ldo/image-20260803110501438.png)

![image-20260803113804322](ldo/image-20260803113804322.png)

## Load-Transient Response  

*TODO* &#128197;





## bleeding current

A **bleeding resistor** (or a dedicated bleeding current source) is typically used in a Low Dropout (LDO) voltage regulator or a power supply circuit to ensure **stability** and proper operation under **light load** or no-load conditions [[Google AI Mode](https://share.google/aimode/ZDx9KGSLxmKukXDEK)]

![image-20251226233527086](ldo/image-20251226233527086.png)

**resistor**: affect both *DC* and *AC (small signal)*

**current source**: affect *DC* bias only (*assuming infinite output impedance of current source*)



## Kelvin connection

> Kelvin connection in IC design [[https://analoghub.ie/category/Circuits/article/kelvinConnection](https://analoghub.ie/category/Circuits/article/kelvinConnection)]

The entire idea behind **Kelvin connection** is to *separate* ***the nodes that are carrying high currents*** *from* ***the sensing nodes to the feedback***

![image-20251028195823568](ldo/image-20251028195823568.png)



## Error Amplifier

Using type B amplifier to drive the NMOS power stage will enhance the NMOS’s PSRR performance  

![image-20251004174521927](ldo/image-20251004174521927.png)






## PSRR (Power Supply Rejection Ratio)

A good PSRR is important when an LDO is used as a sub-regulator in cascade with a switching regulator

![image-20241206225227534](ldo/image-20241206225227534.png)

![image-20241206225557514](ldo/image-20241206225557514.png)



> The LDO would need to have a sufficiently high rejection at the switching frequency of the switching converter to filter out the ripples at that frequency



## Mid-Frequency PSRR

![image-20260108214706998](ldo/image-20260108214706998.png)

![image-20260108215117646](ldo/image-20260108215117646.png)



##  Feedforward Supply-Noise Cancellation Technique

> E. -H. Chen *et al*., "7.1 A 212.5Gb/s DSP-Based PAM-4 Transceiver with 50dB Loss Compensation for Large AI System Interconnects in 4nm FinFET," *2025 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2025, pp. 1-3, doi: 10.1109/ISSCC49661.2025.10904601.
>
> B. Yang, B. Drost, S. Rao and P. K. Hanumolu, "A high-PSR LDO using a feedforward supply-noise cancellation technique," *2011 IEEE Custom Integrated Circuits Conference (CICC)*, San Jose, CA, USA, 2011, pp. 1-4 [[https://sci-hub.jp/10.1109/CICC.2011.6055409](https://sci-hub.jp/10.1109/CICC.2011.6055409)]

<span style="color:white; background-color:black">**PMOS** PSRR at **Mid**-frequency</span>

![image-20260925115633571](ldo/image-20260925115633571.png)
$$
\boxed{\text{PSRR}_\text{PMOS,MidFreq} = \frac{R_L}{R_L+r_\text{ds}}}
$$


![image-20260925120043167](ldo/image-20260925120043167.png)



<span style="color:white; background-color:black">**NMOS** PSRR at **Mid**-frequency</span>

![image-20260925114747806](ldo/image-20260925114747806.png)
$$
\boxed{\text{PSRR}_\text{NMOS,MidFreq} = \frac{C_{GD}}{C_L}}
$$






## High frequency PSRR

![high-psrr.drawio](ldo/high-psrr.drawio.svg)




## Open-Loop PSRR

> Chen, Feng & Lu, Yasu & Mok, Philip. (2022). Transfer Function Analysis of the Power Supply Rejection Ratio of Low-Dropout Regulators and the Feed-Forward Ripple Cancellation Scheme. IEEE Transactions on Circuits and Systems I: Regular Papers. [[https://sci-hub.se/10.1109/TCSI.2022.3167860](https://sci-hub.se/10.1109/TCSI.2022.3167860)]
>
> Yan Lu, HW #3 - "Precision Low-Dropout Regulators" Online Course (2025) [[https://youtu.be/LXX1Xuhv2kI](https://youtu.be/LXX1Xuhv2kI)]

**neglect the contribution of the  *voltage regulation circuits* to the PSRR**



![image-20251004180853406](ldo/image-20251004180853406.png)

> ![image-20251005074333785](ldo/image-20251005074333785.png)

---

![image-20251005081916049](ldo/image-20251005081916049.png)





---

> HW #3 - "Precision Low-Dropout Regulators" Online Course (2025) - Prof. Yan Lu (Tsinghua University) [[https://youtu.be/LXX1Xuhv2kI](https://youtu.be/LXX1Xuhv2kI)]

![image-20251005093247027](ldo/image-20251005093247027.png)

In a *PMOS LDO*, we want the gate of the power MOS transistor to track the power supply ripple. This keeps the $V_{GS}$ relatively constant, which in turn ensures a stable supply of current through the transistor


## DC output impedance 

The output impedance of the LDO at DC is known as its **load regulation**

DC output impedance of NMOS and PMOS LDO is the ***same*** for the same error amplifier gain

$$
R_{\text{out}} = \frac{1}{\beta A_{o1} g_{m2}}
$$

![image-20241202230138520](ldo/image-20241202230138520.png)

> The NMOS LDO has a faster response to line transients than the PMOS LDO since it has better (smaller) PSRR



## Power MOS gain affect on PMOS LDO

![pwm_miller.drawio](ldo/pwm_miller.drawio.svg)



DC gain
$$
A_{dc} = g_mR_\text{ota} A_2
$$
3dB bandwidth
$$
\omega_p = \frac{1}{R_\text{ota}(C_g+A_2C_c)}
$$
and GBW
$$
\omega_u = \frac{g_m}{\frac{C_g}{A_2}+C_c}
$$


![image-20240803102158612](ldo/image-20240803102158612.png)



## Feedforward Capacitors $C_\text{FF}$

> Application Report SBVA042–July 2014, Pros and Cons of Using a Feedforward Capacitor with a Low-Dropout Regulator [[https://www.ti.com/lit/an/sbva042/sbva042.pdf](https://www.ti.com/lit/an/sbva042/sbva042.pdf)]
>
> LDO Basics: Noise – How a Feed-forward Capacitor Improves System Performance [[https://www.ti.com/document-viewer/lit/html/SSZTA13](https://www.ti.com/document-viewer/lit/html/SSZTA13)]
>
> LDO Basics: Noise – How a Noise-reduction Pin Improves System Performance [[https://www.ti.com/document-viewer/lit/html/SSZTA40](https://www.ti.com/document-viewer/lit/html/SSZTA40)]
>
> Hermogenes Escala, Why Feedforward Capacitors Deserve a Spot in Designs: Tiny Component, Giant Leap [[https://www.analog.com/en/resources/technical-articles/why-feedforward-capacitors-deserve-a-spot-in-designs.html](https://www.analog.com/en/resources/technical-articles/why-feedforward-capacitors-deserve-a-spot-in-designs.html)]

By introducing a high-frequency path in the feedback loop, they enable faster response to dynamic changes, reduce output noise, and improve overall stability

![outCc.drawio](ldo/outCc.drawio.svg)

$$\begin{align}
R_1 \parallel \frac{1}{sC_{FF}} &= \frac{R_1}{1+sR_1C_{FF}} \\
Z_o &= \left( R_1\parallel \frac{1}{sC_{FF}}+R_2\right)\parallel \frac{1}{sC_L} \\
&=\frac{R_1+R_2+sR_1R_2C_{FF}}{s^2R_1R_2C_{FF}C_L + s[(R_1+R_2)C_L+R_1C_{FF}]+1} \\
A_{V2} &= g_m Z_o \\
&= g_m \frac{R_1+R_2+sR_1R_2C_{FF}}{s^2R_1R_2C_{FF}C_L + s[(R_1+R_2)C_L+R_1C_{FF}]+1} \\
\beta &= \frac{R_2}{\frac{R_1}{1+sR_1C_{FF}}+R_2} \\
&= \frac{R_2(1+sR_1C_{FF})}{R_1+R_2+sR_1R_2C_{FF}} \\
A_{V2}\beta &= \frac{g_mR_2(1+sR_1C_{FF})}{s^2R_1R_2C_{FF}C_L+s[(R_1+R_2)C_L+R_1C_{FF}]+1} 
\end{align}$$

That is, adding a $C_{FF}$ also introduces a zero ($\omega_z$) and pole ($\omega_p$) into the *LDO feedback loop*

$$
\omega_{po} = \frac{1}{(R_1+R_2)C_L} \qquad\qquad \omega_z = \frac{1}{R_1C_{FF}} \qquad\qquad \omega_{p} = \frac{1}{(R_1 \parallel R_2)C_{FF}}
$$



---

<span style="color:white; background-color:black">**Figure 2. Impact of feedforward capacitor on loop gain performance**</span>

![img](ldo/tech-article-927595-fig-02.jpg)

| Curve      | Quantity                                      | Vertical axis |
| ---------- | --------------------------------------------- | ------------- |
| Dark blue  | Loop gain magnitude with $C_{\mathrm{FF}}$    | Left (dB)     |
| Light blue | Loop gain magnitude without $C_{\mathrm{FF}}$ | Left (dB)     |
| Dark red   | Phase with $C_{\mathrm{FF}}$                  | Right (°)     |
| Light red  | Phase without $C_{\mathrm{FF}}$               | Right (°)     |

| Parameter | Without $C_{\mathrm{FF}}$ | With $C_{\mathrm{FF}}$ |
| --------- | ------------------------- | ---------------------- |
| $f_u$     | ≈14 kHz                   | ≈15 kHz                |
| PM        | ≈25°                      | ≈55°                   |



## NMOS Slave LDO

![nmos_slave_psrr.drawio](ldo/nmos_slave_psrr.drawio.svg)

$$\begin{align}
\frac{V_g}{V_i} &=\frac{R||\frac{1}{s(C_g+C_{gs})}}{R||\frac{1}{s(C_g+C_{gs})}+\frac{1}{sC_{gd}}} = \frac{sRC_{gd}}{sR(C+C_{gd}+C_{gs})+1} \\
\frac{V_g}{V_i} &= -\frac{sC_{ds}+g_{ds}}{sC_{gs}+g_m}
\end{align}$$

That is,
$$
\omega_{z,d} \approx \frac{1}{R(\frac{g_m}{g_{ds}}C_{gd}+C)}
$$

To calculate PSRR pole is similar with above PSRR zero, though $V_o/V_i=0$, i.e. set $V_0$ *0* potential
$$
\omega_{p,d} \approx \frac{1}{R(\frac{C_s}{g_mR}+C)}
$$

DC PSRR
$$
\text{PSRR} = \frac{1}{g_mr_o}
$$

---

![image-20240726205718920](ldo/image-20240726205718920.png)

![image-20240726205738664](ldo/image-20240726205738664.png)



## PSRR @Vgate

![psrr_vgate.drawio](ldo/psrr_vgate.drawio.svg)

KCL at output node

$$
g_m(-V_o\beta A_{E} - V_o) + \frac{V_i - V_o}{r_o} = \frac{V_o}{R_1+R_2}
$$

Hence
$$
\frac{V_o}{V_i} = \frac{1}{A_E\beta g_mr_o+g_mr_o +\frac{r_o}{R_1+R_2}+1} \approx \frac{1}{A_E\beta g_m r_o}
$$

Through feedback loop, we derive
$$
V_g = V_o \beta (-A_E) \approx \frac{V_i}{A_E\beta g_m r_o} \beta (-A_E) = -\frac{V_i}{g_mr_o}
$$

That is
$$
\frac{V_g}{V_i} \approx  -\frac{1}{g_mr_o}
$$

> Due to closed loop, $V_g$ and $V_o$ is **not** source follower



## NMOS LDO

![image-20260725003807343](ldo/image-20260725003807343.png)

For ESD considertion, NMOS is placed in DNW, which provide ESD discharging path from source to AVDD





## feedback resistor divider noise

![fb_res_noise.drawio](ldo/fb_res_noise.drawio.svg)

> assuming $\text{LG} \gg 1$

$$\begin{align}
I_\text{t} &= \frac{V_\text{ref} - v_\text{n2}}{R_\text{2}} \\
V_\text{o} &= V_\text{ref} +v_\text{n1} + I_\text{t}R_\text{1} \\
\end{align}$$

Then
$$
V_\text{o} = \frac{R_1+R_2}{R_2}V_\text{ref} + v_\text{n1} - \frac{R_1}{R_2}v_\text{n2}
$$
that is

$$
v_\text{no}^2 = v_\text{n1}^2 + \left(\frac{R_1}{R_2}\right)^2 v_\text{n2}^2
$$



---

![image-20240816172605226](ldo/image-20240816172605226.png)

![image-20240816173559747](ldo/image-20240816173559747.png)


$$
\text{vno1}^2= \text{vn1}^2+\text{vn2}^2/6^2=16.5758 + 99.45453/6^2 = 19.338425833
$$

## stability vs feedback ratio

Since loop gain $\text{LG} = A\beta$, stability degrades as the feedback ratio $\beta$ increases. 

Therefore, at a fixed $V_{ref,in}$, the **lowest output voltage** ($\beta=1$) represents the canonical worst-case scenario for stability

![image-20260803103849207](ldo/image-20260803103849207.png)

![ldo_loop_gain_vs_beta_bode](ldo/ldo_loop_gain_vs_beta_bode.svg)



## reference

Hinojo, J.M., Martinez, C.I., & Torralba, A.J. (2018). Internally Compensated LDO Regulators for Modern System-on-Chip Design.

Chen, K.-H. (2016). *Power Management Techniques for Integrated Circuit Design*. Wiley-IEEE Press.

Morita, B.G. (2014). Understand Low-Dropout Regulator ( LDO ) Concepts to Achieve Optimal Designs.

H. -S. Kim, "Exploring Ways to Minimize Dropout Voltage for Energy-Efficient Low-Dropout Regulators: Viable approaches that preserve performance," in IEEE Solid-State Circuits Magazine, vol. 15, no. 2, pp. 59-68, Spring 2023, doi: 10.1109/MSSC.2023.3262767.

—, "Fundamentals of Energy-Efficient LDO Regulator Design: From dropout optimization to wide-bandwidth and high-PSR techniques," in *IEEE Solid-State Circuits Magazine*, vol. 18, no. 3, pp. 55-72, Summer 2026, doi: 10.1109/MSSC.2026.3696588

Ali Sheikholeslami, Circuit Intuitions: Voltage Regulators IEEE Solid-State Circuits Magazine, Vol. 12, Issue 4, to appear, Fall 2020.

Operational Transconductance Amplifier II Multi-Stage Designs [[https://people.eecs.berkeley.edu/~boser/courses/240B/lectures/M07%20OTA%20II.pdf](https://people.eecs.berkeley.edu/~boser/courses/240B/lectures/M07%20OTA%20II.pdf)]

Toshiba, Load Transient Response of LDO and Methods to Improve it Application Note [[https://toshiba.semicon-storage.com/info/application_note_en_20210326_AKX00312.pdf?did=66268](https://toshiba.semicon-storage.com/info/application_note_en_20210326_AKX00312.pdf?did=66268)]

Carusone, Tony Chan, David Johns, and Kenneth Martin. *Analog integrated circuit design*. John wiley & sons, 2011. [[https://mrce.in/ebooks/Analog%20Integrated%20Circuit%20Design%202nd%20Ed.pdf](https://mrce.in/ebooks/Analog%20Integrated%20Circuit%20Design%202nd%20Ed.pdf)]

---

Pavan Kumar Hanumolu. CICC 2015. "Low Dropout Regulators" [[https://uofi.app.box.com/v/CICC15-LDO](https://uofi.app.box.com/v/CICC15-LDO)]

Mingoo Seok. ISSCC 2020 T7: "Basics of Digital Low-Dropout (LDO) Integrated Voltage Regulator"

Yan Lu, ISSCC2021 T10: "Fundamentals of Fully Integrated Voltage Regulators"

—,  (Tsinghua U.) Preview - “Precision Low-Dropout Regulators” Online Course (2025) [[https://youtu.be/IgWTou7Ikbs](https://youtu.be/IgWTou7Ikbs)]

Mao, Xiangyu, Yan Lu, and Rui P. Martins. *Fully-Integrated Low-Dropout Regulators*. Springer, 2025.

Hyun-Sik Kim, Low-Dropout (LDO) Voltage Regulators – From Basics to Recent Design Trends (presented in A-SSCC 2022) [[pdf](https://www.theise.org/wp-content/uploads/2023/10/Analog_4_%EA%B9%80%ED%98%84%EC%8B%9D%EA%B5%90%EC%88%98%EB%8B%98_KAIST_LectureNote-%EB%B0%B0%ED%8F%AC%EC%9A%A9-Min-Jae-Seo.pdf)]

A. Raychowdhury. ISSCC 2024 T2: Fundamentals of Digital and Digitally-Assisted Linear Voltage Regulators



