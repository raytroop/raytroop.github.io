---
title: ADC Characterization & Calibration
date: 2024-08-19 14:50:27
tags:
categories:
- adc-dac
mathjax: true
---

![image-20261204215650855](adc-calib/image-20261204215650855.png)



<span style="color:blue">**Skew** Calibration **per T/H**</span>

<span style="color:blue">**Gain/offset** Calibration **per sub-ADC**</span>

![image-20261212211736501](adc-calib/image-20261212211736501.png)

> Z. Guo et al., "6.2 A 112.5Gb/s ADC-DSP-Based PAM-4 Long-Reach Transceiver with >50dB Channel Loss in 5nm FinFET," 2022 IEEE International Solid-State Circuits Conference (ISSCC), San Francisco, CA, USA, 2022, pp. 116-118 [[https://sci-net.xyz/10.1109/ISSCC42614.2022.9731650](https://sci-net.xyz/10.1109/ISSCC42614.2022.9731650)]
>
> Gain Kim, 2023. Equalization, Architecture, and Circuit Design for High-Speed Serial Link Receiver [[www.theise.org/...](https://www.theise.org/wp-content/uploads/2023/10/Analog_1_%EA%B9%80%EA%B0%80%EC%9D%B8%EA%B5%90%EC%88%98%EB%8B%98_DGIST_LectureNote-Min-Jae-Seo.pdf)]



## Figures of Merit (FoMs)

> B. Murmann, "ADC Performance Survey 1997-2022," [Online]. Available: [[https://github.com/bmurmann/ADC-survey](https://github.com/bmurmann/ADC-survey)]
>
> Carsten Wulff, "Advanced Integrated Circuits 2025" [[http://analogicus.com/aic2025/2025/02/20/Lecture-6-Oversampling-and-Sigma-Delta-ADCs.html#high-resolution-fom](http://analogicus.com/aic2025/2025/02/20/Lecture-6-Oversampling-and-Sigma-Delta-ADCs.html#high-resolution-fom)]

![image-20260503082957057](adc-calib/image-20260503082957057.png)

![image-20261001232555743](adc-calib/image-20261001232555743.png)

**Walden FoM unit**: <span style="color:blue">**J/conv-step**</span>  [joules per conversion]

"Conversion-step" in the Walden FoM doesn't mean a physical operation like a comparator decision or a clock cycle. It means one **quantization level**, i.e., one effective LSB step out of the 2<sup>ENOB</sup> levels the converter can distinguish

![image-20261001233710421](adc-calib/image-20261001233710421.png)

![image-20260503113513018](adc-calib/image-20260503113513018.png)

![image-20260503092050266](adc-calib/image-20260503092050266.png)

For Scherier FoM (DR, SNDR)

![image-20260503110815315](adc-calib/image-20260503110815315.png)

![image-20260503111053594](adc-calib/image-20260503111053594.png)

![image-20260503120427004](adc-calib/image-20260503120427004.png)



![image-20260920225732153](adc-calib/image-20260920225732153.png)

|                             | Wang, ISSCC 24 | Pfaff, ISSCC 24 | Li, ISSCC 24 | Nguyen, ISSCC 24 |
| --------------------------- | -------------- | --------------- | ------------ | ---------------- |
| **Sampling rate (Fs) Gs/s** | 106            | 112             | 105          | 200              |
| **SNDR, hf (dB)**           | 30             | 25.5            | 39.2         | 36.1             |
| **RX Power**                | 288            | 448             | 698          | 400              |
| **FOM,hf (dB)**             | 82.6           | 76.5            | 88.0         | 90.1             |



## Offset & Gain Error

> Kwantae Kim, Integrated Analog Systems D - Lecture 10 (ADC) [[https://youtu.be/IEdbLNJb9wQ](https://youtu.be/IEdbLNJb9wQ)]

![image-20260426180449791](adc-calib/image-20260426180449791.png)

![image-20260426173822772](adc-calib/image-20260426173822772.png)

> ![image-20260426173906024](adc-calib/image-20260426173906024.png)

---



![image-20250825151821455](adc-calib/image-20250825151821455.png)

![image-20250825152414651](adc-calib/image-20250825152414651.png)





##  Offset Calibration

**measured** in **digital** domain: **long-term averages** of ADC out

> If the input has a nonzero mean, the output average also contains the signal’s DC component, so it does not identify offset alone

![image-20260925232441699](adc-calib/image-20260925232441699.png)

**corrected** in **analog** domain:  **ADC dynamic range reduction** due to the offset, which holds if we force the offset of each channel to zero rather than make the offsets of different channels equal

> ![image-20260925234147852](adc-calib/image-20260925234147852.png)

![image-20260927110355108](adc-calib/image-20260927110355108.png)

---



![image-20260926002408716](adc-calib/image-20260926002408716.png)

The offset-correction DAC here is a switched-capacitor DAC. Its digital code selects which capacitor bottom plates switch between ground and $V_{\mathrm{REF}}$

The op-amp holds the summing node approximately at **virtual ground**. The injected charge is balanced through feedback capacitor $C_2$, causing **$V_{\mathrm{res}}$ to change**.

For an ideal op-amp, the correction-induced output step is

$$
\boxed{\Delta V_{\mathrm{res}} =-\frac{\sum_k C_{D,k}\,\Delta V_{b,k}}{C_2}}
$$

where $C_{D,k}$ are the correction-DAC capacitors and $\Delta V_{b,k}$ are their bottom-plate voltage changes.

Thus, the DAC supplies a digitally controlled **charge correction**, which the MDAC converts into an output-voltage correction.

---

![image-20260926003059811](adc-calib/image-20260926003059811.png)

The correction DAC's bottom plates remain fixed during these trials, but **its capacitance still loads $X$**

neglecting other parasitic capacitances:

$$
G_{Q\rightarrow V,\mathrm{ideal}}=\frac{1}{C_{\mathrm{SAR}}}, \qquad \boxed{G_{Q\rightarrow V,\mathrm{loaded}} =\frac{1}{C_{\mathrm{SAR}}+C_{\mathrm{CALIB}}}}
$$

During a SAR bit trial, switching capacitor $C_k$ by $\Delta V_{b,k}$ therefore produces

$$
\Delta V_X=\frac{C_k\,\Delta V_{b,k}} {C_{\mathrm{SAR}}+C_{\mathrm{CALIB}}}
$$

 Every SAR DAC voltage step is reduced by

$$
\boxed{\alpha=\frac{C_{\mathrm{SAR}}} {C_{\mathrm{SAR}}+C_{\mathrm{CALIB}}}<1}
$$

**the SAR DAC gain decreases, whereas the ADC’s output-code-per-volt gain increases.** In the shown circuit, the sampling switch directly sets $V_X=V_{\mathrm{in}}$, so the sampled input is not attenuated. Smaller DAC steps mean more code is needed to balance the same input:
$$
\boxed{\frac{G_{\mathrm{ADC}}}{G_{\mathrm{ADC,ideal}}} =\frac{1}{\alpha} =1+\frac{C_{\mathrm{CALIB}}}{C_{\mathrm{SAR}}}}
$$



![sar-dac-step-and-adc-gain](adc-calib/sar-dac-step-and-adc-gain.svg)



---

<span style="color:white; background-color:black">**dc offset calibration by accumulation and averaging**</span>

![dc-remove.drawio](adc-calib/dc-remove.drawio.svg)



## Gain Calibration

> T. Ali *et al*., "6.4 A 180mW 56Gb/s DSP-Based Transceiver for High Density IOs in Data Center Switches in 7nm FinFET Technology," *2019 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2019, pp. 118-120 [[https://sci-hub.ru/10.1109/ISSCC.2019.8662523](https://sci-hub.ru/10.1109/ISSCC.2019.8662523)]

![image-20261225000535252](adc-calib/image-20261225000535252.png)



---

> Zhang, J., Zhang, H., Yang, B. and Zhang, R. (2019), Joint background calibration of gain and timing mismatch errors with low hardware cost for time-interleaved ADCs. IET Circuits Devices Syst., 13: 203-210. https://doi.org/10.1049/iet-cds.2018.5194
>
> M. Waltari, “N-path interleaving analog-to-digital converter (ADC) with offset gain and timing mismatch calibration,” U.S. Patent 9 281 834 B1, Mar. 8, 2016. [[Google Patents](https://patents.google.com/patent/US9281834B1/en)] [[PDF](https://patentimages.storage.googleapis.com/f0/20/51/e2c5d32ab7cc55/US9281834.pdf)]

using `abs` to obtain the magnitude

![gain-calib](adc-calib/gain-calib.svg)

The gain detector estimates the mean absolute value (MAV) of each channel

$$
A_m[n]=\frac{1}{M}\sum_{k=0}^{M-1}|x_k^{(m)}|
$$

The iteration equation can be written as

$$\begin{aligned}
 g_m[n+1] =&\, g_m[n]\\ 
&+\underbrace{\eta(g_{\mathrm{tgt}}[n]-A_m[n])}_{\text{Gain mismatch correction}}\\ 
&-\underbrace{\eta_{\mathrm{ave\_rej}} \overline{ g}[n-1]}_{\text{Common-mode gain control}}
\end{aligned}$$

where

$$
\overline{ g}[n]= \frac{1}{P}\sum_{i=0}^{P-1} g_i[n]
$$

Here, $M$ is the number of samples per accumulation interval and $P$ is the number of sub-ADCs

<span style="color:white; background-color:black">**Why is average gain rejection necessary?**</span>

<span style="background-color:yellow">For a $P$-channel TI-ADC, there are only $P-1$ independent relative gain mismatches</span>

<span style="background-color:yellow">However, there are \(P\) independently adjustable gain correction coefficients.</span>

Consequently, **one additional constraint** is required to uniquely determine all correction coefficients

The patent US9281834B1 proposes two solutions

|                        | Fig. 7A                                     | Fig. 7B           |
| ---------------------- | ------------------------------------------- | ----------------- |
| Method                 | Average rejection                           | Reference channel |
| Number of accumulators | $P$                                         | $P-1$             |
| Additional constraint  | $\displaystyle\sum_{i=0}^{P-1}\Delta g_i=0$ | $\Delta g_0=0$    |
| Channel treatment      | Symmetric                                   | Asymmetric        |

![image-20261229232458479](adc-calib/image-20261229232458479.png)

A suitable constraint is
$$
\boxed{\frac{1}{P}\sum_{i=0}^{P-1} g_i=0}
$$

which implies that the average digital correction multiplier is unity.

$$
\frac{1}{P}\sum_{i=0}^{P-1}(1+ g_i)=1
$$




## Phase Calibration

![image-20260927112522831](adc-calib/image-20260927112522831.png)

![image-20260927112535725](adc-calib/image-20260927112535725.png)

---

> J. Shin and H. Hedayati, Xilinx, “Circuit for and method of compensating for mismatch in a time-interleaved analog-to-digital converter,” [[https://patents.google.com/patent/WO2017184285A1/en](https://patents.google.com/patent/WO2017184285A1/en)]

For a <span style="color:blue">positive delay-control gain</span> and assuming $S_{AVG}$ is the average MAD across all channels

$$
skew_m[n+1] =\, skew_m[n]-\mu\left( \frac{1}{M}\sum_{k=0}^{M-1} TED_{skew,k}^{(m)} ~\mathbf{\textcolor{blue}{-}}~S_{AVG} \right)
$$

where $TED_{skew,k}^{(m)} = |adc_m(k)-adc_{m-1}(k)|$ and $\mu>0$

For channel \(m=0\), the preceding sample should come from the previous interleaving frame

$$
TED_{skew_k}^{(0)} = |adc_0(k)-adc_{P-1}(k-1)|
$$

![phase-calib-tiadc](adc-calib/phase-calib-tiadc.svg)


|                           | Autocorrelation | MAD       |
| ------------------------- | --------------- | --------- |
| Sampling interval         | Increases       | Increases |
| Detector output           | Decreases       | Increases |
| Detector output − Mean    | Negative        | Positive  |
| Required delay adjustment | Decrease        | Decrease  |
| Update polarity           | $+$             | $-$       |





## Autocorrelation-based Skew Calibration

> B. Razavi, "Problem of timing mismatch in interleaved ADCs," Proceedings of the IEEE 2012 Custom Integrated Circuits Conference, San Jose, CA, USA, 2012, pp. 1-8, doi: 10.1109/CICC.2012.6330655. [[https://www.seas.ucla.edu/brweb/papers/Conferences/BRCICC12.pdf](https://www.seas.ucla.edu/brweb/papers/Conferences/BRCICC12.pdf)]
>
> —, "Design Considerations for Interleaved ADCs," in IEEE Journal of Solid-State Circuits, vol. 48, no. 8, pp. 1806-1817, Aug. 2013, doi: 10.1109/JSSC.2013.2258814 [[https://www.seas.ucla.edu/brweb/papers/Journals/BRAug13.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/BRAug13.pdf)]
>
> H. Wei, P. Zhang, B. D. Sahoo and B. Razavi, "An 8 Bit 4 GS/s 120 mW CMOS ADC," in IEEE Journal of Solid-State Circuits, vol. 49, no. 8, pp. 1751-1761, Aug. 2014, doi: 10.1109/JSSC.2014.2313571 [[https://www.seas.ucla.edu/brweb/papers/Journals/Hegong_JSSC14.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/Hegong_JSSC14.pdf)]
>
> M. Gu, Y. Tao, X. He, Y. Zhong, L. Jie and N. Sun, "A 1-GS/s 11-b Time-Interleaved SAR ADC With Robust, Fast, and Accurate Autocorrelation-Based Background Timing-Skew Calibration," in IEEE Journal of Solid-State Circuits, vol. 60, no. 2, pp. 421-431, Feb. 2025 [[https://sci-net.xyz/10.1109/JSSC.2024.3421363](https://sci-net.xyz/10.1109/JSSC.2024.3421363)]
>
> —, "Timing-Skew Calibration Techniques in Time-Interleaved ADCs," in IEEE Open Journal of the Solid-State Circuits Society, vol. 5, pp. 1-10, 2025, doi: 10.1109/OJSSCS.2024.3519486 [[https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10804623](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10804623)]


Assume the input is wide-sense stationary over the averaging interval, with

$$
R_x(\tau)=E[x(t)x(t+\tau)].
$$

After offset/gain equalization, the correlation between adjacent channel samples is approximately

$$
C_i=R_x(T_s+\tau_{i+1}-\tau_i)
\approx R_x(T_s)+R_x'(T_s)(\tau_{i+1}-\tau_i).
$$

For the last channel, use channel 0's sample from the **next** interleaving frame and set $\tau_M=\tau_0$. Equal nominal intervals should give equal correlations; deviations reveal relative skew when $R_x'(T_s)$ is observable.

### Hierarchical Calibration and Its Bandwidth Limit

A hierarchical scheme first aligns widely separated channels, then fills in the intermediate phases. Its detector can therefore depend on $R_x'(L T_s)$ with $L>1$, whose sign is harder to guarantee over a wide input band. In the power-of-two hierarchy discussed in [S3], the first step uses a lag of $M T_s/2$; its usual input-bandwidth guarantee is limited to $f_s/M$ [S1].

**Channel grouping and trim-code search are different choices.** Binary search over delay codes still needs a reliable, monotonic error indication; it does not remove a detector's input-bandwidth restriction.

![image-20260328225656118](adc-calib/image-20260328225656118.png)

### Adjacent-Channel Calibration

Gu et al. [S4] use adjacent-channel statistics to extract all channel skews without the long-lag first step. The first-order relationship can be written as

$$
\overline{C}=\frac{1}{M}\sum_{i=0}^{M-1}C_i\approx R_x(T_s),
\qquad
\sum_{i=0}^{m-1}(C_i-\overline{C})
\approx R_x'(T_s)(\tau_m-\tau_0).
$$

The sum telescopes, giving the skew of channel $m$ relative to channel 0. This illustrates why adjacent correlations can support simultaneous estimation and extend the applicable bandwidth toward $f_s/2$.

![image-20260330204902627](adc-calib/image-20260330204902627.png)

![image-20260330205119231](adc-calib/image-20260330205119231.png)

**Nyquist-band coverage is not input independence.** The ensemble model and finite per-channel averages can differ for coherent inputs. The review [S1] explicitly identifies a sinusoid at $f_s/M$ as a problematic case for [S4]. Low signal activity also reduces detector gain.

For a random-phase sinusoid of amplitude $A$,

$$
R_x(\tau)=\frac{A^2}{2}\cos(2\pi f_{\mathrm{in}}\tau),
\qquad
R_x'(T_s)=-\pi A^2 f_{\mathrm{in}}\sin(2\pi f_{\mathrm{in}}T_s).
$$

Thus the ideal adjacent-correlation detector loses first-order sensitivity at DC and at an exact Nyquist tone. A result measured near Nyquist does not establish convergence for every coherent pattern.

![image-20260324183003185](adc-calib/image-20260324183003185.png)

---

<span style="background-color:yellow">**Why the Wei–Razavi method has a bandwidth restriction**</span>

Using the correlation model discussed above, a detector comparing intervals $L+\Delta t$ and $L-\Delta t$ produces

$$
e=R_x(L+\Delta t)-R_x(L-\Delta t) \approx 2\Delta t\,R_x'(L)
$$

Therefore, **the sign of $e$ indicates the sign of skew only if the sign of $R_x'(L)$ is known**.

For a real WSS input with two-sided PSD $S_x(f)$ confined to $|f|\le B$,

$$
R_x'(L) =-4\pi\int_0^B fS_x(f)\sin(2\pi fL)\,df
$$

A sufficient condition for a negative slope, assuming nonzero signal energy inside the band, is

$$
\boxed{B<\frac{1}{2L}}
$$

Above that range, positive and negative contributions can cancel or reverse the slope.

In the hierarchical multichannel extension, the first calibration step uses $L=MT_s/2$, giving the familiar guarantee

$$
\boxed{B<\frac{f_s}{M}}
$$

The Gu's 2025 review explicitly identifies this limitation. It is a **detector-polarity guarantee**, rather than a claim that every higher-frequency input necessarily fails

<span style="background-color:yellow">**Gu: shorten the correlation lag to address the restriction**</span>

| Approach                                                     | What changes                                                 | Remaining limitation                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Adjacent-channel correlations — Gu et al., JSSC 2025 [S4]** | Uses only lag $T_s$, extending the correlation-slope bandwidth condition toward $f_s/2$ | Still depends on input statistics; certain coherent tones remain problematic |


The method measures all adjacent-channel correlations, uses their average to estimate the ideal adjacent correlation, and combines the deviations to recover each channel’s relative skew. It avoids the widely separated channel pairs in the first hierarchical step:

$$
\boxed{ L:\frac{MT_s}{2}\rightarrow T_s \quad\Longrightarrow\quad B_{\mathrm{guarantee}}:\frac{f_s}{M}\rightarrow\frac{f_s}{2} }
$$

However, the review still identifies a coherent sinusoid at $f_s/M$ as a failure case. Extending the bandwidth does not eliminate sampling-pattern dependence.



### MAD (Mean Absolute Difference) vs. Correlation

> J. Shin and H. Hedayati, Xilinx, “Circuit for and method of compensating for mismatch in a time-interleaved analog-to-digital converter,” [[https://patents.google.com/patent/WO2017184285A1/en](https://patents.google.com/patent/WO2017184285A1/en)]

Wei et al. [S3] compare the mean absolute differences on the two sides of a sample, avoiding general-purpose multipliers. To understand the relationship, define

$$
D(\tau)=E[|x(t+\tau)-x(t)|],\qquad
Q(\tau)=E[(x(t+\tau)-x(t))^2].
$$

For a real WSS signal, the squared-difference identity is exact:

$$
Q(\tau)=2[R_x(0)-R_x(\tau)].
$$

MAD does **not** equal the squared difference. Replacing the absolute value by a square in [S3] is an analytical surrogate. If the increment is zero-mean Gaussian, then $D(\tau)=\sqrt{2Q(\tau)/\pi}$, so the two metrics are monotonic functions of one another. WSS alone does not guarantee that relation for arbitrary input distributions.

![image-20260328212413965](adc-calib/image-20260328212413965.png)

<span style="color:blue">The **polarity** of $\operatorname{MAD}'(T_s)$ is **opposite** to that of $\operatorname{R}'(T_s)$</span>

![image-20261213133426633](adc-calib/image-20261213133426633.png)



---

> D. Turker Melek, "Clock Generation and Distribution for 56Gb/s, 112Gb/s and Beyond Serial Links," presented at the *IEEE International Solid-State Circuits Conference (ISSCC) Forum*, San Francisco, CA, USA, Feb. 2019.

![image-20261213134209871](adc-calib/image-20261213134209871.png)





### Papers to Read

Suggested first pass: **[S1] → [S2] → [S3] → [S4]** for statistical detection, then **[S8] → [S10] → [S11]** to compare reference-assisted approaches. Read **[S13] → [S6]** for digital correction. The remaining papers deepen particular branches.

<span id="skew-ref-1"></span>
**[S1] Overview.** M. Gu, Y. Tao, Y. Zhong, L. Jie, and N. Sun, “Timing-Skew Calibration Techniques in Time-Interleaved ADCs,” *IEEE Open Journal of the Solid-State Circuits Society*, vol. 5, pp. 1–10, 2025. [DOI / open-access paper](https://doi.org/10.1109/OJSSCS.2024.3519486). Read first for the taxonomy and input-dependence tradeoffs. Note that this review's author list differs from [S4].

<span id="skew-ref-2"></span>
**[S2] Fundamentals.** B. Razavi, “Problem of Timing Mismatch in Interleaved ADCs,” *IEEE CICC*, 2012. [Author PDF](https://www.seas.ucla.edu/brweb/papers/Conferences/BRCICC12.pdf). Read for the error model, sources of skew, and detection/correction alternatives.

<span id="skew-ref-3"></span>
**[S3] MAD detector and delay correction.** H. Wei, P. Zhang, B. D. Sahoo, and B. Razavi, “An 8 Bit 4 GS/s 120 mW CMOS ADC,” *IEEE JSSC*, vol. 49, no. 8, pp. 1751–1761, Aug. 2014. [DOI](https://doi.org/10.1109/JSSC.2014.2313571), [author PDF](https://www.seas.ucla.edu/brweb/papers/Journals/Hegong_JSSC14.pdf). The earlier CICC 2013 paper 16.3 is [here](https://www.seas.ucla.edu/brweb/papers/Conferences/HegongCICC13.pdf). Focus on the multiplier-free detector, channel hierarchy, and fine delay line.

<span id="skew-ref-4"></span>
**[S4] Adjacent-channel statistics.** M. Gu, Y. Tao, X. He, Y. Zhong, L. Jie, and N. Sun, “A 1-GS/s 11-b Time-Interleaved SAR ADC With Robust, Fast, and Accurate Autocorrelation-Based Background Timing-Skew Calibration,” *IEEE JSSC*, vol. 60, no. 2, pp. 421–431, Feb. 2025. [DOI](https://doi.org/10.1109/JSSC.2024.3421363). Compare its simultaneous extraction and bandwidth with [S3], and examine the remaining input restrictions.

<span id="skew-ref-5"></span>
**[S5] Digital mixing with auxiliary sampling.** C.-Y. Lin, Y.-H. Wei, and T.-C. Lee, “A 10-bit 2.6-GS/s Time-Interleaved SAR ADC With a Digital-Mixing Timing-Skew Calibration Technique,” *IEEE JSSC*, vol. 53, no. 5, pp. 1508–1517, May 2018. [DOI](https://doi.org/10.1109/JSSC.2018.2793535). Focus on the delta-sampling auxiliary ADCs and how skew magnitude is obtained.

<span id="skew-ref-6"></span>
**[S6] Fully digital mixing-based calibration.** M. Guo, J. Mao, S.-W. Sin, H. Wei, and R. P. Martins, “A 5 GS/s 29 mW Interleaved SAR ADC With 48.5 dB SNDR Using Digital-Mixing Background Timing-Skew Calibration for Direct Sampling Applications,” *IEEE Access*, vol. 8, pp. 138944–138954, 2020. [DOI / open-access paper](https://doi.org/10.1109/ACCESS.2020.3012699). Focus on the autocorrelation-derivative approximation and off-chip digital correction.

<span id="skew-ref-7"></span>
**[S7] Zero-crossing statistics.** C.-Y. Wang and J.-T. Wu, “A Background Timing-Skew Calibration Technique for Time-Interleaved Analog-to-Digital Converters,” *IEEE TCAS-II: Express Briefs*, vol. 53, no. 4, pp. 299–303, Apr. 2006. [DOI](https://doi.org/10.1109/TCSII.2005.861887), [institutional PDF](https://ir.lib.nycu.edu.tw/bitstream/11536/12403/1/000236891400012.pdf). Read for sampling-sequence randomization, crossing counts, and loop convergence.

<span id="skew-ref-8"></span>
**[S8] Reference-ADC correlation.** M. El-Chammas and B. Murmann, “A 12-GS/s 81-mW 5-bit Time-Interleaved Flash ADC With Background Timing Skew Calibration,” *IEEE JSSC*, vol. 46, no. 4, pp. 838–847, Apr. 2011. [DOI](https://doi.org/10.1109/JSSC.2011.2108125). Read together with B. Murmann and M. El-Chammas, “Background Calibration of Timing Skew in Time-Interleaved A/D Converters,” *SampTA*, 2011 ([author PDF](https://www.el-chammas.com/papers/sampTA2011.pdf)), which explains the coprime reference-clock schedule and correlation objective.

<span id="skew-ref-9"></span>
**[S9] Variance-based reference calibration.** J. Song, K. Ragab, X. Tang, and N. Sun, “A 10-b 800-MS/s Time-Interleaved SAR ADC With Fast Variance-Based Timing-Skew Calibration,” *IEEE JSSC*, vol. 52, no. 10, pp. 2563–2575, Oct. 2017. [DOI](https://doi.org/10.1109/JSSC.2017.2713523), [author page](https://sunlab.ee.tsinghua.edu.cn/zh/publication/jssc_201707_jeonggoo-song_7983356/). Focus on its single-comparator window detector and faster variance estimation; compare the objective with [S8].

<span id="skew-ref-10"></span>
**[S10] Analog derivative and LMS.** D. Stepanović and B. Nikolić, “A 2.8 GS/s 44.6 mW Time-Interleaved ADC Achieving 50.9 dB SNDR and 3 dB Effective Resolution Bandwidth of 1.5 GHz in 65 nm CMOS,” *IEEE JSSC*, vol. 48, no. 4, pp. 971–982, Apr. 2013. [DOI](https://doi.org/10.1109/JSSC.2013.2239005), [author PDF](https://people.eecs.berkeley.edu/~bora/Journals/2013/JSSC2013.pdf). Focus on the two calibration paths, derivative estimate, and timing-control loop.

<span id="skew-ref-11"></span>
**[S11] Background reference injection.** Y. Tao, M. Gu, B. Chi, Y. Zhong, L. Jie, and N. Sun, “22.4 A 4.8GS/s 7-ENoB Time-Interleaved SAR ADC with Dither-Based Background Timing-Skew Calibration and Bit-Distribution-Based Background Ping-Pong Comparator Offset Calibration,” *IEEE ISSCC*, pp. 394–396, 2024. [DOI](https://doi.org/10.1109/ISSCC49657.2024.10454299). Focus on reference modulation, injection location, and cancellation of the injected component.

<span id="skew-ref-12"></span>
**[S12] Global dither injection.** Y. Cao, M. Zhang, Y. Zhu, R. P. Martins, and C.-H. Chan, “A 12-GS/s 12-b 4× Time-Interleaved ADC Using Input-Independent Timing Skew Calibration With Global Dither Injection and Linearized Input Buffer,” *IEEE JSSC*, vol. 59, no. 12, pp. 4211–4224, Dec. 2024. [DOI](https://doi.org/10.1109/JSSC.2024.3482567). Read for the difference between local and global injection and the timing errors each can observe.

<span id="skew-ref-13"></span>
**[S13] All-digital estimation and correction.** S. Chen, L. Wang, H. Zhang, R. Murugesu, D. Dunwell, and A. Chan Carusone, “All-Digital Calibration of Timing Mismatch Error in Time-Interleaved Analog-to-Digital Converters,” *IEEE Transactions on VLSI Systems*, vol. 25, no. 9, pp. 2552–2560, Sept. 2017. [DOI](https://doi.org/10.1109/TVLSI.2017.2703141), [author PDF](https://www.eecg.utoronto.ca/~tcc/Chen_TVLSI17.pdf), [slides](https://www.eecg.utoronto.ca/~tcc/Wang_ISCAS_SLIDES_2018.pdf). Focus on difference-based estimation, derivative-filter correction, and residual SNDR limits.

<span id="skew-ref-14"></span>
**[S14] Early adaptive digital calibration.** S. M. Jamal, D. Fu, N. C.-J. Chang, P. J. Hurst, and S. H. Lewis, “A 10-b 120-Msample/s Time-Interleaved Analog-to-Digital Converter With Digital Background Calibration,” *IEEE JSSC*, vol. 37, no. 12, pp. 1618–1627, Dec. 2002. [DOI](https://doi.org/10.1109/JSSC.2002.804327). Read for correlation-driven adaptive correction of gain and sample-time errors.









## Testing

> Kent H. Lundberg "Analog-to-Digital Converter Testing"  [[https://www.mit.edu/~klund/A2Dtesting.pdf](https://www.mit.edu/~klund/A2Dtesting.pdf)]
>
> Tai-Haur Kuo, Da-Huei Lee "Analog IC Design: ADC Measurement" [[http://msic.ee.ncku.edu.tw/course/aic/202309/ch13%20(20230111).pdf](http://msic.ee.ncku.edu.tw/course/aic/202309/ch13%20(20230111).pdf)] [[http://msic.ee.ncku.edu.tw/course/aic/aic.html](http://msic.ee.ncku.edu.tw/course/aic/aic.html)]
>
> ESE 6680: Mixed Signal Design and Modeling "Lec 20: April 10, 2023 Data Converter Testing" [[https://www.seas.upenn.edu/~ese6680/spring2023/handouts/lec20.pdf](https://www.seas.upenn.edu/~ese6680/spring2023/handouts/lec20.pdf)]
>
> Degang Chen. "Distortion Analysis" [[https://class.ece.iastate.edu/djchen/ee435/2017/Lecture25.pdf](https://class.ece.iastate.edu/djchen/ee435/2017/Lecture25.pdf)]

*TODO* &#128197;



## ADCToolbox

> L. Jie and Z. Zhang. ADCToolbox [[https://github.com/Arcadia-1/ADCToolbox](https://github.com/Arcadia-1/ADCToolbox)]



***SNR vs NSD*** — full-scale noise spread over the Nyquist band

![image-20260530172252150](adc-calib/image-20260530172252150.png)

```python
## https://github.com/Arcadia-1/ADCToolbox/blob/main/python/src/adctoolbox/examples/02_spectrum/exp_s01_analyze_spectrum_simplest.py

import numpy as np
import matplotlib.pyplot as plt
from adctoolbox import analyze_spectrum, amplitudes_to_snr, snr_to_nsd

N_fft = 2**13
Fs = 100e6
Fin = 123/N_fft * Fs  # Coherent frequency
t = np.arange(N_fft) / Fs
A = 0.5
noise_rms = 10e-6
signal = 0.5 * np.sin(2*np.pi*Fin*t) + np.random.randn(N_fft) * noise_rms

# --- My own manual cross-check (not in exp_s01_analyze_spectrum_simplest.py) ---
# Hand-derived from first principles to sanity-check the amplitudes_to_snr /
# snr_to_nsd helpers below:
#   SNR = 10*log10( signal_power / noise_power ) = 10*log10( (A^2/2) / noise_rms^2 )
#   NSD = -SNR - 10*log10(Fs/2)  (full-scale noise spread over the Nyquist band)
snr_theroretical = 10*np.log10(A**2/2/noise_rms**2)
print(f"Theoretical SNR: {snr_theroretical:.2f} dB")
nsd_theoretical = -snr_theroretical - 10*np.log10(Fs/2)
print(f"Theoretical NSD: {nsd_theoretical:.2f} dBFS/Hz")
# --- end of my addition ---

snr_ref = amplitudes_to_snr(sig_amplitude=A, noise_amplitude=noise_rms)
nsd_ref = snr_to_nsd(snr_ref, fs=Fs, osr=1)

result = analyze_spectrum(signal, fs=Fs)

print(f"\n[setting] Noise RMS=[{noise_rms*1e6:.2f} uVrms], Theoretical SNR=[{snr_ref:.2f} dB], Theoretical NSD=[{nsd_ref:.2f} dBFS/Hz]")
print(f"[results] ENoB=[{result['enob']:.2f} b], SNDR=[{result['sndr_dbc']:.2f} dB], SFDR=[{result['sfdr_dbc']:.2f} dB], SNR=[{result['snr_dbc']:.2f} dB], NSD=[{result['nsd_dbfs_hz']:.2f} dBFS/Hz]\n")

plt.show()

# Theoretical SNR: 90.97 dB
# Theoretical NSD: -167.96 dBFS/Hz

# [setting] Noise RMS=[10.00 uVrms], Theoretical SNR=[90.97 dB], Theoretical NSD=[-167.96 dBFS/Hz]
# [results] ENoB=[14.82 b], SNDR=[90.99 dB], SFDR=[116.37 dB], SNR=[91.25 dB], NSD=[-168.24 dBFS/Hz]
```





## reference

Aaron Buchwald, ISSCC2010 T1: "Specifying & Testing ADCs"

Ahmed M. A. Ali. ISSCC2021 T5: Calibration Techniques in ADCs

Boris Murmann, ISSCC2022 SC1: Introduction to ADCs/DACs: Metrics, Topologies, Trade Space, and Applications

—， ISSCC2012 SC3: Introduction to ADCs/DACs: Metrics, Topologies, Trade Space, and Applications

—， A/D Converter Figures of Merit and Performance Trends

Youngcheol Chae, Yonsei University, ISSCC 2023 *F5.2 Design Techniques for Energy Efficient Analog-to-Digital Converters*
