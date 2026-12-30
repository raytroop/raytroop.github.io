---
title: Bias Circuit
date: 2024-07-27 17:20:52
tags:
categories:
- analog
mathjax: true
---


## Low capacitance current mirror

Low-capacitance current mirror achieved by separating the current-tuning circuitry from the main circuit

![lowcap-ibias](biasing/lowcap-ibias.svg)


## noise in current mirror

Noise of ref MOS is amplified by the current mirror's gain

![image-20260712093027006](biasing/image-20260712093027006.png)

Due to M0 is biased by current source, we probe gate voltage instead of current

![image-20260712090157565](biasing/image-20260712090157565.png)

`result browser`  of instance show **noise contribution**, which is same with `noise summary`

![image-20260712092100874](biasing/image-20260712092100874.png)



## current mirror with source follower

![icurrent_sf.drawio](biasing/icurrent_sf.drawio.svg)

source follower alleviate *gate leakage* impact on reference current 



## Constant-gm Bias Circuit

> S. Pavan, "Systematic Development of CMOS Fixed-Transconductance Bias Circuits," in IEEE Transactions on Circuits and Systems II: Express Briefs, vol. 69, no. 5, pp. 2394-2397, May 2022 [[https://sci-hub.ru/10.1109/TCSII.2022.3158358](https://sci-hub.ru/10.1109/TCSII.2022.3158358)] [[slides](https://confcats-event-sessions.s3.amazonaws.com/iscas22/slides/1894.pdf)]
>
> —, ISSCC2026: Circuit Insights: *Voltage and Current Reference Generation*

aka. <span style="background-color:yellow">**Beta-multiplier reference**</span>, <span style="background-color:yellow">**Fixed-transconductance bias current**</span>

![image-20240803155734754](biasing/image-20240803155734754.png)

> $I_\text{out}$ is **PTAT** in case temperature coefficient of $R_s$ is less than that of $\mu_n$

---

![image-20261031190412148](biasing/image-20261031190412148.png)

![image-20261031190747302](biasing/image-20261031190747302.png)

![image-20261031191009110](biasing/image-20261031191009110.png)

Both the circuits incorporate positive feedback

- left circuit has a **loop gain less than one**, indicating a **stable** operating point
- right circuit has a **loop gain greater than unity** and is **unsuitable**

![image-20261031191553029](biasing/image-20261031191553029.png)



---

![image-20240803201548623](biasing/image-20240803201548623.png)

> Body effect of M2



![image-20240803201803449](biasing/image-20240803201803449.png)

![image-20240803202015668](biasing/image-20240803202015668.png)

![image-20240803201941683](biasing/image-20240803201941683.png)



---



![image-20231213235846243](biasing/image-20231213235846243.png)

> Boris Murmann, Systematic Design of Analog Circuits Using Pre-Computed Lookup Tables





> S. Pavan, "Systematic Development of CMOS Fixed-Transconductance Bias Circuits," in *IEEE Transactions on Circuits and Systems II: Express Briefs*, vol. 69, no. 5, pp. 2394-2397, May 2022
>
> S. Pavan, "A Fixed Transconductance Bias Circuit for CMOS Analog Integrated Circuits", *IEEE International Symposium on Circuits and Systems*, ISCAS 2004, Vancouver , May 2004




## Why MOS in saturation ?

### $g_m$, $g_\text{ds}$ at fixed $V_\text{GS}$

![image-20231125224714658](biasing/image-20231125224714658.png)

---



$g_{ds}$ is constant in saturation region

in triode region
$$
g_{ds} = \mu_nC_{ox}\frac{W}{L}(V_{GS}-V_{TH}-V_{DS})
$$

> Interestingly, $g_m$ in the saturation region is equal to the inverse of $R_\text{on}$ in the deep triode region.

![gds_vgs.drawio](biasing/gds_vgs.drawio.svg)



![image-20240727140918647](biasing/image-20240727140918647.png)



### $g_m$, $g_\text{ds}$ at fixed $I_d$, $V_G$

**In triode region**
$$
I_D  = \frac{1}{2}\mu_nC_{ox}\frac{W}{L}[2(V_{GS}-V_{TH})V_{DS}-V_{DS}^2]
$$
where $I_D$ and $V_G$ is fixed

Then $V_S$ can be expressed with $V_D$, that is
$$
V_S = V_{GT} - \sqrt{(V_{GT}-V_D)^2+V_{dsat}^2}
$$
where $V_{GT}=V_G-V_{TH}$, $V_{dsat}$ is $V_{DS}$ saturation voltage
$$
g_m = \mu_nC_{ox}\frac{W}{L}\left(V_D-V_{GT}+\sqrt{(V_{GT}-V_D)^2+V_{dsat}^2}\right)
$$
Then
$$
\frac{\partial g_m}{\partial V_D} \propto  1 - \frac{V_{GT}-V_D}{\sqrt{(V_{GT}-V_D)^2+V_{dsat}^2}} \gt 0
$$

That is, $g_m \propto V_D$​

---

$$\begin{align}
g_{ds} &= \mu_nC_{ox}\frac{W}{L}(V_{GS}-V_{TH}-V_{DS}) \\
&= \mu_nC_{ox}\frac{W}{L}(V_{GT}-V_{D})
\end{align}$$

That is, $g_{ds} \propto -V_D$

![image-20240727171005401](biasing/image-20240727171005401.png)

> Both gain and speed degrade once entering triode region, though Id is constant


## Cascode MOS 

The low threshold voltage of cascode MOS **don't** help decrease the minimum output voltage

![cascode_vth.drawio](biasing/cascode_vth.drawio.svg)





---

***Poor Man's Cascode***

![image-20260731213434853](biasing/image-20260731213434853.png)
$$
V_{DS1} = V_{GS2} - V_{GS1} \qquad  V_{GS1} = V_{OV1} + V_\text{th1}
$$
with $V_{GS2} - V_\text{th2}\lt V_{DS1} $
$$
V_{GS2} - V_\text{th2} \lt V_{GS2} - V_{GS1} \to V_{GS1} \lt V_\text{th2} \to \color{green}\boxed{V_{OV1} \lt V_\text{th2} - V_\text{th1}}
$$


## Channel-length modulation

> &#10071; There it **not** channel-length modulation in the triode region
>
> ![image-20240727095651984](biasing/image-20240727095651984.png)



$$\begin{align}
I_D &=\frac{1}{2}\mu_nC_{ox}\frac{W}{L}(V_{GS}-V_{TH})^2(1+\frac{\Delta L}{L}) \\
I_D &=\frac{1}{2}\mu_nC_{ox}\frac{W}{L}(V_{GS}-V_{TH})^2(1+\lambda V_{DS}) \\
I_D &=\frac{1}{2}\mu_nC_{ox}\frac{W}{L}(V_{GS}-V_{TH})^2(1+\frac{V_{DS}}{V_A})
\end{align}$$

where $\frac{\Delta L}{L}=\lambda V_{DS}$ and $V_A=\frac{1}{\lambda}$ 

$\lambda$ is channel length modulation parameter

$V_A$, i.e. Early voltage is equal to inverse of channel length modulation parameter

The output resistance $r_o$

$$\begin{align}
r_o &= \frac{\partial V_{DS}}{\partial I_D} \\
&= \frac{1}{\partial I_D/\partial V_{DS}} \\
&= \frac{1}{\lambda I_D} \\
&= \frac{V_A}{I_D}
\end{align}$$

Due to  $\lambda \propto 1/L$, i.e. $V_A \propto L$
$$
r_o \propto \frac{L}{I_D}
$$
![image-20220930001909262](biasing/image-20220930001909262.png)

![image-20220930002003924](biasing/image-20220930002003924.png)

![image-20220930002157365](biasing/image-20220930002157365.png)

The output resistance is almost doubled using Stacked FET  in *saturation region*

> $V_t$ and mobility $\mu_{n,p}$ are sensitive to temperature
>
> - $V_t$ decreases by 2-mV for every 1$^oC$ rise in temperature
> - mobility $\mu_{n,p}$ decreases with temperature
>
>  Overall, increase in temperature results in lower drain currents



## current mirror mismatch

The current mismatch consists of two components.

- The first depends on threshold voltage mismatch and increases as the overdrive $(V_{GS} − V_t)$ is reduced.
- The second is geometry dependent and contributes a fractional current mismatch that is independent of bias point.


$$
\Delta I_D = g_m\cdot \Delta V_{TH}+I_D\cdot \frac{\Delta(W/L)}{W/L}
$$

where mismatches in $\mu_nC_{ox}$ are neglected

$$\begin{align}
\Delta V_{TH} &= \frac{A_{VTH}}{\sqrt{WL}} \\
\frac{\Delta(W/L)}{W/L} &= \frac{A_{WL}}{\sqrt{WL}}
\end{align}$$



**summary:**

| Size                                                         | $g_m$        | $\Delta V_{TH}$ | $\frac{\Delta(W/L)}{W/L}$ | mismatch (%)                                     | simu (%) |
| ------------------------------------------------------------ | ------------ | --------------- | ------------------------- | ------------------------------------------------ | -------- |
| W, L                                                         | 1            | 1               | 1                         | $I_{\Delta_{V_{TH}}}+I_{\Delta_{WL}}$            | 3.44     |
| W, 2L                                                        | $1/\sqrt{2}$ | $1/\sqrt{2}$    | $1/\sqrt{2}$              | $I_{\Delta_{V_{TH}}}/2+I_{\Delta_{WL}}/\sqrt{2}$ | 1.98     |
| 2W, L                                                        | $\sqrt{2}$   | $1/\sqrt{2}$    | $1/\sqrt{2}$              | $I_{\Delta_{V_{TH}}}+I_{\Delta_{WL}}/\sqrt{2}$   | 2.93     |
| We get $I_{\Delta_{V_{TH}}}\approx 1.71\%$ and $I_{\Delta_{WL}} \approx 1.73\%$ |              |                 |                           |                                                  |          |

![image-20221003001056211](biasing/image-20221003001056211.png)

![image-20221002215942456](biasing/image-20221002215942456.png)



---

---

***Current mirror mismatch analysis***

>  Art Zirger, Random Offset in CMOS IC Design [[https://designers-guide.org/forum/Attachments/mismatch_presentation.pdf](https://designers-guide.org/forum/Attachments/mismatch_presentation.pdf)]

{% pdf /pdfs/Current_mirror_mismatch_analysis.pdf %}

![image-20260430211031506](biasing/image-20260430211031506.png)

![image-20260430215506618](biasing/image-20260430215506618.png)

***Another solution is to view the mirror branch as a whole***

In source branch self mismatch $\sigma_{vth,src} = \frac{A_{vt}}{\sqrt{2WL}}$ and mirror branch self-mismatch $\sigma_{vth,mir} = \frac{A_{vt}}{\sqrt{2kWL}}$, then mutual mismatch is
$$
\sigma_{vth} = \sqrt{\sigma_{vth,src}^2 + \sigma_{vth,mir}^2} = \sigma_{vth,src}\sqrt{1+\frac{1}{k}}
$$
mirror current variation $\sigma_{I_k} = k g_m \sigma_{vth}$, relative variation of mirror current is
$$
\frac{\sigma_{I_k}}{I_k} = \frac{k g_m \sigma_{vth}}{kI} = \frac{g_m \sigma_{vth,src}}{I}\sqrt{1+\frac{1}{k}}=\color{red}\frac{\sigma_{I}}{I}\sqrt{1+\frac{1}{k}}
$$

---

{% pdf /pdfs/mos_mismatch.pdf %}



## Biasing current source and global variation Monte Carlo 

![image-20221020225334767](biasing/image-20221020225334767.png)

![image-20221020225502503](biasing/image-20221020225502503.png)

**iwl**: biased by mirror

**iwl_ideal**: biased by *vdc* source, whose value is *typical corner*

---

For **local variation**, constant voltage bias (*vb_const* in schematic) help reduce variation from $\sqrt{2}\Delta V_{th}$ to  $\Delta V_{th}$

For **global variation**, *all device have same variation*, mirror help reduce variation by sharing same $V_{gs}$ 


1. global variation + local variation (All MC)

![image-20221020225615633](biasing/image-20221020225615633.png)

2. local variation (Mismatch MC)

![image-20221020225701218](biasing/image-20221020225701218.png)

3. global variation (Process MC)

![image-20221020232515420](biasing/image-20221020232515420.png)

> We had better bias mos gate with mirror rather than the *vdc* source while simulating sub-block.
>
> This is real situation due to current source are always biased by mirror and *vdc* biasing don't give the right result in global variation Monte Carlo simulation (*542.8n* is too pessimistic, *13.07p* is right result)







## Small gain theorem

> Dr. Degang Chen, **EE 501:** **CMOS Analog Integrated Circuit Design** [[https://class.ece.iastate.edu/djchen/ee501/2020/References.ppt](https://class.ece.iastate.edu/djchen/ee501/2020/References.ppt)]

![image-20231202102259692](biasing/image-20231202102259692.png)

For any given constant values of *u* and *v*, the constant values of variables that solve the the feed back relationship are called the **operating points**, or **equilibrium points**.

> *Operating points* can be either *stable* or *unstable*.
>
> An operating point is unstable if any or some small perturbation near it causes divergence away from that operating point.



If the loop gain evaluated at an operating point is **less than one**, that operating point is **stable**.

> This is a sufficient condition

![image-20231202105749888](biasing/image-20231202105749888.png)



![image-20231202105621385](biasing/image-20231202105621385.png)

With $m_{1\to 2} = 1$
$$
\text{Loop Gain} \approx \frac{V_{BN}-V_{T2}}{V_{BN}-V_{T2} + V_R} \tag{$LG_0$}
$$
Assuming all MOS in strong inv operation, $I$, $V_{BN}$ and $V_R$ is obtain
$$\begin{align}
I &= \frac{2\beta _1 + 2\beta _2 - 4\sqrt{\beta _1 \beta _2}}{R^2\beta _1 \beta _2} \\
V_{BN} &= V_{T2} + \frac{2}{R\beta _2}(1- \sqrt{\frac{\beta _2}{\beta _1}}) \\
IR &= \frac{2}{R}\left( \frac{1}{\sqrt{\beta_2}} -  \frac{1}{\sqrt{\beta_1}} \right)
\end{align}$$

Substitute $V_{BN}$ and $V_R$ of $LG_0$
$$\begin{align}
\text{Loop Gain} & \approx \frac{1-\sqrt{\frac{\beta_2}{\beta_1}}}{\frac{\beta_2}{\beta_1} - 3\sqrt{\frac{\beta_2}{\beta_1}}+2} \\
&= \frac{1}{2-\sqrt{\frac{\beta_2}{\beta_1}}} \tag{$LG_1$}
\end{align}$$



---

---

***Alternative approach for Loop Gain***

> using derivation of large signal

![image-20231202132310478](biasing/image-20231202132310478.png)

![image-20231202134138319](biasing/image-20231202134138319.png)





---

> &#10071;&#10071;&#10071; R should **not** be on the other side

![image-20231202104505264](biasing/image-20231202104505264.png)



## Self-Biasing Cascode

![image-20231212153054247](biasing/image-20231212153054247.png)

---



![cascode_selfbias.drawio](biasing/cascode_selfbias.drawio.svg)

---



![v2i.drawio](biasing/v2i.drawio.svg)



## Voltage Stress Protection

A core NMOS current sink that biases a diode-connected PMOS in the high-voltage domain can experience excessive drain-to-source voltage (left). 

![core-io-ibias](biasing/core-io-ibias.svg)

- In the center circuit, an I/O NMOS with its gate held at $V_B$ clamps the drain of the upper core NMOS to $V_B - V_{\mathrm{GS,IO}}$
- In the right-hand circuit, the reference branch biases an I/O cascode that sustains the excess drain-to-source voltage, limiting $V_{\mathrm{DS}}$ of the underlying core NMOS



## R-2R & C-2C

> B. Razavi, "The R-2R and C-2C Ladders [A Circuit for All Seasons]," in *IEEE Solid-State Circuits Magazine*, vol. 11, no. 3, pp. 10-15, Summer 2019 [[https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_3_2019.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_3_2019.pdf)]



$N_b$ bit binary + $N_t$ bit thermometer DAC

![R-2R.drawio](biasing/R-2R.drawio.svg)

$N_b$ bit binary can be simplified with Thevenin Equivalent
$$
V_B = \sum_{n=0}^{N_b-1} \frac{B_n}{2^{N_b-n}}
$$
with thermometer code

$$
V_o = V_B\frac{\frac{2R}{2^{N_t}-1}}{\frac{2R}{2^{N_t}-1}+ 2R}+\sum_{n=0}^{2^{N_t}-2}T_n\frac{\frac{2R}{2^{N_t}-1}}{\frac{2R}{2^{N_t}-1}+ 2R} = \frac{V_B}{2^{N_t}} + \frac{\sum_{n=0}^{2^{N_t}-2}T_n}{2^{N_t}} = \sum_{n=0}^{N_b-1} \frac{B_n}{2^{N_t+N_b-n}} + \frac{\sum_{n=0}^{2^{N_t}-2}T_n}{2^{N_t}}
$$



---

<span style="color:white; background-color:black">4bit binary R2R DAC with Ru=1kOhm; RVB equivalent R</span>

![image-20241214190045688](biasing/image-20241214190045688.png)





---

> C. Mangelsdorf, "Divider Magic [Shop Talk: What You Didn’t Learn in School]," in *IEEE Solid-State Circuits Magazine*, vol. 17, no. 3, pp. 18-25, Summer 2025 [[https://sci-net.xyz/10.1109/MSSC.2025.3582351](https://sci-net.xyz/10.1109/MSSC.2025.3582351)]

![image-20261127230228180](biasing/image-20261127230228180.png)



---

> Guerber, J., Venkatram, H., Gande, M., & Moon, U. (2013). Ternary R2R DAC design for improved energy efficiency. *Electronics Letters, 49*, 329-330. [[https://sci-hub.ru/10.1049/EL.2012.4224](https://sci-hub.ru/10.1049/EL.2012.4224)]
>
> Lim, B., Kim, D. and Yoo, C. (2020), Voltage-mode PAM4 driver with differential ternary R-2R DAC architecture. Electron. Lett., 56: 431-432. https://doi.org/10.1049/el.2019.3863 [[https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/el.2019.3863](https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/el.2019.3863)]

<span style="color:white; background-color:black">**symmetric differential voltage-mode R–2R DAC**</span>

![image-20261230213123775](biasing/image-20261230213123775.png)

Taking $V_{\mathrm{MID}}$ as the virtual ground, the upper ladder excitation is

$$
V_{\mathrm{exc},P}= \begin{cases} V_{\mathrm{AVDD}}-V_{\mathrm{MID}}, & \mathrm{SEL}=1\\ V_{\mathrm{MID}}-V_{\mathrm{MID}}=0, & \mathrm{SEL}=0 \end{cases}
$$

Similarly, for the lower ladder,

$$
V_{\mathrm{exc},N}= \begin{cases} V_{\mathrm{AVSS}}-V_{\mathrm{MID}}, & \mathrm{SEL}=1\\ V_{\mathrm{MID}}-V_{\mathrm{MID}}=0, & \mathrm{SEL}=0 \end{cases}
$$

With $V_{\mathrm{AVSS}}=0$ and $V_{\mathrm{MID}}=V_{\mathrm{AVDD}}/2$,

| SEL  | Upper excitation         | Lower excitation         |
| ---- | ------------------------ | ------------------------ |
| 0    | $0$                    | $0$                    |
| 1    | $+V_{\mathrm{AVDD}}/2$ | $-V_{\mathrm{AVDD}}/2$ |

Therefore, the upper half-circuit is equivalent to a conventional R–2R DAC with

$$
\boxed{V_{\mathrm{REF}}=\frac{V_{\mathrm{AVDD}}}{2}}
$$

plus the additional bias branch and output termination

Remember to **restore the common-mode voltage** after calculating the half-circuit output.

$$\begin{align}
V_{Px}&=V_{\mathrm{MID}}+v_{Px}\\
V_{Nx}&=V_{\mathrm{MID}}-v_{Px}\\
\end{align}$$





## Programmable Voltage Dividers

> C. Mangelsdorf, "Divider Magic [Shop Talk: What You Didn’t Learn in School]," in *IEEE Solid-State Circuits Magazine*, vol. 17, no. 3, pp. 18-25, Summer 2025 [[https://sci-net.xyz/10.1109/MSSC.2025.3582351](https://sci-net.xyz/10.1109/MSSC.2025.3582351)]

<span style="color:white; background-color:black">**Kelvin-Varley divider**</span>

![image-20261127231241206](biasing/image-20261127231241206.png)



<span style="color:white; background-color:black">**Dempsey-Gorman divider**</span>

![image-20261127232546970](biasing/image-20261127232546970.png)





## Decap

> Kevin Zheng. The Unsung Heroes – Dummies, Decaps, and More [[https://circuit-artists.com/the-unsung-heroes-dummies-decaps-and-more/](https://circuit-artists.com/the-unsung-heroes-dummies-decaps-and-more/)]
>
> The Difference Between MOM, MIM, and MOS Capacitors [[https://www.ansys.com/blog/difference-between-mom-mim-mos-capacitor](https://www.ansys.com/blog/difference-between-mom-mim-mos-capacitor)]
>
> MIM/MOM capacitor extraction boosts analog and RF designs [[https://www.eeworldonline.com/mim-mom-capacitor-extraction-boosts-analog-and-rf-designs/](https://www.eeworldonline.com/mim-mom-capacitor-extraction-boosts-analog-and-rf-designs/)]

![img](biasing/real-caps.png)

---



![img](biasing/decouple_vbias_comp-1.png)







## Power supply noise

> C. Mangelsdorf, "VDD is not your BFF: Four things you didn’t know could go wrong [Shop Talk: What You Didn’t Learn in School]," in *IEEE Solid-State Circuits Magazine*, vol. 14, no. 4, pp. 11-16, Fall 2022, doi: 10.1109/MSSC.2022.3205790
>
> —, "OMG, PSRR!: Protect yourself from your supplies [Shop Talk: What you Didn’t Learn in School]," in *IEEE Solid-State Circuits Magazine*, vol. 15, no. 3, pp. 10-17, Summer 2023 [[https://sci-net.xyz/10.1109/MSSC.2023.3287343](https://sci-net.xyz/10.1109/MSSC.2023.3287343)]



<span style="color:white; background-color:black">**Bandini Mountain**</span>

![image-20261128151323855](biasing/image-20261128151323855.png)



## Level Shifters (LS)

> Bernhard Wicht, ISSCC2020 T2: Analog Building Blocks of DC-DC Converters
>
> Y. Li, J. Zhao, Y. Liu and G. Wang, "A Comprehensive Study on the Design Methodology of Level Shifter Circuits," in IEEE Transactions on Circuits and Systems I: Regular Papers, vol. 70, no. 1, pp. 302-314, Jan. 2023 [[https://sci-net.xyz/10.1109/TCSI.2022.3213981](https://sci-net.xyz/10.1109/TCSI.2022.3213981)]

![image-20261109175551364](biasing/image-20261109175551364.png)

![lvl](biasing/lvl.svg)



## reference

B. Razavi, "The Design of a Low-Voltage Bandgap Reference [The Analog Mind]," in *IEEE Solid-State Circuits Magazine*, vol. 13, no. 3, pp. 6-16, Summer 2021, [[https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_3_2021.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_3_2021.pdf)]

Shanthi Pavan, IIT Madras, India , ISSCC 2026: Circuit Insights *Voltage and Current Reference Generation* [[https://youtu.be/i1bKJvtiXmY](https://youtu.be/i1bKJvtiXmY)], [[slides](https://www.dropbox.com/scl/fo/s3awhbmbp9ad6s0732hhq/AKFhh4Pyh1OrvUwMJQuc-JM?rlkey=6vzkd4mkvsuhgzeoajgzciw8q&e=2&st=qw2cuxjh&dl=0)]
