---
title: Frequency Divider
date: 2024-05-12 09:36:14
tags:
categories:
- link
mathjax: true
---

<span style="background-color:yellow">**Divider should operate correctly up to the maximum output clock frequency of interest plus some margin**</span>



## Asynchronous vs Synchronous Divider

> Sam Palermo, ECEN620: Network Theory Broadband Circuit Design Fall 2025 Lecture 8: Divider Circuits  [[https://people.engr.tamu.edu/spalermo/ecen620/lecture08_ee620_dividers.pdf](https://people.engr.tamu.edu/spalermo/ecen620/lecture08_ee620_dividers.pdf)]
>
> Michael Perrott August 12, 2008, Short Course On Phase-Locked Loops and Their Applications Day 2, PM Lecture Basic Building Blocks (Part II) High Speed Frequency Dividers, Phase Detectors, Charge Pumps, and Loop Filter Design [[https://cppsim.org/PLL_Lectures/day2_pm.pdf](https://cppsim.org/PLL_Lectures/day2_pm.pdf)]

![image-20260815221338155](divider/image-20260815221338155.png)

![image-20261001084429722](divider/image-20261001084429722.png)

![image-20261001084530813](divider/image-20261001084530813.png)



---



<span style="color:blue">***divide-by-3***</span>

![image-20261101230300141](divider/image-20261101230300141.png)





<span style="color:blue">***divide-by-7***</span>

![div-7](divider/div-7.svg)

![div-7-timing.drawio](divider/div-7-timing.drawio.svg)

**No lock-up**: every one of all 16 starting states (4 DFF) of the four flip-flops settles into this same period-7 pattern



## Dual Modulus Prescaler (DMP)

> 【锁相环 PLL 第26讲 姹紫嫣红 Prescalers】 [[https://www.bilibili.com/video/BV1Dm411D7yo](https://www.bilibili.com/video/BV1Dm411D7yo)]

**MC**: **m**odulus **c**ontrol

<span style="color:blue">***divide-by-2/3***</span>

![image-20260815211327476](divider/image-20260815211327476.png)

![image-20261101174453523](divider/image-20261101174453523.png)

![image-20261129174320472](divider/image-20261129174320472.png)



<span style="color:blue">***Divide-by-5***</span>

![image-20261210224640163](divider/image-20261210224640163.png)

![div5](divider/div5.svg)

![div5-timing.drawio](divider/div5-timing.drawio.svg)

Both implementations are functionally equivalent and self-starting



<span style="color:blue">***divide-by-3/4***</span>

![image-20261128193540620](divider/image-20261128193540620.png)







<span style="color:blue">***divide-by-3 w/ 50% duty cycle***</span>

![image-20261101180638995](divider/image-20261101180638995.png)



<span style="color:blue">***divide-by-4/5***</span>

![image-20260815213030044](divider/image-20260815213030044.png)



<span style="color:blue">***divide-by-4/5 w/ 50% duty cycle***</span>

Use one mode bit $M$: **$M=0$ selects divide-by-4; $M=1$ selects divide-by-5**

![Selectable divide-by-4/5 circuit with a negative-edge DFF and an SR latch](divider/div-4-5-50-circuit.drawio.svg)

| Mode      | Feedback                       | Set input $a$ | Repeating state sequence $(q_1q_2q_3q_4)$ | Output high / low |
| --------- | ------------------------------ | ------------- | ----------------------------------------- | ----------------- |
| $M=0$: ÷4 | $d=\overline{q_1+q_2+q_3}$     | $q_4$         | $1000\to0100\to0010\to0001\to1000$        | $2T / 2T$         |
| $M=1$: ÷5 | $d=\overline{q_1+q_2+q_3+q_4}$ | $r$           | $1000\to0100\to0010\to0001\to0000\to1000$ | $2.5T / 2.5T$     |

![Divide-by-4 timing: latch inputs a and b produce 2T high and 2T low](divider/div-4-5-50-timing-div4.drawio.svg)

![Divide-by-5 timing: the negative-edge DFF delays a by half a cycle for 2.5T high and low](divider/div-4-5-50-timing-div5.drawio.svg)





<span style="color:blue"> ***Divide-by-8/9***</span>

![image-20260815213540694](divider/image-20260815213540694.png)

![image-20261129102730099](divider/image-20261129102730099.png)

<span style="color:blue"> ***Divide-by-15/16***</span>

![image-20261101175028763](divider/image-20261101175028763.png)



## divide by 2/3

![image-20261128164022042](divider/image-20261128164022042.png)

*Fig 1(a) timing diagram*

![div-3.drawio](divider/div-3.drawio.svg)

**reset is not avoided** due to $Q_1\overline{Q_2}=00$ not in state transition

With the state written as $Q_1Q_2$, Fig. 1(a) is a two-bit Johnson counter that skips `01`.

*Fig 1(b) timing diagram* $\text{MC}=1$

![div3_MMD.drawio](divider/div3_MMD.drawio.svg)

In Fig. 1(b) , $Q_1$ is $Q_2$ delayed by one clock; The second AND gate sets $Q_2$ high only when both $Q_2$ and its delayed copy are low

| Circuit                    | State variables     | Repeating sequence  |
| -------------------------- | ------------------- | ------------------- |
| Fig. 1(a)                  | $Q_1Q_2$            | `00 → 10 → 11 → 00` |
| Fig. 1(b), $\mathrm{MC}=1$ | $\overline{Q_1}Q_2$ | `00 → 10 → 11 → 00` |
| Fig. 1(b), $\mathrm{MC}=1$ | $Q_1Q_2$            | `00 → 01 → 10 → 00` |

![image-20261128192754489](divider/image-20261128192754489.png)

![div3-dot](divider/div3-dot.svg)



<span style="color:blue"> ***Divide-by-5***</span>

![image-20261128201125282](divider/image-20261128201125282.png)

![div-5.drawio](divider/div-5.drawio.svg)

<span style="background-color:yellow">All eight cases reach the **same five-state cycle pattern**</span>

![div5-all-initial-states.drawio](divider/div5-all-initial-states.drawio.svg)



---

<span style="color:blue">***Divide-by-5***</span>

![image-20261128202920541](divider/image-20261128202920541.png)

![fig15-33-divide-by-five.drawio](divider/fig15-33-divide-by-five.drawio.svg)

Using the figure's bit order $(Q_1,\overline{Q_2},\overline{Q_3})$, the repeating cycle is

$$
011 \rightarrow 101 \rightarrow 010 \rightarrow 110 \rightarrow 100 \rightarrow 011
$$

The three states outside the cycle enter it on the first CK rising edge: `000 → 011`, `001 → 010`, and `111 → 101`



## Vaucher's modular MMD

> C. S. Vaucher, I. Ferencic, M. Locher, S. Sedvallson, U. Voegeli and Z. Wang, "A family of low-power truly modular programmable dividers in standard 0.35-/spl mu/m CMOS technology," in *IEEE Journal of Solid-State Circuits*, vol. 35, no. 7, pp. 1039-1045, July 2000 [[https://sci-hub.ru/10.1109/4.848214](https://sci-hub.ru/10.1109/4.848214)]
>
> —, *Architectures for RF Frequency Synthesizers*. New York, NY, USA: Springer, 2002.
>
> 【锁相环 PLL 第27讲 瓜熟蒂落 Wide Range Modulus】[[https://www.bilibili.com/video/BV1P2421F7Vs/](https://www.bilibili.com/video/BV1P2421F7Vs/)]
>

Popular MMD topologies include the **pulse-swallow counter** and **Vaucher’s structure**. Used for our millimeter-wave design, the latter also lends itself to loop scaling much more easily. This is due to its **modular form**

A major advantage of this architecture is the lack of long delay loops since feedback is only present between adjacent cells





![image-20261129205915382](divider/image-20261129205915382.png)

*Fig 1(b)* $\div 2/3$ cell

| B    | MC   | div ratio |
| ---- | ---- | --------- |
| 0    | 0    | *2*       |
| 0    | 1    | *2*       |
| 1    | 0    | *2*       |
| 1    | 1    | **3**     |



---



![image-20261201221808100](divider/image-20261201221808100.png)


![wide-range-mmd.drawio](divider/wide-range-mmd.drawio.svg)

In this ÷13 example, **the third stage divides $F_{O2}$ by 3 on every output cycle**. Its modulus-control input is tied high, so $P_2=1$ selects ÷3 continuously

$P_i$:  programming input




---

<span style="color:white; background-color:black">**extended division range architecture**</span>

**“With extended division range” means the same MMD can produce smaller divide ratios by <span style="color:blue">shortening the effective chain of 2/3 cells</span>.** For example, a basic five-cell chain covers **÷32 to ÷63**. If the extension lets cell 3, 4, or 5 serve as the last effective cell, the same hardware covers **every integer from ÷8 to ÷63**

![image-20261201213927081](divider/image-20261201213927081.png)



![vaucher-mmd](divider/vaucher-mmd.svg)





---

<span style="color:white; background-color:black">**duty cycle expander**</span>

<span style="color:blue">use OR to combine narrow pulse to wide pulse to correct duty cycle</span>

![image-20261202002631574](divider/image-20261202002631574.png)

In Vaucher’s Fig. 4, Dlatch 3 receives $D_3=p\land Q_4$ and is transparent while the **local clock is low**.

| Cell’s program bit | $Q_3$ in steady state                                        | Relationship to $Q_4$                                        |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| $p=1$              | Dlatch 3 passes the $Q_4$ pulse during its transparent phase. | Both produce one pulse per MMD cycle. Their edges can occur at different times. |
| $p=0$              | Dlatch 3 clears $Q_3$ on its next transparent phase and holds it low thereafter. | $Q_4=\mathrm{modout}$ still pulses once per MMD cycle.       |

For example, with **$p_2p_1p_0=010$ (÷10)**, all three $Q_4$ outputs pulse at $f_\text{in}/10$ **Only cell 2’s $Q_3$** also pulses at $f_\text{in}/10$, because $p_1=1$. The $Q_3$ outputs of cells 1 and 3 stay low.

This is how each cell can **propagate the end-of-cycle pulse through $Q_4$** while its program bit independently controls whether $Q_3$ enables a local ÷3 interval.



In Vaucher’s Fig. 4 $D_4=\mathrm{modin}\land Q_2$. **In steady state, $Q_2=0$ masks only part of the incoming $\mathrm{modin}$ pulse.** When $Q_2$ goes high, \(\mathrm{modin}\) is still high. Once Dlatch 4 opens, $Q_4=\mathrm{modout}$ goes high and passes the end-of-cycle pulse **one cell back toward $F_\text{in}$**.



![vaucher-div8-p000.drawio](divider/vaucher-div8-p000.drawio.svg)

![vaucher-div9-p001.drawio](divider/vaucher-div9-p001.drawio.svg)

![vaucher-div10-p010.drawio](divider/vaucher-div10-p010.drawio.svg)

![vaucher-div12-p100.drawio](divider/vaucher-div12-p100.drawio.svg)

![vaucher-div15-p111.drawio](divider/vaucher-div15-p111.drawio.svg)

<span style="color:blue">For Vaucher’s MMD with a **fixed divide word**, the initial state can change **which input-clock edge produces the first output pulse**. The divider can enter the same repeating cycle at different points. **You need a reset or equivalent synchronization if you require a repeatable starting phase.**</span>





---

> S. B. Sleiman, J. G. Atallah, S. Rodriguez, A. Rusu and M. Ismail, "Wide-division-range high-speed fully programmable frequency divider," *2008 Joint 6th International IEEE Northeast Workshop on Circuits and Systems and TAISA Conference*, Montreal, QC, Canada, 2008, pp. 17-20 [[https://sci-hub.ru/10.1109/NEWCAS.2008.4606310](https://sci-hub.ru/10.1109/NEWCAS.2008.4606310)]

<span style="color:white; background-color:black">**output from the modout of the 2nd cell**</span>

![image-20261202212744977](divider/image-20261202212744977.png)

![image-20261202213022868](divider/image-20261202213022868.png)



---

> C. Marcu, "LO Generation and Distribution for 60GHz Phased Array Transceivers," Ph.D. dissertation, Dept. Elect. Eng. Comput. Sci., Univ. California, Berkeley, Berkeley, CA, USA, 2011. [Online]. Available: [[https://www2.eecs.berkeley.edu/Pubs/TechRpts/2011/Archive/EECS-2011-132.pdf](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2011/Archive/EECS-2011-132.pdf)] 

<span style="color:white; background-color:black">**$P_i$ lock in**</span>

![image-20261202223110577](divider/image-20261202223110577.png)

![image-20261202223244168](divider/image-20261202223244168.png)


---

> Q. J. Gu and Z. Gao, "A CMOS High Speed Multi-Modulus Divider With Retiming for Jitter Suppression," in *IEEE Microwave and Wireless Components Letters*, vol. 23, no. 10, pp. 554-556, Oct. 2013, doi: 10.1109/LMWC.2013.2248080 [[https://www.ece.ucdavis.edu/hsics/wp-content/uploads/sites/4/2015/04/2013_A-CMOS-High-Speed-Multi-Modulus-Divider-With-Retiming-for-Jitter-Suppression.pdf](https://www.ece.ucdavis.edu/hsics/wp-content/uploads/sites/4/2015/04/2013_A-CMOS-High-Speed-Multi-Modulus-Divider-With-Retiming-for-Jitter-Suppression.pdf)]

<span style="color:white; background-color:black">**Multi-Modulus Divider With Retiming**</span>

![image-20260815214721784](divider/image-20260815214721784.png)

<span style="background-color:yellow">***extra one cycle delay*** vs ***reducing accumulated noise*** from the last retiming DFF</span>

![image-20260815221958790](divider/image-20260815221958790.png)

---

> Y. Zhao, M. Forghani and B. Razavi, "A 20-GHz PLL With 20.9-fs Random Jitter," in IEEE Journal of Solid-State Circuits, vol. 58, no. 6, pp. 1597-1609, June 2023, doi: 10.1109/JSSC.2022.3225105 [[https://www.seas.ucla.edu/brweb/papers/Journals/Yu_JSSC_2023_20fs.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/Yu_JSSC_2023_20fs.pdf)]
>
> Y. Zhao, "Low Jitter Techniques for High-Speed Phase-Locked Loops," Ph.D. dissertation, Dept. Elect. Comput. Eng., Univ. California, Los Angeles, Los Angeles, CA, USA, 2022. [[https://escholarship.org/content/qt4t69s8z1/qt4t69s8z1.pdf](https://escholarship.org/content/qt4t69s8z1/qt4t69s8z1.pdf)]

<span style="color:white; background-color:black">Multi-Stage Flip-Flop Retiming for MMD</span>

To alleviate retiming flipflop metastability, cascaded flipflop are used

![image-20261222204306060](divider/image-20261222204306060.png)

![image-20261222204529930](divider/image-20261222204529930.png)




## divide by 1.5

> US9065449B2 High-speed divide-by-1.5 circuit with 50 percent duty cycle [[https://patents.google.com/patent/US9065449B2](https://patents.google.com/patent/US9065449B2)]
>
> Xu, Haojie & Luo, Bao & Jin, Gaofeng & Feng, Fei & Guo, Huanan & Gao, Xiang & Deo, Anupama. (2022). A Flexible 0.73-15.5 GHz Single LC VCO Clock Generator in 12 nm CMOS. IEEE Transactions on Circuits and Systems II: Express Briefs. 69. 4238 - 4242. [[https://www.researchgate.net/publication/382240520_A_Flexible_073-155_GHz_Single_LC_VCO_Clock_Generator_in_12_nm_CMOS](https://www.researchgate.net/publication/382240520_A_Flexible_073-155_GHz_Single_LC_VCO_Clock_Generator_in_12_nm_CMOS)]

<span style="color:white; background-color:black">divide-by-3 + frequency doubler</span>

![image-20260604215120255](divider/image-20260604215120255.png)

---



<span style="color:white; background-color:black">divide-by-3 + combinational logic</span>

![div1p5.drawio](divider/div1p5.drawio.svg)

Using PI, ck1p5 & ck1p5_Q with 50% duty cycle



## Frequency Divider Effect

> Gunnman, Kiran, and Mohammad Vahidfar. *Selected Topics in RF, Analog and Mixed Signal Circuits and Systems*. Aalborg: River Publishers, 2017
>
> Arora, Mohit. “Clock Dividers Made Easy.” (2002). [[https://www.mikrocontroller.net/attachment/177198/Clock_Dividers_Made_Easy.pdf](https://www.mikrocontroller.net/attachment/177198/Clock_Dividers_Made_Easy.pdf)]
>
> Darabi H. Radio Frequency Integrated Circuits and Systems. 2nd ed. Cambridge University Press; 2020.

![image-20240803225130324](divider/image-20240803225130324.png)

Large values of N lowers the loop BW which is bad for jitter

### Noise in dividers (jitter generation)

> S. Levantino, L. Romano, S. Pellerano, C. Samori and A. L. Lacaita, "Phase noise in digital frequency dividers," in *IEEE Journal of Solid-State Circuits*, vol. 39, no. 5, pp. 775-784, May 2004 [[https://sci-hub.se/10.1109/JSSC.2004.826338](https://sci-hub.se/10.1109/JSSC.2004.826338)]
>
> Lacaita, Andrea Leonardo, Salvatore Levantino, and Carlo Samori. *Integrated frequency synthesizers for wireless systems*. Cambridge University Press, 2007.

*TODO* &#128197;





---

> Enrico Rubiola. Phase Noise and Jitter in Digital Electronics [[https://rubiola.org/pdf-slides/2016T-EFTF--Noise-in-digital-electronics.pdf](https://rubiola.org/pdf-slides/2016T-EFTF--Noise-in-digital-electronics.pdf)]

![image-20250724072155205](divider/image-20250724072155205.png)



---


> W. F. Egan, "Modeling phase noise in frequency dividers," in IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control, vol. 37, no. 4, pp. 307-315, July 1990 [[https://sci-hub.se/10.1109/58.56498](https://sci-hub.se/10.1109/58.56498)]
>
> PLL + PSS + PNOISE convergence [[https://community.cadence.com/cadence_technology_forums/f/custom-ic-design/48474/pll-pss-pnoise-convergence/1376833](https://community.cadence.com/cadence_technology_forums/f/custom-ic-design/48474/pll-pss-pnoise-convergence/1376833)]

---

Signal Source Analyzer: measurement is based on time-average(or frequency-domain) method

real-time digital oscilloscope: measure sampled jitter directly

> [[https://community.cadence.com/cadence_technology_forums/f/custom-ic-design/41797/inconsistent-phase-noise-results-of-divide-by-2-phase-using-different-pnoise-method/1360890](https://community.cadence.com/cadence_technology_forums/f/custom-ic-design/41797/inconsistent-phase-noise-results-of-divide-by-2-phase-using-different-pnoise-method/1360890)]





### phase margin impact

 **type-I PLLs**

![image-20241222152826102](divider/image-20241222152826102.png)

![image-20241222152916367](divider/image-20241222152916367.png)

 frequency divider weakens the feedback and ***increases** the phase margin*



---

**type-II PLLs**

![image-20241222153430163](divider/image-20241222153430163.png)

 frequency divider weakens the feedback and ***decrease** the phase margin*




### phase noise & jitter

> [[Timing 101: The Case of the Jitterier Divided-Down Clock, Silicon Labs]](https://community.silabs.com/s/share/a5U1M000000knweUAA/timing-101-the-case-of-the-jitterier-divideddown-clock?language=en_US)
>
> [[How division impacts spurs, phase noise, and phase]](https://www.planetanalog.com/how-division-impacts-spurs-phase-noise-and-phase/)
>
> [[Phase Noise Theory: Ideal Frequency Multipliers and Dividers]](http://www.ko4bb.com/~bruce/IdealFreqMultDiv.html)

![image-20241013212542173](divider/image-20241013212542173.png)

- Multiplying the frequency of a signal by a factor of N using an **ideal** frequency multiplier increases the phase noise of the multiplied signal by $20\log(N)$ dB.
- Similarly dividing a signal frequency by $N$ reduces the phase noise of the output signal by $20\log(N)$  dB

> The sideband offset from the carrier in the frequency multiplied/divided signal is the same as for the original signal.



#### $20\log (N)$ Rule

If the carrier frequency of a clock is divided down by a factor of $N$ then we expect the phase noise to decrease by $20\log(N)$.The primary assumption here is a *noiseless* conventional digital divider.

> The $20\log(N)$ rule only applies to *phase noise* and *not integrated phase noise or phase jitter*. Phase jitter should generally measure about the **same**.



![20log(N).png](divider/rtaImage-1720945161770-5.png)

#### What About Phase Jitter?

We integrate *SSB* phase noise *L*(f) [dBc/Hz] to obtain rms phase jitter in seconds as follows for “brick wall” integration from f1 to f2 offset frequencies in Hz and where f0 is the carrier or clock frequency.

![phase jitter.png](divider/rtaImage.png)

Note that the rms phase jitter in seconds is inversely proportional to f0. When frequency is divided down, the phase noise, *L*(f), goes down by a factor of 20log(N). However, since the frequency goes down by N also, the phase jitter expressed in units of time is constant.

Therefore, phase noise curves, related by 20log(N), with the same phase noise shape over the *jitter bandwidth*, are expected to yield the same phase jitter in seconds.




## Effective Divide Ratio

> Sam Palermo, ECEN620: Network Theory Broadband Circuit Design Fall 2025, *Lecture 10: Fractional-N Frequency Synthesizers* [[https://people.engr.tamu.edu/spalermo/ecen620/lecture10_ee620_fracn_freq_synth.pdf](https://people.engr.tamu.edu/spalermo/ecen620/lecture10_ee620_fracn_freq_synth.pdf)]

![image-20260609073055225](divider/image-20260609073055225.png)

with $M_{ref}$, the number of reference clock cycles
$$
A\cdot \frac{T_{ref}}{N} + B\cdot \frac{T_{ref}}{N+1} = M_{ref} T_{ref} \qquad N_{vco} = A +B
$$

yield effective divide ratio
$$
N_{eff} = \frac{N_{vco}}{M_{ref}} = \boxed{ \frac{A+B}{\frac{A}{N} + \frac{B}{N+1}} } = \textcolor{red}{\frac{\frac{A}{N}}{\frac{A}{N} + \frac{B}{N+1}}}\cdot N + \textcolor{blue}{\frac{\frac{B}{N+1}}{\frac{A}{N} + \frac{B}{N+1}}}\cdot (N+1)
$$





## modulo-$M$ Counter

> Ring-Counter,Johnson-Counter [[https://igulms.iqdigit.com/storage/15810/Ring-Counter,Johnson-Counter.pdf](https://igulms.iqdigit.com/storage/15810/Ring-Counter,Johnson-Counter.pdf)]

![image-20261129110057147](divider/image-20261129110057147.png)



<span style="color:white; background-color:black">**counter as FSM**</span>

![image-20261101171306105](divider/image-20261101171306105.png)

![image-20261101171839832](divider/image-20261101171839832.png)

![image-20261101173106754](divider/image-20261101173106754.png)



<span style="color:white; background-color:black">**straightring   counter**</span>, a.k.a. <span style="color:white; background-color:black">**one-hot counter**</span>

connects the output of the **last shift register** to the first shift register input and circulates a single one (or zero) bit around the ring

![4-bit ring counter using four D-type flip flops. Synchronous clock and reset line shown.](divider/500px-Overbeck_Counter_4bit.svg.pngutm_source=en.wikipedia.png)

<span style="background-color:yellow">If $N$ flip-flop are there, then it counts $\color{red}N$ states</span>



<span style="color:white; background-color:black">**Johnson counter**</span>, a.k.a. <span style="color:white; background-color:black">**twisted ring counter**</span>

connects the **last shift register's complemented output** to the input of the first register and circulates a stream of ones followed by zeros around the ring

![4-bit Johnson counter using four D-type flip flops. Synchronous clock and reset line shown.](divider/500px-Johnson_Counter_4bit.svg.pngutm_source=en.wikipedia.png)

<span style="background-color:yellow">If $N$ flip-flop are there, then it counts $\color{red}2N$ states</span>



![blog_asset_1784665144352_vx05no](divider/blog_asset_1784665144352_vx05no.jpg)


<span style="color:blue">counter can be used as clock divider</span>

![johnsoncounter-div](divider/johnsoncounter-div.svg)



---

![image-20261129110818017](divider/image-20261129110818017.png)

![image-20261129110936991](divider/image-20261129110936991.png)



---

![image-20261129113425773](divider/image-20261129113425773.png)


## frequency doubler

To build a frequency doubler using a NOR SR latch, an XOR gate, and a 4-phase clock input

Because a NOR SR latch is active-high ($S=1$ sets $Q=1$; $R=1$ resets $Q=0$; $S=R=1$ is forbidden), use non-overlapping phase pairs for $S$ and $R$

![freqx2](divider/freqx2.svg)


![freqX2_timing.drawio](divider/freqX2_timing.drawio.svg)



---

<span style="color:white; background-color:black">**cross-coupled NOR-based SR latch**</span>

**RST** is useful when both clocks are initially low

- With both inputs and `RST` initially low, the DC operating point converged to on startup ambiguity

![sr-reset](divider/sr-reset.svg)

![NOR-latch-8T](divider/NOR-latch-8T.svg)



## reference

B. Razavi, "The Design of a Millimeter-Wave Frequency Divider [The Analog Mind]," in *IEEE Solid-State Circuits Magazine*, vol. 14, no. 4, pp. 6-16, Fall 2022 [[https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_Fall_2022.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_Fall_2022.pdf)]

—, "The Design of a Millimeter-Wave Frequency Synthesizer [The Analog Mind]," in *IEEE Solid-State Circuits Magazine*, vol. 15, no. 2, pp. 6-13, Spring 2023 [[https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_2_2023.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_2_2023.pdf)]

---

Lacaita, Andrea Leonardo, Salvatore Levantino, and Carlo Samori. *Integrated frequency synthesizers for wireless systems*. Cambridge University Press, 2007

Darabi H. Radio Frequency Integrated Circuits and Systems. 2nd ed. Cambridge University Press; 2020.

Razavi, Behzad. Design of CMOS Phase-Locked Loops: From Circuit Level to Architecture Level. Cambridge University Press; 2020.
