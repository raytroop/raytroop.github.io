---
title: Digital Equalization & Clock Data Recovery
date: 2025-05-16 11:07:31
tags:
categories:
- link
mathjax: true
---

## Equalization Types

> 32 to 56 Gbps Serial Link Analysis and Optimization Methods for Pathological Channels [[https://docs.keysight.com/eesofapps/files/678068240/678068273/1/1629077956000/tutorial-32-to-56-gbps-serial-link-analysis-optimization-methods-pathological-channels.pdf](https://docs.keysight.com/eesofapps/files/678068240/678068273/1/1629077956000/tutorial-32-to-56-gbps-serial-link-analysis-optimization-methods-pathological-channels.pdf)]

![image-20250930160758085](eq-cdr/image-20250930160758085.png)

![Classification of equalization algorithms](eq-cdr/figure-equalization-classification.png)

> Qasim Chaudhari. *A Classification of Equalization Techniques* [[https://wirelesspi.com/a-classification-of-equalization-techniques/](https://wirelesspi.com/a-classification-of-equalization-techniques/)]

![image-20260313234954626](eq-cdr/image-20260313234954626.png)



### CTLE vs. FFE

> Keysight **Signal Integrity Educational Posts** [[Post 5: Root Cause of Eye Closure](https://docs.keysight.com/eesofapps/post-5-root-cause-of-eye-closure-678068340.html)], [[Post 6: Eye-opening Experience with CTLE](https://docs.keysight.com/eesofapps/post-6-eye-opening-experience-with-ctle-678068358.html)], [[Post 7: Eye-opening Experience with FFE](https://docs.keysight.com/eesofapps/post-7-eye-opening-experience-with-ffe-678068383.html)]

***in the time domain***

- CTLE provide only limited improvement in the pre-cursor ISI, because of the continuous-time, analog nature of CTLE
- FFE to reduce ISI in both the pre-cursor and post-cursor, because of operating digitally in discrete-time

![image-20260227230449898](eq-cdr/image-20260227230449898.png)

***in the frequency domain***

- CTLE focuses on boosting frequency content at the ***Nyquist frequency***
- FFE algorithm is selecting taps that effectively amplify the ***odd harmonics of the Nyquist frequency***

![image-20260227224843054](eq-cdr/image-20260227224843054.png)

> In the case of FFE, because of the nature of finite impulse response filter, we would expect amplification and attenuation of different harmonics of Nyquist Frequency

---

Until 6.5 dB of CTLE DC attenuation, the spread of the single pulse is *positive* and reaches almost *zero* at 6.5 dB. As the DC attenuation increases to more than 6.5 dB, the single pulse spectrum is restored too much, resulting in a *negative dip* at the end of the pulse

![image-20260228001551838](eq-cdr/image-20260228001551838.png)

> the maximum eye opening **does not** happen at maximum DC attenuation at 9 dB

![image-20260228001734379](eq-cdr/image-20260228001734379.png)

---



![image-20261022003832348](eq-cdr/image-20261022003832348.png)

### DFE

> Keysight **Signal Integrity Educational Posts** [[Post 8: Eye-opening Experience with DFE](https://docs.keysight.com/eesofapps/post-8-eye-opening-experience-with-dfe-678068404.html)]

There are *kinks* in the eye diagram, the signature of an opened DFE eye is different than other equalizations

DFE algorithm is reducing ISI based on the *detected data (symbol)*

![image-20260228004513829](eq-cdr/image-20260228004513829.png)

![image-20260228005857811](eq-cdr/image-20260228005857811.png)

Since DFE assumes that past symbol decisions are *correct*. Incorrect decisions from the symbol detector corrupt the filtering of the feedback loop. As a result, the inclusion of the feedforward filter on the front end is crucial in minimizing the probability of error

![image-20260427201750201](eq-cdr/image-20260427201750201.png)

- because symbol detection is nonlinear, decision feedback equalization is also *nonlinear*
- because of the nonlinearity of the DFE response, it must be modeled in the *time domain*  

---

![image-20261022003913594](eq-cdr/image-20261022003913594.png)

### FFE vs. DFE

**FFE:** convolution with input waveform/symbols. Linear.

**DFE:** convolution with past detected symbols. Recursive and nonlinear because of the slicer.

That is why DFE is not a simple LTI convolution system from input to output.

```
received sample r[n] ──┬── subtract ──> slicer ──> detected symbol a_hat[n]
                       ▲                    │
                       │                    │
                       └── DFE filter <─────┘
                          past decisions
```



## FIR Coefficient Selection

> Jose E. Schutt-Aine, Spring 2024 ECE 546 Lecture - 27 Equalization [[http://emlab.uiuc.edu/ece546/Lect_27.pdf](http://emlab.uiuc.edu/ece546/Lect_27.pdf)]
>
> Sam Palermo. Lecture 7 - Equalization Intro & TX FIR EQ [[https://people.engr.tamu.edu/spalermo/ecen689/lecture7_ee720_eq_intro_txeq.pdf](https://people.engr.tamu.edu/spalermo/ecen689/lecture7_ee720_eq_intro_txeq.pdf)]
>
> Kevin Zheng, Boris Murmann, Hongtao Zhang, and Geoff Zhang. Feedforward Equalizer Location Study for High-Speed Serial Systems [[https://www.signalintegrityjournal.com/articles/1228-feedforward-equalizer-location-study-for-high-speed-serial-systems](https://www.signalintegrityjournal.com/articles/1228-feedforward-equalizer-location-study-for-high-speed-serial-systems)]
>
> —, "System-Driven Circuit Design for ADC-Based Wireline Data Links", Ph.D. Dissertation,
>Stanford University, 2018 [[https://purl.stanford.edu/hw458fp0168](https://purl.stanford.edu/hw458fp0168)]
> 
> Hanumolu, P. K., Wei, G. Y., & Moon, Y. K. (2005). Equalizers for high-speed serial links. *International Journal of High Speed Electronics and Systems* [[https://people.engr.tamu.edu/spalermo/ecen689/hslink_eq_overview_hanumolu_jhses05.pdf](https://people.engr.tamu.edu/spalermo/ecen689/hslink_eq_overview_hanumolu_jhses05.pdf)]
>

![image-20250928235645823](eq-cdr/image-20250928235645823.png)

![image-20260314000824959](eq-cdr/image-20260314000824959.png)



### with MMSE

> Lecture 7: Equalization Introduction & TX FIR Eq [[https://people.engr.tamu.edu/spalermo/ecen689/lecture7_ee720_eq_intro_txeq.pdf](https://people.engr.tamu.edu/spalermo/ecen689/lecture7_ee720_eq_intro_txeq.pdf)]

![image-20251102114741833](eq-cdr/image-20251102114741833.png)

> **Toeplitz matrix**: transforms discrete convolution into $y=Ax$, where $x$ is a flattened input vector 

![tx-ffe-coef-conv.drawio](eq-cdr/tx-ffe-coef-conv.drawio.svg)

---

***Lone-Pulse Equalization***

![image-20251102133644396](eq-cdr/image-20251102133644396.png)

![tx-ffe-coef-sel.drawio](eq-cdr/tx-ffe-coef-sel.drawio.svg)

$$\begin{align}
E^TE &=(W^T H^T - Y_{des}^T)(HW-Y_{des})=W^TH^THW+Y_{des}^TY_{des}-W^TH^TY_{des}-Y_{des}^THW \\
&=W^TH^THW+Y_{des}^TY_{des}-2Y_{des}^THW
\end{align}$$
![image-20260116224051584](eq-cdr/image-20260116224051584.png)

```matlab
h=[0.004, 0.0010, 0.0023, 0.0052, 0.0812, 0.3437, 0.1775, 0.0917, 0.0526,...
    0.0360, 0.0224, 0.0162, 0.0152, 0.0097, 0.0090, 0.0067];
k = length(h);
n = 3;
l = 1;
m2 = 5;
m1 = 1;

H = zeros([k+n+l-2, n+l-1]);
H(1:end-2,1) = h;
H(2:end-1,2) = h;
H(3:end,3) = h;

Ydes = zeros([k+n+l-2, 1]);
Ydes(m1+m2+1,1) = 1;

HT = transpose(H);

Wls = inv(HT*H)*HT*Ydes;

% Wls =
% 
%    -0.8177
%     3.7239
%    -1.7181

Wlsnorm = Wls/sum(norm(Wls,1));

% Wlsnorm =
% 
%    -0.1306
%     0.5949
%    -0.2745
```

---

![image-20251102154213244](eq-cdr/image-20251102154213244.png)

![image-20251102154455603](eq-cdr/image-20251102154455603.png)

```matlab
fcsvf = readtable("hsample_pre10post20.csv");
h= fcsvf.hsample_Design_Point_1_Y;
k = length(h);
n = 8;
l = 1;
m2 = 10;  % channel pre-cursor sample#
m1 = 1;

H = zeros([k+n+l-2, n+l-1]);
for i =1:n
    H(i:i+k-1,i) = h;
end

Ydes = zeros([k+n+l-2, 1]);
Ydes(m1+m2+1,1) = 1;

HT = transpose(H);
Wls = inv(HT*H)*HT*Ydes;


Wlsnorm = Wls/sum(norm(Wls,1));
% Wlsnorm =
% 
%    -0.0926
%     0.6383
%    -0.2691
```



### with ZFS

> ***Zero Forcing Solution (ZFS)***

![image-20260208123317710](eq-cdr/image-20260208123317710.png)

![image-20260208123432755](eq-cdr/image-20260208123432755.png)

|                      | $k=-\text{npre}$   | $k=0$; $y_\text{target}=1$ | $k=\text{npost}$   |
| -------------------- | ------------------ | -------------------------- | ------------------ |
| $c_{-\text{npre}}$   | $x_0$              |                            | 0                  |
| $c_{-\text{npre}+1}$ | $x_{-1}$           |                            | 0                  |
| ...                  | ...                | ...                        | ...                |
| $c_0$                | $x_{-\text{npre}}$ | $x_0$                      | $x_{\text{npost}}$ |
| ...                  | ...                | ...                        | ...                |
| $c_{\text{npost}-1}$ | $0$                |                            | $x_1$              |
| $c_{\text{npost}}$   | $0$                |                            | $x_0$              |





----

![image-20260208122312410](eq-cdr/image-20260208122312410.png)



---

The number of **channel samples** may **exceed** the number of **equalizer taps** to accurately compute the optimal tap coefficients

![image-20260228011345326](eq-cdr/image-20260228011345326.png)

![image-20260228014012124](eq-cdr/image-20260228014012124.png)

```matlab
ht = [0.3, 1.0, -0.2, 0.1, 0.0, 0.0];
ytarget = [0;1;0];

x1 = [[1.0 0.3 0.0];
    [-0.2 1.0 0.3];
    [0.1 -0.2 1.0]];  % better

x2 = [[1.0 0.3 0.0];
    [-0.2 1.0 0.3];
    [0.0 -0.2 1.0]];

p1 = inv(x1)*ytarget; % -0.2657    0.8857    0.2037
p2 = inv(x2)*ytarget; % -0.2679    0.8929    0.1786

ht_p1 = conv(ht, p1); % p1 better -> x1
ht_p2 = conv(ht, p2);

% ht_p1 =
%
%    -0.0797         0    1.0000         0    0.0478    0.0204         0         0
%
% ht_p2 =
%
%    -0.0804    0.0000    1.0000   -0.0268    0.0536    0.0179         0         0

subplot(3,1,1)
stem(ht, 'LineWidth', 2); grid on; xlim([0,10])
subplot(3,1,2)
stem(p1, 'LineWidth', 2); hold on; stem(p2, 'LineWidth', 2);
grid on; legend(["p1" "p2"]); xlim([0,10])
subplot(3,1,3)
stem(ht_p1, 'LineWidth', 2); hold on; stem(ht_p2, 'LineWidth', 2)
grid on; legend(["h\_p1" "h\_p2"]); xlim([0,10])
```



![image-20260314001938792](eq-cdr/image-20260314001938792.png)

```matlab
h = [0.01 -0.02 0.05 -0.1 0.2 1 0.15 -0.15 0.05 -0.02 0.005];
[val, idx] = max(h);

htc = h(idx-2:idx+2)';

H1 = [1 0.2 -0.1 0.05 -0.02;
    0.15 1 0.2 -0.1 0.05;
    -0.15 0.15 1 0.2 -0.1;
    0.05 -0.15 0.15 1 0.2;
    -0.02 0.05 -0.15 0.15 1];  % better

H2 = [1 0.2 -0.1 0 0;
    0.15 1 0.2 -0.1 0;
    -0.15 0.15 1 0.2 -0.1;
    0 -0.15 0.15 1 0.2;
    0 0 -0.15 0.15 1];


ytgt = zeros(5,1);
ytgt(3) = 1;

heq1 = inv(H1)*ytgt;
heq2 = inv(H2)*ytgt;
```

![image-20260314005217946](eq-cdr/image-20260314005217946.png)





##  ZFS vs MMSE

> ***m**inimum **m**ean **s**quared **e**rror (**MMSE**)*

There are three major ***MMSE***-based algorithms: 

- least mean square (***LMS***),
- normalized least mean square (**NLMS**)
- recursive least square (**RLS**)

![image-20260302001712288](eq-cdr/image-20260302001712288.png)



![image-20260226230127894](eq-cdr/image-20260226230127894.png)

- ZFS eliminates the ISI only at the sampling points that correspond to the equalizer taps. The equalized pulse shows ISI in the intervals between the sample points and at sample points outside the equalizer
- The Minimum Mean-Square Error Linear Equalizer (MMSE-LE) *balances **ISI reduction** and **noise enhancement***. The MMSE-LE always performs as well as, or better than, the ZFE




## LMS (Least-Mean-Square)

![image-20260227221735879](eq-cdr/image-20260227221735879.png)

![image-20260227222430321](eq-cdr/image-20260227222430321.png)

---

> Qasim Chaudhari. Least Mean Square (LMS) Equalizer – A Tutorial [[https://wirelesspi.com/least-mean-square-lms-equalizer-a-tutorial/](https://wirelesspi.com/least-mean-square-lms-equalizer-a-tutorial/)]

![image-20260302002909317](eq-cdr/image-20260302002909317.png)

> CC Chen, **Why Background EQ Adaptation?** [[https://youtu.be/l46OesuNfp4](https://youtu.be/l46OesuNfp4)]
>
> ![image-20260302003217588](eq-cdr/image-20260302003217588.png)



### TX with SS-LMS

> V. Stojanovic et al., "Autonomous dual-mode (PAM2/4) serial link transceiver with adaptive equalization and data recovery," IEEE Journal of Solid-State Circuits, vol. 40, no. 4, pp. 1012–1026, Apr. 2005 [[https://sci-hub.ru/10.1109/JSSC.2004.842863](https://sci-hub.ru/10.1109/JSSC.2004.842863)]
>
> —, "Channel-Limited High-Speed Links: Modeling, Analysis and Design," PhD. Thesis, Stanford University, Sep. 2004. [[pdf](https://vlsiweb.stanford.edu/people/alum/pdf/0409_Stojanovic_Link_Opt.pdf)]
>
> —, US7423454B2. *High speed signaling system with adaptive transmit pre-emphasis* [[pdf](https://patentimages.storage.googleapis.com/78/37/fb/bb72b025139a5f/US7423454.pdf)]

![image-20260303003640574](eq-cdr/image-20260303003640574.png)

![image-20260303004118430](eq-cdr/image-20260303004118430.png)

Assuming a **positive linear gain** from $V_{\mathrm{TX}}$ to $y_n$, the gradient sign reduces to

$$
\operatorname{Sign}\left(\frac{\partial y_n}{\partial w_n^k}\right) =\operatorname{Sign}(d_{n-k})
$$


---

> J. T. Stonick, Gu-Yeon Wei, J. L. Sonntag and D. K. Weinlader, "An adaptive PAM-4 5-Gb/s backplane transceiver in 0.25-μm CMOS," in IEEE Journal of Solid-State Circuits, vol. 38, no. 3, pp. 436-443, March 2003, [[https://sci-hub.st/10.1109/JSSC.2002.808282](https://sci-hub.st/10.1109/JSSC.2002.808282)]

![image-20260316231021263](eq-cdr/image-20260316231021263.png)



###  RX with SS-LMS


> E. -H. Chen et al., "Near-Optimal Equalizer and Timing Adaptation for I/O Links Using a BER-Based Metric," in IEEE Journal of Solid-State Circuits, vol. 43, no. 9, pp. 2144-2156, Sept. 2008 [[https://sci-hub.ru/10.1109/JSSC.2008.2001871](https://sci-hub.ru/10.1109/JSSC.2008.2001871)]
>
> Sam Palermo. ECEN720: High-Speed Links Circuits and Systems [[Lecture 7 - Equalization Intro & TX FIR EQ](https://people.engr.tamu.edu/spalermo/ecen689/lecture7_ee720_eq_intro_txeq.pdf)], [[Lecture 8 - RX FIR, CTLE, DFE, & Adaptive Eq.](https://people.engr.tamu.edu/spalermo/ecen689/lecture8_ee720_rx_adaptive_eq.pdf)]

![image-20260313002613321](eq-cdr/image-20260313002613321.png)



### DLev adaptation

a.k.a <span style="background-color:yellow">**Desired Symbol Level, Desired Signal Level**</span>

![image-20260313001119286](eq-cdr/image-20260313001119286.png)

with $\textcolor{blue}{e_n = dLev_n-y_n}$

$$
dLev_{n+1} = dLev_n - \frac{\Delta_{dLev}}{2}\left(\frac{\partial e_n^2}{\partial dLev_n}\right) = dLev_n - \Delta _{dLev} e_n\left(\frac{\partial (dLev_n-y_n)}{\partial dLev_n}\right) = \color{red} dLev_n - \Delta _{dLev} e_n
$$


---

> Jinhyung Lee, Design of High-Speed Receiver for Video Interface with Adaptive Equalization; Phd thesis, August 2019. [[thesis link](http://dcollection.snu.ac.kr/common/orgView/000000157003)]

![image-20260312235927742](eq-cdr/image-20260312235927742.png)

where $\textcolor{gray}{e[n] = r[n] - Dlev_n\cdot \text{x}[n]}$

---

> Kwangho Lee, Design of Receiver with Offset Cancellation of Adaptive Equalizer and Multi-Level Baud-Rate Phase Detector; Phd thesis, August 2021.[[pdf](https://s-space.snu.ac.kr/bitstream/10371/177584/1/000000167211.pdf)]

![image-20260312221305468](eq-cdr/image-20260312221305468.png)

where $\textcolor{gray}{e[n] = d[n] - Dlev_n\cdot \text{x}[n]}$

![image-20260312215652390](eq-cdr/image-20260312215652390.png)





## Bang-Bang TED

> Kwangho Lee, "Design of Receiver with Offset Cancellation of Adaptive Equalizer and Multi-Level Baud-Rate Phase Detector" [[https://s-space.snu.ac.kr/bitstream/10371/177584/1/000000167211.pdf](https://s-space.snu.ac.kr/bitstream/10371/177584/1/000000167211.pdf)]
>
> Shahramian, Shayan, "Adaptive Decision Feedback Equalization With Continuous-time Infinite Impulse Response Filters" [[https://tspace.library.utoronto.ca/bitstream/1807/77861/3/Shahramian_Shayan_201606_PhD_thesis.pdf](https://tspace.library.utoronto.ca/bitstream/1807/77861/3/Shahramian_Shayan_201606_PhD_thesis.pdf)]
>
> MENIN, DAVIDE, "Modelling and Design of High-Speed Wireline Transceivers with Fully-Adaptive Equalization" [[https://air.uniud.it/retrieve/e27ce0ca-15f7-055e-e053-6605fe0a7873/Modelling%20and%20Design%20of%20High-Speed%20Wireline%20Transceivers%20with%20Fully-Adaptive%20Equalization.pdf](https://air.uniud.it/retrieve/e27ce0ca-15f7-055e-e053-6605fe0a7873/Modelling%20and%20Design%20of%20High-Speed%20Wireline%20Transceivers%20with%20Fully-Adaptive%20Equalization.pdf)]

A.k.a. <span style="background-color:yellow">**Alexander PD**</span> or <span style="background-color:yellow">**!!PD**</span>

By definition the **edge sample** will be **zero** at a **zero crossing**, given $a_na_{n+1}=-1$

![image-20260315161503187](eq-cdr/image-20260315161503187.png)

![image-20260315161701385](eq-cdr/image-20260315161701385.png)

By *proper equalization* choice, the pulse response may *approximate even symmetry*

![image-20260315162345071](eq-cdr/image-20260315162345071.png)
$$
f(t) = g(t+T/2) - g(t-T/2)
$$


```python
# https://share.google/aimode/l0gnYPTxlyUa7WUed

import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(-1.5, 1.5, 1000)

# Pulse Response and its continuous derivative
p = np.exp(-4 * t ** 2)
p_prime = -8 * t * np.exp(-4 * t ** 2)

# Discrete Approximation (Finite Difference over T=1 UI)
T = 1
discrete_approx = (np.exp(-4 * (t + T / 2) ** 2) - np.exp(-4 * (t - T / 2) ** 2)) / T

# Alexander Bang-Bang Output
g_tau = np.sign(discrete_approx)

plt.figure(figsize=(10, 6))
plt.plot(t, p, label="Pulse Response", color='k', alpha=0.8)
plt.plot(t, p_prime, label="Continuous Derivative $P'(t)$", color='red', alpha=0.6)
plt.plot(t, discrete_approx, label="Discrete Finite Difference Approx", color='blue', ls='--')
plt.step(t, g_tau, where='mid', color='green', lw=1, label="Alexander PD Timing Function", alpha=0.6)
plt.axhline(0, color='black', lw=1)
plt.axvline(0, color='gray', ls=':', lw=1, label='Lock Point')
plt.title('Discrete Approximation of Pulse Derivative (Page 42)')
plt.xlabel('Phase Error (UI)')
plt.ylabel('Amplitude')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

![image-20260315162737717](eq-cdr/image-20260315162737717.png)

Alexander (Bang-Bang) PD **does not typically lock at the maximum pulse value** when the pulse is asymmetric. 

For an **asymmetric pulse** (like one with a slow trailing edge caused by ISI), this **lock point** shifts toward the slower-decaying side of the pulse.

![image-20260315201620989](eq-cdr/image-20260315201620989.png)

```python
# https://share.google/aimode/l0gnYPTxlyUa7WUed

import numpy as np
import matplotlib.pyplot as plt


t = np.linspace(-1, 1.5, 1000)
T = 1  # Sampling width

# Asymmetric Pulse: Fast rise, slow tail
p = 0.8 * np.exp(-15 * (t + 0.1) ** 2) + 0.4 * np.exp(-1.5 * (t - 0.4) ** 2)

# Calculate Slope Approximation (Alexander PD Function)
p_plus = np.interp(t + T / 2, t, p)
p_minus = np.interp(t - T / 2, t, p)
slope = (p_plus - p_minus) / T

# Find Critical Points
t_peak = t[np.argmax(p)]
t_lock = t[np.argmin(np.abs(slope))]

plt.figure(figsize=(10, 5))
plt.plot(t, p, label="Asymmetric Pulse", lw=2)
plt.plot(t, slope, label="Discrete Finite Difference Approx", color='blue', ls='--')
plt.axvline(t_peak, color='red', ls='--', label=f'True Peak: {t_peak:.2f} UI')
plt.axvline(t_lock, color='green', ls='-', label=f'PD Lock Point: {t_lock:.2f} UI')
plt.title("Sampling Error in Alexander PD due to Pulse Asymmetry")
plt.legend(); plt.grid(True, alpha=0.3)
plt.show()
```

---

> Oh, Kyung Suk, and Xingchao Yuan. *High Speed Signaling Jitter Modeling, Analysis, and Budgeting*. Pearson Education, 2012

![image-20260404103850471](eq-cdr/image-20260404103850471.png)



---

<span style="color:white; background-color:black">**BB TED equation in ADC-based RX**</span>

assuming output **1 is early**, **-1 is late**

```systemverilog
ted = slc[i] ? slc[i-1] - slc[i+1] : slc[i+1] - slc[i-1]
```

| slc[i-1] | slc[i] | slc[i+1] | ted  |       |
| -------- | ------ | -------- | ---- | ----- |
| 0        | 0      | 0        | 0    |       |
| 0        | 0      | 1        | 1    | early |
| 0        | 1      | 0        | 0    |       |
| 0        | 1      | 1        | -1   | late  |
| 1        | 0      | 0        | -1   | late  |
| 1        | 0      | 1        | 0    |       |
| 1        | 1      | 0        | 1    | early |
| 1        | 1      | 1        | 0    |       |






## Mueller-Muller TED

> Faisal A. Musa. "HIGH-SPEED BAUD-RATE CLOCK RECOVERY" [[https://www.eecg.utoronto.ca/~tcc/thesis-musa-final.pdf](https://www.eecg.utoronto.ca/~tcc/thesis-musa-final.pdf)]
>
> —."CLOCK RECOVERY IN HIGH-SPEED MULTILEVEL SERIAL LINKS" [[https://www.eecg.utoronto.ca/~tcc/faisal_iscas03.pdf](https://www.eecg.utoronto.ca/~tcc/faisal_iscas03.pdf)]
>
> K. Yadav, P. -H. Hsieh and A. C. Carusone, "Loop Dynamics Analysis of PAM-4 Mueller–Muller Clock and Data Recovery System," in *IEEE Open Journal of Circuits and Systems*, vol. 3, pp. 216-227, 2022 [[https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9910561](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9910561)]
>
> Jaeduk Han, "Design and Automatic Generation of 60Gb/s Wireline Transceivers" [[https://www2.eecs.berkeley.edu/Pubs/TechRpts/2019/EECS-2019-143.pdf](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2019/EECS-2019-143.pdf)]
>
> S. Kim, K. K. Tokgoz and G. Kim, "Modeling and Simulation of Mueller-Muller Clock Data Recovery System for PAM-4 Wireline Transceivers," *2025 IEEE/IEIE International Conference on Consumer Electronics-Asia (ICCE-Asia)*, Busan, Korea, Republic of, 2025, pp. 1-3 [[https://sci-net.xyz/10.1109/ICCE-Asia67487.2025.11263607](https://sci-net.xyz/10.1109/ICCE-Asia67487.2025.11263607)]

![image-20260316001106973](eq-cdr/image-20260316001106973.png)


<span style="color:blue">In digital implementations, when the analog samples $X_k$ are unavailable, the sampled error $E_k$ is used instead, with its sign serving as the timing error indicator</span>


<span style="color:blue">Under the **uncorrelated sequence assumption**, the **sampled received data** serves as a substitute for the **sampled error**</span>

![image-20260316001435496](eq-cdr/image-20260316001435496.png)


$e_k=y_k-d_k h(\tau)$ is *Signed Error*

---

***Mueller-Muller type A timing function***

![image-20260316000555457](eq-cdr/image-20260316000555457.png)


$$
\eta_n = s_n - g(0)
$$


***Mueller-Muller type B timing function***

![image-20260316000723470](eq-cdr/image-20260316000723470.png) 

![image-20260316000303776](eq-cdr/image-20260316000303776.png)

```python
# https://share.google/aimode/ajIRVJNOatjPnY2zp

import numpy as np
import matplotlib.pyplot as plt

# 1. Asymmetric Pulse Modeling
t_cont = np.linspace(-3, 8, 2000)
h_cont = np.where(t_cont >= -0.8, (t_cont + 0.8) * np.exp(-0.6 * (t_cont + 0.8)), 0)
h_cont /= np.max(h_cont)

def get_h(phase):
    return np.interp(phase, t_cont, h_cont)

# 2. Timing Error Calculations
phases = np.linspace(-0.5, 3.5, 1000)
tef_a = np.array([get_h(ts + 1) - get_h(ts - 1) for ts in phases])
tef_b = np.array([get_h(ts - 1) for ts in phases])

# 3. Robust Lock Logic
t_lock_a = phases[np.argmin(np.abs(tef_a))]

# Type B: Finding the LAST minimal error before h(-1) rises
indices_b = np.where(np.abs(tef_b) == np.min(np.abs(tef_b)))[0]
t_lock_b = phases[indices_b][-1]

# 4. Plotting Results
plt.figure(figsize=(10, 6))
plt.plot(t_cont, h_cont, 'k-', lw=2, label='Pulse Response $h(t)$')
plt.axvline(t_lock_a, color='red', linestyle='--', label=f'Type A Lock: {t_lock_a:.2f}T')
plt.axvline(t_lock_b, color='green', linestyle='--', label=f'Type B Lock: {t_lock_b:.2f}T')
plt.plot(t_lock_b - 1, get_h(t_lock_b - 1), 'go', label='Type B: $h_{-1}=0$')
plt.title('Baud Rate Lock: Type A (Symmetry) vs. Type B (Last-Zero Precursor)')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

---

![image-20240812222307061](eq-cdr/image-20240812222307061.png)

Suppose 1-precursor, 1-postcursor — $y_k = d_{k-1}h_1 + d_k h_0 + d_{k+1}h_{-1}$
$$
\color{red}E[y_k\cdot d_{k-1}] - E[y_k\cdot d_{k+1}] = E[|d_{k-1}|^2h_{1}] - E[|d_{k+1}|^2h_{-1}] =h_1-h_{-1}
$$
MMPD infers the channel response from baud-rate samples of the received data, the adaptation aligns the sampling clock such that pre-cursor is equal to the post-cursor in the *pulse response*

![image-20260112220639499](eq-cdr/image-20260112220639499.png)

$E[y_k\cdot d_{k+1}] = E[y_{k-1}\cdot d_{k}] = h_{-1}$



### SS-MMPD

> F. Spagna *et al*., "20.4 A 78mW 11.8Gb/s serial link transceiver with adaptive RX equalization and baud-rate CDR in 32nm CMOS," *2010 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2010, [[https://sci-hub.ru/10.1109/ISSCC.2010.5433823](https://sci-hub.ru/10.1109/ISSCC.2010.5433823)]
>

![image-20240808001449664](eq-cdr/image-20240808001449664.png)

<span style="color:blue">$\text{ERR}_n$ equal $\pm 1$ — the sign information</span>

![image-20260112221328785](eq-cdr/image-20260112221328785.png)![image-20261228203637880](eq-cdr/image-20261228203637880.png)



---

> Sam Palermo, ECEN720: High-Speed Links Circuits and Systems Spring 2025 Lecture 12: CDRs [[https://people.engr.tamu.edu/spalermo/ecen689/lecture12_ee720_cdrs.pdf](https://people.engr.tamu.edu/spalermo/ecen689/lecture12_ee720_cdrs.pdf)]

![image-20261205134808461](eq-cdr/image-20261205134808461.png)

![image-20260315215014444](eq-cdr/image-20260315215014444.png)



---

> Chen, J., Gu, Y., Feng, X., Chi, R., Wu, J., & Chen, Y. (2024). Analysis of Mueller–Muller Clock and Data Recovery Circuits with a Linearized Model. *Electronics*, *13*(21), 4218 [[https://www.mdpi.com/2079-9292/13/21/4218](https://www.mdpi.com/2079-9292/13/21/4218)]
>
> Liu, Tao & Li, Tiejun & Lv, Fangxu & Liang, Bin & Zheng, Xuqiang & Wang, Heming & Wu, Miaomiao & Lu, Dechao & Zhao, Feng. (2021). Analysis and Modeling of Mueller-Muller Clock and Data Recovery Circuits. Electronics. [[10. 1888. 10.3390/electronics10161888.](https://www.mdpi.com/2079-9292/10/16/1888/pdf?version=1628492599)] 
>
> Gu, Youzhi & Feng, Xinjie & Chi, Runze & Chen, Yongzhen & Wu, Jiangfeng. (2022). Analysis of Mueller-Muller Clock and Data Recovery Circuits with a Linearized Model. [[10.21203/rs.3.rs-1817774/v1](https://www.researchgate.net/publication/362028333_Analysis_of_Mueller-Muller_Clock_and_Data_Recovery_Circuits_with_a_Linearized_Model)]



![image-20260112225032307](eq-cdr/image-20260112225032307.png)

Suppose $x_k = d_{k-1}h_1 + d_k h_0 + d_{k+1}h_{-1}$ and $x_{k-1} = d_{k-2}h_1 + d_{k-1} h_0 + d_{k}h_{-1}$
$$
\color{red}E\{z_k\} = \frac{1}{2} E\{|d_{k-1}|^2h_1\} - \frac{1}{2} E\{|d_{k}|^2h_{-1}\} = \frac{1}{2}(h_1 - h_{-1})
$$

---

> Rhee, Woogeun, and Zhiping Yu. *Phase-Locked Loops: System Perspectives and Circuit Design Aspects*. John Wiley & Sons, 2024.

![image-20261003225432249](eq-cdr/image-20261003225432249.png)

---

> Zhang, H., Krooswyk, S., & Ou, J. (2015). *High speed digital design: Design of high speed interconnects and signaling*. Morgan Kaufmann, Elsevier

![image-20261228204654680](eq-cdr/image-20261228204654680.png)



---

> W. D. Warner and A. E. Zortea, "Gain calibration for a Mueller-Muller type timing error detector," U.S. Patent 8,693,596 B1, Apr. 8, 2014. [[https://patents.google.com/patent/US8693596B1/en](https://patents.google.com/patent/US8693596B1/en)]

<span style="color:white; background-color:black">**High-efficiency hardware implementation**</span>

Following Spagna et al., the phase error is expressed as
$$
\Delta T_n = \text{D}_\text{n}\textcolor{red}{\times} \text{D}_\text{n-1}\textcolor{red}{\times} (\text{ERR}_\text{n}\textcolor{red}{-}\text{ERR}_\text{n-1})
$$
which need **1 subtraction** and **2 multiplication**

![image-20261231235406631](eq-cdr/image-20261231235406631.png)

![image-20261205143353350](eq-cdr/image-20261205143353350.png)

In [US8693596B1](https://patents.google.com/patent/US8693596B1/en?utm_source=chatgpt.com), Eq. (1) is the conventional Mueller–Muller TED:

$$
\varepsilon_n=y_n d_{n-1}-y_{n-1}d_n
$$

The patent rearranges it into Eq. (3):

$$
\boxed{\varepsilon'_n=y_n(d_{n-1}-d_{n+1})}
$$

Here, $y_n$ is the **multibit received sample**, and $d_n\in\{-1,+1\}$ is the hard decision

Under stationarity,

$$
E[y_{n-1}d_n]=E[y_nd_{n+1}]
$$

Therefore,

$$
\boxed{E[\varepsilon_n]=E[\varepsilon'_n]}
$$

They have the same **mean timing-error characteristic**, although their instantaneous outputs can differ.

By rearranging the timing-error estimator, the conventional MM-TED can be implemented with a **single multiplication** and a **decision-level subtraction** while preserving its mean timing-error characteristic



### Role of the Error Slicer in the SS-MMPD

<span style="color:blue">**The data slicer discards this amplitude difference**, which carries timing information</span>

For NRZ signaling, let $x_k$ be the received sample and $d_k=\operatorname{sgn}(x_k)$ its hard decision. Since $x_k=d_k|x_k|$, the Mueller–Muller timing estimator can be written as

$$
\begin{aligned}
z_k &= \frac{1}{2}(x_k d_{k-1}-x_{k-1}d_k) \\
    &= \frac{1}{2}d_k d_{k-1}(|x_k|-|x_{k-1}|)
\end{aligned}
$$

<span style="background-color:yellow">The timing information comes from the **amplitude difference between consecutive samples**, together with their **polarities**</span>

Replacing each sample $x_k$ with its hard decision $d_k$ gives

$$
z_k = \frac{1}{2}\left(d_k d_{k-1} - d_{k-1} d_k\right) = \boxed{0}
$$

Both hard decisions have unit magnitude, so the **difference in magnitude between consecutive samples** is lost. The estimator therefore outputs zero for every data pattern, regardless of sampling phase.

The SS-MMPD retains one additional bit per UI. The error slicer compares the sample magnitude with $V_{\mathrm{REF}}$ to generate $e_k$. Following [Chen et al., Eqs. (2)–(5)](https://www.mdpi.com/2079-9292/13/21/4218), the quantized estimator is

$$
\begin{aligned}
e_k &= \operatorname{sgn}(|x_k|-V_{\mathrm{REF}}) \\
z_k^{\mathrm{SS}} &= \frac{1}{4}d_k d_{k-1}(e_k-e_{k-1})
\end{aligned}
$$

<span style="background-color:yellow">The error slicer provides an additional bit of amplitude information and it's *magnitude error*</span>

An ADC-based receiver can use the multibit samples directly or perform the error comparison digitally, eliminating the need for a dedicated analog error slicer.



### Signed Error and Magnitude Error in the SS-MMPD

For NRZ signaling, the **signed error** indicates whether the sample lies above or below the decided symbol level. The **magnitude error** indicates whether its magnitude exceeds the target amplitude.

For $d_k=\operatorname{sgn}(x_k)\in\{-1,+1\}$ and $V_{\mathrm{REF}}>0$, the two error bits are

$$
\begin{aligned}
e_k^{\mathrm{signed}} &= \operatorname{sgn}(x_k-d_k V_{\mathrm{REF}}) \\
e_k^{\mathrm{mag}} &= \operatorname{sgn}(|x_k|-V_{\mathrm{REF}})
\end{aligned}
$$

The two conventions agree for positive samples and have opposite signs for negative samples. For example, with $V_{\mathrm{REF}}=100\,\mathrm{mV}$, a sample of $-90\,\mathrm{mV}$ lies **above** its target of $-100\,\mathrm{mV}$ but has **less** than the target magnitude.

| $x_k$ (mV) | $d_k$ | $d_k V_{\mathrm{REF}}$ (mV) | $e_k^{\mathrm{signed}}$ | $e_k^{\mathrm{mag}}$ |
| ----------: | ----: | --------------------------: | ----------------------: | -------------------: |
| $+110$      | $+1$  | $+100$                      | $+1$                    | $+1$                 |
| $+90$       | $+1$  | $+100$                      | $-1$                    | $-1$                 |
| $-90$       | $-1$  | $-100$                      | $+1$                    | $-1$                 |
| $-110$      | $-1$  | $-100$                      | $-1$                    | $+1$                 |

Since $x_k=d_k|x_k|$, the signed error before quantization is $x_k-d_kV_{\mathrm{REF}}=d_k(|x_k|-V_{\mathrm{REF}})$. Excluding exact threshold ties, taking the sign gives

$$
\boxed{e_k^{\mathrm{signed}}=d_k e_k^{\mathrm{mag}}}
\qquad
\boxed{e_k^{\mathrm{mag}}=d_k e_k^{\mathrm{signed}}}
$$

**Hardware implementation.** The [XOR circuit in Liu et al., Fig. 1](https://www.mdpi.com/2079-9292/10/16/1888) combines the two outer-threshold decisions to produce the magnitude-error bit. With $+1$ encoded as logic 1 and $-1$ as logic 0, a single XNOR of this bit and the data bit produces the signed-error bit.

**Timing update.** Substituting the identity above into the SS-MMPD equation gives

$$\begin{aligned}
z_k^{\mathrm{SS}}
&= \frac{1}{4}\left(\textcolor{red}{e_k^{\mathrm{signed}}}d_{k-1}
                  -\textcolor{red}{e_{k-1}^{\mathrm{signed}}}d_k\right) \\
&= \frac{1}{4}d_kd_{k-1}\left(\textcolor{blue}{e_k^{\mathrm{mag}}}-\textcolor{blue}{e_{k-1}^{\mathrm{mag}}}\right)
\end{aligned}$$

Both forms produce **the same timing vote on every UI**. <span style="background-color:yellow">The factor $d_kd_{k-1}$ accounts for the two data polarities when using magnitude errors</span>



### Effect of Error-Slicer Threshold on MMPD Gain

> Chen, J., Gu, Y., Feng, X., Chi, R., Wu, J., & Chen, Y. (2024). Analysis of Mueller–Muller Clock and Data Recovery Circuits with a Linearized Model. *Electronics*, *13*(21), 4218 [[https://www.mdpi.com/2079-9292/13/21/4218](https://www.mdpi.com/2079-9292/13/21/4218)]
>
> Liu, Tao & Li, Tiejun & Lv, Fangxu & Liang, Bin & Zheng, Xuqiang & Wang, Heming & Wu, Miaomiao & Lu, Dechao & Zhao, Feng. (2021). Analysis and Modeling of Mueller-Muller Clock and Data Recovery Circuits. Electronics. [[10. 1888. 10.3390/electronics10161888.](https://www.mdpi.com/2079-9292/10/16/1888/pdf?version=1628492599)] 
>
> Gu, Youzhi & Feng, Xinjie & Chi, Runze & Chen, Yongzhen & Wu, Jiangfeng. (2022). Analysis of Mueller-Muller Clock and Data Recovery Circuits with a Linearized Model. [[10.21203/rs.3.rs-1817774/v1](https://www.researchgate.net/publication/362028333_Analysis_of_Mueller-Muller_Clock_and_Data_Recovery_Circuits_with_a_Linearized_Model)]

<span style="color:white; background-color:black">Threshold Dependence After Sign Quantization</span>

Let $E_k=|x_k|-V_{\mathrm{REF}}$ denote the unquantized amplitude error. If the reference is constant over two consecutive samples, it cancels in the difference

$$
\begin{aligned}
E_k-E_{k-1}
&=(|x_k|-V_{\mathrm{REF}})-(|x_{k-1}|-V_{\mathrm{REF}}) \\
&=|x_k|-|x_{k-1}|
\end{aligned}
$$

The SS-MMPD quantizes each error **before** taking the difference, so the reference no longer cancels.

$$
e_k-e_{k-1}
=\operatorname{sgn}(|x_k|-V_{\mathrm{REF}})
-\operatorname{sgn}(|x_{k-1}|-V_{\mathrm{REF}})
$$

For $|x_{k-1}|=90\,\mathrm{mV}$ and $|x_k|=110\,\mathrm{mV}$, the unquantized difference is always $20\,\mathrm{mV}$. The quantized difference depends on the threshold.

| $V_{\mathrm{REF}}$ | $e_{k-1}$ | $e_k$ | $e_k-e_{k-1}$ |
| ------------------: | --------: | ----: | -------------: |
| 70 mV               | $+1$      | $+1$  | $0$ (HOLD)     |
| 95 mV               | $-1$      | $+1$  | $+2$           |
| 100 mV              | $-1$      | $+1$  | $+2$           |
| 105 mV              | $-1$      | $+1$  | $+2$           |
| 130 mV              | $-1$      | $-1$  | $0$ (HOLD)     |

Excluding exact threshold ties, **a timing vote occurs only when the two sample magnitudes straddle the threshold**.

<span style="color:white; background-color:black">Threshold Selection Near Lock</span>

Consider the two middle samples of `0110` in the noiseless three-cursor NRZ model

$$
\begin{aligned}
x_{011} &= h_0-h_1+h_{-1} = h_0-\Delta h \\
x_{110} &= h_0+h_1-h_{-1} = h_0+\Delta h
\end{aligned}
$$

where $0\mapsto-1$, $1\mapsto+1$, and $\Delta h=h_1-h_{-1}$

Assuming both samples are positive, the error slicer distinguishes them when

$$
h_0-|\Delta h| < V_{\mathrm{REF}} < h_0+|\Delta h|
$$

or, equivalently,

$$
\boxed{|h_1-h_{-1}| > |V_{\mathrm{REF}}-h_0|}
$$

As the CDR approaches the ideal MM lock point, $h_1-h_{-1}\to 0$. A threshold mismatch therefore creates a range around lock in which this pattern produces **HOLD**. Setting $V_{\mathrm{REF}}=h_0$ allows even an arbitrarily small nonzero cursor imbalance to generate a timing vote in this model.

With jitter, the small-signal MMPD gain is the slope of the mean detector output at lock. Gu et al. show below that moving the threshold above or below $h_0$ reduces this slope. [Chen et al., Fig. 7 and Eq. (14)](https://www.mdpi.com/2079-9292/13/21/4218) use the average crossing voltage of the `011` and `110` waveforms as the reference target. In the three-cursor model, both waveforms cross at $h_0$ when $h_1=h_{-1}$.

![image-20260317224052868](eq-cdr/image-20260317224052868.png)

![image-20260320231224829](eq-cdr/image-20260320231224829.png)



### Lock-Point Control in Baud-Rate CDRs

> R. Dokania *et al*., "10.5 A 5.9pJ/b 10Gb/s serial link with unequalized MM-CDR in 14nm tri-gate CMOS," *2015 IEEE International Solid-State Circuits Conference - (ISSCC) Digest of Technical Papers*, San Francisco, CA, USA, 2015 [[https://sci-hub.jp/10.1109/ISSCC.2015.7062987](https://sci-hub.jp/10.1109/ISSCC.2015.7062987)]
>
> M. Shim, W. Lee, Y. Lee, K. Park and D. -K. Jeong, "A 12-Gbps, 0.24-pJ/b/dB PAM-4 Receiver With Dead-Zone Free SS-MMSE PD for CIS Link," in *IEEE Access*, vol. 11, pp. 46513-46521, 2023, doi: 10.1109/ACCESS.2023.3275441 [[https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10122941](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10122941)]
>
> W. Jung, K. Lee, K. Park, H. Ju, J. Lee and D. -K. Jeong, "A 48 Gb/s PAM-4 Receiver With Pre-Cursor Adjustable Baud-Rate Phase Detector in 40 nm CMOS," in *IEEE Journal of Solid-State Circuits*, vol. 58, no. 5, pp. 1414-1424, May 2023, [[https://sci-net.xyz/10.1109/JSSC.2022.3212541](https://sci-net.xyz/10.1109/JSSC.2022.3212541)]
>
> Y. Jung, H. -J. Shin, J. Kim, S. Lee, J. -S. Park and K. Park, "22.3 A 28-Gb/s Receiver with Baud-Rate CDR Employing Integrated Pattern-Based Phase Detector Achieving ISI Invariant Phase Locking," *2025 IEEE Asian Solid-State Circuits Conference (A-SSCC)*, Daejeon, Korea, Republic of, 2025 [[https://sci-net.xyz/10.1109/A-SSCC67472.2025.11349543](https://sci-net.xyz/10.1109/A-SSCC67472.2025.11349543)]
>
> H. Zhang, B. Jiao, Y. Liao, and G. Zhang, "A Tutorial on PAM4 Signaling for 56G Serial Link,"  [[DesignCon  2016](https://www.xilinx.com/publications/events/designcon/2016/slides-pam4signalingfor56gserial-zhang-designcon.pdf)], [[DesignCon  2017](https://www.oldfriend.url.tw/article/IEEE_paper/PAM4/SLIDES_10_PAM4_Signaling_for_56G_Serial_Zhang_1_.pdf)]
>
> CC Chen, Why Can the DFE Weaken the CDR’s Timing Signal? [[https://youtu.be/fAqyPa-SvXQ](https://youtu.be/fAqyPa-SvXQ)]

*TODO* &#128197;

<span style="background-color:yellow">**baud-rate CDR and adaptive DFE interaction**</span>

| Paper                | Technique                       | Objective                   |
| -------------------- | ------------------------------- | --------------------------- |
| Dokania, ISSCC 2015  | Scaled DFE tap injection        | Shift lock point            |
| Shim, Access 2023    | Biased SS-MMSE state            | Eliminate dead zone         |
| W. Jung, JSSC 2023   | Adjustable precursor            | Target vertical eye opening |
| Y. Jung, A-SSCC 2025 | Statistically weighted patterns | ISI-invariant phase locking |

![image-20260315220455757](eq-cdr/image-20260315220455757.png)

---

> Kwangho Lee, "Design of Receiver with Offset Cancellation of Adaptive Equalizer and Multi-Level Baud-Rate Phase Detector" [[https://s-space.snu.ac.kr/bitstream/10371/177584/1/000000167211.pdf](https://s-space.snu.ac.kr/bitstream/10371/177584/1/000000167211.pdf)]

$h_1$ is **necessary**

- without DFE

  SS-MMPD locks at the point ($h_1=h_{-1}$​)

- With a 1-tap DFE

  1-tap adaptive DFE that forces the $h_1$ to be *zero*, the SS-MMPD locks wherever the $h_{-1}$​ is zero and drifts eventually.

  Consequently, it suffers from a severe *multiple-locking problem with an adaptive DFE*

![image-20260315220208339](eq-cdr/image-20260315220208339.png)

***Pattern filter***

| pattern | main cursor               |
| ------- | ------------------------- |
| 0**1**1 | $s_{011}=-h_1+h_0+h_{-1}$ |
| 1**1**0 | $s_{110}=h_1+h_0-h_{-1}$  |
| 1**0**0 | $s_{100}=h_1-h_0-h_{-1}$  |
| 0**0**1 | $s_{001}=-h_1-h_0+h_{-1}$ |

During adapting,  we make

- $s_{011}$ & $s_{110}$ are approaching to each other
- $s_{100}$ & $s_{001}$ are approaching to each other

Then, $h_{-1}$ and $h_1$ are same, which is desired



---

> Avago Technologies, US8649476B2 Adjusting sampling phase in a baud-rate CDR using timing skew [[pdf](https://patentimages.storage.googleapis.com/03/d4/ec/906e619ce1d719/US8649476.pdf)]

<span style="color:white; background-color:black">**reference adaptation**</span>

| Architecture        | $V_{\mathrm{REF}}$ | Signal amplitude     |
| ------------------- | ------------------ | -------------------- |
| Adaptive reference  | Adaptive           | Allowed to vary      |
| Adaptive gain (AGC) | Fixed              | Adjusted by VGA/CTLE |

**Spagna et al., ISSCC 2010** uses the second approach

Conversely, **US8649476B2** explicitly describes adaptive error-sampler thresholds that track signal amplitude and eye opening





## BB-CDR Types

### filter type & phase converter

![image-20261121233008247](eq-cdr/image-20261121233008247.png)



### Multiphase clock CDR

> Woo-Young Choi, High-speed Serial Interface Lect. 16 – Clock and Data Recovery 3 [[http://tera.yonsei.ac.kr/class/2013_1_2/lecture/Lect16_CDR-3.pdf](http://tera.yonsei.ac.kr/class/2013_1_2/lecture/Lect16_CDR-3.pdf)]
>
> Jri Lee, Clock and Data Recovery [[https://cc.ee.ntu.edu.tw/~jrilee/course/COMMIC08/CommIC_11.pdf](https://cc.ee.ntu.edu.tw/~jrilee/course/COMMIC08/CommIC_11.pdf)]
>
> CC Chen, Why Half-Rate or Quarter-Rate CDR? [[https://youtu.be/bW_S6z1vi2w](https://youtu.be/bW_S6z1vi2w)]

<span style="background-color:yellow">**Full-rate, Half-rate, Quarter-rate CDR**</span>

![image-20261119225457356](eq-cdr/image-20261119225457356.png)



## JTOL (jitter tolerance) in CDR

> CC Chen, Circuit Images: Why JTOL in a CDR? [[https://youtu.be/kZExm9wy0G8](https://youtu.be/kZExm9wy0G8)]
>
> —. Why Pseudo-JTOL in a CDR Design or Verification? [[https://youtu.be/DZyzLhk59aY](https://youtu.be/DZyzLhk59aY)]
>
> J. Liang, A. Sheikholeslami, H. Tamura, Y. Ogata and H. Yamaguchi, "6.7 A 28Gb/s digital CDR with adaptive loop gain for optimum jitter tolerance," *2017 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2017, pp. 122-123 [[https://sci-hub.ru/10.1109/ISSCC.2017.7870291](https://sci-hub.ru/10.1109/ISSCC.2017.7870291)]
>
> —, "Loop Gain Adaptation for Optimum Jitter Tolerance in Digital CDRs," in *IEEE Journal of Solid-State Circuits*, vol. 53, no. 9, pp. 2696-2708, Sept. 2018 [[https://sci-hub.ru/10.1109/JSSC.2018.2839038](https://sci-hub.ru/10.1109/JSSC.2018.2839038)]
>
> Nicola Da Dalt, ESSCIRC 2019 — *Jitter in Wireline and Data Converter Applications*



![image-20261122084609311](eq-cdr/image-20261122084609311.png)

![image-20261122091752132](eq-cdr/image-20261122091752132.png)

![image-20261122093602664](eq-cdr/image-20261122093602664.png)
$$
\boxed{\color{blue}\text{JTOL} = \lvert 1 +\text{LG(f)}\rvert \times \text{1UI}_\text{PP}}
$$
![image-20261122160142805](eq-cdr/image-20261122160142805.png)



---

![image-20261122153134722](eq-cdr/image-20261122153134722.png)

![image-20261122153226043](eq-cdr/image-20261122153226043.png)



---

<span style="color:white; background-color:black">**JTOL due to Limited VCO Tuning Range**</span>

![image-20261122153624378](eq-cdr/image-20261122153624378.png)

![image-20261122153845766](eq-cdr/image-20261122153845766.png)
$$
\boxed{\color{blue}\text{JTOL}(f) \leq \frac{\Delta f_p}{\pi f}}
$$




## Slew-rate limited BB-CDR

> C. Kromer, G. Sialm, C. Menolfi, M. Schmatz, F. Ellinger and H. Jackel, "18.1 A 25Gb/s CDR in 90nm CMOS for High-Density Interconnects," *2006 IEEE International Solid State Circuits Conference - Digest of Technical Papers*, San Francisco, CA, USA, 2006, pp. 1266-1275 [[https://sci-hub.ru/10.1109/ISSCC.2006.1696174](https://sci-hub.ru/10.1109/ISSCC.2006.1696174)]
>
> —, "A 25-Gb/s CDR in 90-nm CMOS for High-Density Interconnects," in *IEEE Journal of Solid-State Circuits*, vol. 41, no. 12, pp. 2921-2929, Dec. 2006 [[https://sci-hub.ru/10.1109/JSSC.2006.884389](https://sci-hub.ru/10.1109/JSSC.2006.884389)]
>
> Nicola Da Dalt, ESSCIRC 2019 — *Jitter in Wireline and Data Converter Applications*
>
> CC Chen, Why Bang-bang (BB) Loop Dynamic Analysis or Phase Tracking Modeling in a BB CDR Design? [[https://youtu.be/eYDcKnffkLo](https://youtu.be/eYDcKnffkLo)]
>
> Open-SERDES Tutorial, BRICD, [[https://www.thebricd.org/serdes-tutorial/](https://www.thebricd.org/serdes-tutorial/)], CC BY 4.0 [[https://github.com/bricd-org/serdes-tutorial](https://github.com/bricd-org/serdes-tutorial)]
>
> Walker, Richard. (2003). Designing Bang-Bang PLLs for Clock and Data Recovery in Serial Data Transmission Systems. [[paper](https://www.omnisterra.com/walker/pdfs.papers/BBPLL.pdf),[slides](https://www.omnisterra.com/walker/pdfs.talks/bctm2.maker.pdf)]
>
> —, Clock and Data Recovery for Serial Data Communications, focusing on bang-bang CDR design methodology, ISSCC Short Course, February 2002. [[slides](https://www.omnisterra.com/walker/pdfs.talks/ISSCC2002.pdf)]
>
> Jri Lee, K. S. Kundert and B. Razavi, "Analysis and modeling of bang-bang clock and data recovery circuits," in *IEEE Journal of Solid-State Circuits*, vol. 39, no. 9, pp. 1571-1580, Sept. 2004 [[https://sci-hub.ru/10.1109/JSSC.2004.831600](https://sci-hub.ru/10.1109/JSSC.2004.831600)]

![image-20261122194010562](eq-cdr/image-20261122194010562.png)

![image-20261123231213197](eq-cdr/image-20261123231213197.png)

input jitter $\Delta \phi = 2\pi A_{pk}\sin(\omega_m t)$ in radian, and $A_{pk}$ in UI
$$
S_{sj} =\frac{2\pi A_{pk}\omega_m}{2\pi}=A_{pk}\omega_m \quad \text{[UI/s]}
$$



![image-20261123231103073](eq-cdr/image-20261123231103073.png)

**1. Find the output amplitude in strong slewing.** Let the input be $A_{\rm pk}\sin(\omega t)$, with $A_{\rm pk}$ in UI and the maximum recovered-phase slope $S$ in UI/s. In strong slewing, the recovered phase rises at $+S$ for half a modulation period and falls at $-S$ for the other half. During the rising half-period it goes from $-A_{\rm out,pk}$ to $+A_{\rm out,pk}$. Therefore, with $T=2\pi/\omega$
$$
2A_{\rm out,pk}=S\frac{T}{2} \quad\Longrightarrow\quad A_{\rm out,pk}=\frac{ST}{4}=\frac{\pi S}{2\omega}
$$

The resulting **peak-amplitude gain** is $G_{\rm slew}(\omega)=\pi S/(2A_{\rm pk}\omega)$. This is the falling, $-20$ dB/decade line in Fig. 8(a)

**2. Match that line to the low-frequency gain.** At low frequency the recovered phase tracks the input, so $G\approx1$. The two asymptotes intersect at

$$
1=\frac{\pi S}{2A_{\rm pk}\omega_c} \quad\Longrightarrow\quad \boxed{\omega_c=\frac{\pi S}{2A_{\rm pk}}}
$$

**Loop latency.** Lee et al. neglect decision-to-VCO delay in Fig. 6 and the bandwidth estimate in Eq. (12). The $T/4$ in Eq. (10) measures the time from the output triangle's own zero crossing to its peak. Delaying both slope reversals equally shifts the peak relative to the input and preserves $A_{\rm out,pk}=ST/4$.

![image-20261122194641676](eq-cdr/image-20261122194641676.png)

| Quantity                      | Criterion                               | Modulation frequency in Hz              |
| ----------------------------- | --------------------------------------- | --------------------------------------- |
| Onset of slewing              | Input peak slope reaches $S$          | $f_{\rm onset}=S/(2\pi A_{\rm pk})$   |
| Estimated $-3$ dB bandwidth | Intersection of the two gain asymptotes | $f_{-3\rm dB}\approx S/(4A_{\rm pk})$ |

Estimated $-3$ dB bandwidth:

$$
1=\frac{\pi S}{2A_{\rm pk}\omega_c} \quad\Longrightarrow\quad \boxed{\omega_c=\frac{\pi S}{2A_{\rm pk}}} \quad\Longrightarrow\quad \boxed{f_c=\frac{\omega_c}{2\pi}=\frac{S}{4A_{\rm pk}}}
$$





---

![image-20261122175700385](eq-cdr/image-20261122175700385.png)

![image-20261122175840301](eq-cdr/image-20261122175840301.png)

![image-20261122180038872](eq-cdr/image-20261122180038872.png)

For sinusoidal phase modulation with zero static frequency offset, **slide 53 is missing a factor of  $2\pi$ in the denominator** when the peak amplitude is expressed in UI. Walker’s expression $f_{bb}/f_{\mathrm{mod}}$ gives the peak amplitude in **radians**

The VCO switches between $f_{\mathrm{nom}}-f_{bb}$ and $f_{\mathrm{nom}}+f_{bb}$, so the slew limit is reached when the required peak frequency deviation equals $f_{bb}$

$$
\boxed{A_{\mathrm{UI,pk,max}}=\frac{f_{bb}}{2\pi f_{\mathrm{mod}}}} \qquad \qquad \boxed{A_{\mathrm{UI,pp,max}}=\frac{f_{bb}}{\pi f_{\mathrm{mod}}}}
$$



## ALGC for Optimum JTOL in CDR

> J. Liang, A. Sheikholeslami, H. Tamura, Y. Ogata and H. Yamaguchi, "6.7 A 28Gb/s digital CDR with adaptive loop gain for optimum jitter tolerance," *2017 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2017, pp. 122-123 [[https://sci-hub.ru/10.1109/ISSCC.2017.7870291](https://sci-hub.ru/10.1109/ISSCC.2017.7870291)]
>
> —, "Loop Gain Adaptation for Optimum Jitter Tolerance in Digital CDRs," in *IEEE Journal of Solid-State Circuits*, vol. 53, no. 9, pp. 2696-2708, Sept. 2018 [[https://sci-hub.ru/10.1109/JSSC.2018.2839038](https://sci-hub.ru/10.1109/JSSC.2018.2839038)]

![image-20261122094539539](eq-cdr/image-20261122094539539.png)

![image-20261122100317971](eq-cdr/image-20261122100317971.png)

<span style="background-color:yellow">Low frequency JTOL &#x21D2; loop gain $\text{LG}(f)$</span>

<span style="background-color:yellow">High frequency JTOL &#x21D2; relative jitter $\psi_{ER}$</span>

**JTOL with jitter**
$$
\text{JTOL}(f) = \lvert 1+\text{LG}(f)\rvert \times (\text{1UI}_\text{pp} - \lvert\textcolor{red}{\psi_{ER,PP}}\lvert )
$$




## CDR Loop Latency

> A. Amirkhany, "Tutorial: Basics of Clock-and-Data Recovery Circuits," *2019 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2019, pp. 1-105, doi: 10.1109/ISSCC19946.2019.11005770.
>
> Nhat Nguyen and Masum Hossain, ISSCC 2021 Forum 6.7: 112Gb/s-and-Beyond Long-Reach and Short-Reach Electrical Interfaces

![image-20260920205709295](eq-cdr/image-20260920205709295.png)

For high-BW CDR $\omega_{ug}$, latency $D$ constrain $\phi_M$

![image-20260920210221908](eq-cdr/image-20260920210221908.png)



---

![image-20241102235145417](eq-cdr/image-20241102235145417.png)

**loop latency** is represented as $\color{red}e^{-sD}$ in linear model

![image-20241102235736432](eq-cdr/image-20241102235736432.png)

![image-20241103000223470](eq-cdr/image-20241103000223470.png)

![image-20241103000653906](eq-cdr/image-20241103000653906.png)



### Sensitivity to Loop Latency

![image-20241103142137640](eq-cdr/image-20241103142137640.png)

![image-20241103142656134](eq-cdr/image-20241103142656134.png)

![image-20241103142531277](eq-cdr/image-20241103142531277.png)

![image-20241103142938907](eq-cdr/image-20241103142938907.png)



### Loop Latency model

> CC Chen. Why A Low Loop Latency in A CDR Design? [[https://youtu.be/io9WZbhlahU](https://youtu.be/io9WZbhlahU)]
>
> —. Why Understanding and Optimizing Loop Latency for A CDR Design? [[https://youtu.be/Jyy18865jv8](https://youtu.be/Jyy18865jv8)]
>
> Walker, Richard. (2003). Designing Bang-Bang PLLs for Clock and Data Recovery in Serial Data Transmission Systems. [[paper](https://www.omnisterra.com/walker/pdfs.papers/BBPLL.pdf),[slides](https://www.omnisterra.com/walker/pdfs.talks/bctm2.maker.pdf)]

![image-20260831225928887](eq-cdr/image-20260831225928887.png)

![image-20260831230613322](eq-cdr/image-20260831230613322.png)



![image-20260901073301709](eq-cdr/image-20260901073301709.png)



$$
q[n]\rightarrow \left( K_P+\frac{K_I}{1-z^{-1}} \right) \rightarrow \frac{1}{1-z^{-1}} \rightarrow\phi_{CK}
$$

The last term is already the VCO integration from frequency to phase.

So the two paths have different effects:

$$
K_P q[n] \quad\stackrel{\mathrm{VCO}}{\longrightarrow}\quad \text{one integration}
$$

whereas

$$
K_I\sum q[n] \quad\stackrel{\mathrm{VCO}}{\longrightarrow}\quad \text{two integrations}
$$

Using the delayed BBPD output

$$
q_D[n]=q[n-T_D],\qquad q_D[n]\in\{-1,+1\}
$$

the loop filter is

$$
\boxed{ f_I[n+1]=f_I[n]+K_I q_D[n] }
$$

and

$$
\boxed{ \Delta f_{\rm DCO}[n] = K_P q_D[n]+f_I[n] }
$$

The DCO phase then evolves as

$$
\boxed{ \phi_{\rm DCO}[n+1] = \phi_{\rm DCO}[n] + \Delta\phi_{\rm nom} + \Delta f_{\rm DCO}[n] }
$$

If we remove the nominal $2\pi$ rotation and only track **phase error**, this becomes

$$
\boxed{ \Delta\phi_{\rm DCO}[n+1] = \Delta\phi_{\rm DCO}[n] + K_Pq_D[n]+f_I[n] }
$$

So the structure is

$$
q_D \rightarrow \boxed{K_P+\frac{K_I}{1-z^{-1}}} \rightarrow \boxed{\frac{1}{1-z^{-1}}} \rightarrow \phi_{\rm DCO}
$$



```python
"""
Behavioral model of the experiment on the slides
"Max dphi w/ SJ & Sweeping loop Latency" (pages 5 and 6):

    8 Gb/s, PRBS7, no input RJ
    SJ = 10 %UI p-p @ 100 MHz
    T_D (loop latency) = 2 / 5 / 10 UI  ->  dphi = 12 / 19 / 23 %UI p-p

Units: time step = 1 UI (125 ps @ 8 Gb/s), all phases in UI.

Loop (digital type-II, latency T_D inserted in the feedback path):

    e[n]       = sign(dphi[n]) on data transitions, 0 otherwise   (BBPD)
    acc[n+1]   = acc[n]   + Ki * e[n-TD]                          (integral / freq)
    ph_ck[n+1] = ph_ck[n] + acc[n+1] + Kp * e[n-TD]               (VCO phase)
    dphi[n]    = ph_din[n] - ph_ck[n]

Fitted gains that reproduce the three measured points:

    Kp = 0.60 %UI per decision,  Ki = Kp/1024
    -> dphi(p-p) = 12.8 / 19.3 / 23.4 %UI   (measured 12 / 19 / 23)

Key mechanism (confirmed by the page-6 zoom): the loop is SLEW-RATE LIMITED,
not bandwidth limited.  The CDR can move clock phase at most

    SR    = Kp * eta                    ~ 3.0 mUI/UI  (eta = PRBS7 edge density)

while the SJ demands

    SJ_SR = pi * A_pp * f_sj / f_b      ~ 3.9 mUI/UI

Since SR < SJ_SR, ph_ck ramps at constant slope, falls behind, and then keeps
ramping past the input after the sine turns around; T_D extends that turnaround.
The result is a coherent triangular oscillation at f_sj whose amplitude EXCEEDS
the input jitter.  The regime boundary is

    f_SL  = Kp * eta * f_b / (pi * A_pp) ~ 77 MHz
"""

def bbcdr(TD_UI=2, Kp=KP_FIT, zeta_div=ZD_FIT, ki_en=None,
          sj_pp=0.10, f_sj=100e6, f_b=F_B, ppm=0.0,
          n_ui=20000, n_settle=4000, seed=0x7F):
    """
    One CDR run.  Returns the waveforms plus p-p / peak / rms phase error
    measured after n_settle UI.

    dphi = ph_din - ph_ck   (>0 : data late -> clock must be delayed)

    ki_en : True -> type-II (Ki = Kp/zeta_div), False -> type-I (Ki = 0),
            None -> follow the module-level KI_EN.
    """
    use_ki = KI_EN if ki_en is None else ki_en
    Ki = Kp / zeta_div if use_ki else 0.0
    TD = int(round(TD_UI))

    n = np.arange(n_ui)
    ph_din = 0.5 * sj_pp * np.sin(2 * np.pi * (f_sj / f_b) * n) + ppm * 1e-6 * n

    bits = prbs7(n_ui + 1, seed)
    trans = (bits[1:] != bits[:-1]).astype(np.int8)   # BBPD updates on edges only

    ph_ck = np.empty(n_ui)
    dphi = np.empty(n_ui)
    e_buf = np.zeros(TD + 1)                          # latency pipeline
    acc = 0.0
    ck = 0.0

    for i in range(n_ui):
        d = ph_din[i] - ck
        dphi[i] = d
        ph_ck[i] = ck

        e_buf[1:] = e_buf[:-1]
        e_buf[0] = np.sign(d) * trans[i]              # BBPD decision
        e_del = e_buf[TD]                             # delayed by T_D UI

        acc += Ki * e_del
        ck += acc + Kp * e_del

    d = dphi[n_settle:]
    return dict(dphi=dphi, ph_ck=ph_ck, ph_din=ph_din, t=n,
                pp=d.max() - d.min(), peak=np.abs(d).max(), rms=d.std())
```



$K_P$ is the <span style="color:blue">normalized DCO frequency deviation caused by one BBPD decision</span>, and because that deviation lasts for one UI, it produces $K_P$ UI of excess phase over that interval:

$$
\Delta\phi_{\rm excess} = \frac{\Delta f_{\rm DCO}}{f_{\rm data}} = K_P \qquad \boxed{\text{unit}: \space\mathrm{UI/UI}}
$$

another model

```python
def simulate(td_ui: int, kp: float, ki: float):
    """
    BB-CDR recursion.

    e[n]    = phi_data[n] - phi_clk[n]

    q[n]    = sign(e[n]) when a PRBS data transition exists.
              During no-transition intervals, the binary detector keeps
              the previous Early/Late state.

    qd[n]   = q[n-TD]

    fi[n+1] = fi[n] + Ki*qd[n]

    df[n]   = Kp*qd[n] + fi[n+1]

    phi_clk[n+1] = phi_clk[n] + df[n]

    The last line is the VCO frequency-to-phase integration.
    """
    n = np.arange(N_UI)

    # 100 MHz SJ at 8 Gb/s => period = 80 UI
    phi_data = SJ_PK * np.sin(2*np.pi*(F_SJ/RB)*n)

    phi_clk = np.zeros(N_UI)
    fi = np.zeros(N_UI)        # integral path; frequency correction
    df = np.zeros(N_UI)        # total normalized frequency correction
    bb = np.zeros(N_UI)

    last_bb = 0.0

    for k in range(N_UI - 1):
        phase_err_now = wrap_ui(phi_data[k] - phi_clk[k])

        # Transition-aware binary phase detector
        if TRANSITION[k]:
            if phase_err_now > 0:
                last_bb = +1.0
            elif phase_err_now < 0:
                last_bb = -1.0

        # Binary PD: no HOLD state
        bb[k] = last_bb

        # Explicit loop latency
        kd = k - td_ui
        cmd = bb[kd] if kd >= 0 else 0.0

        # PI loop filter
        fi[k + 1] = fi[k] + ki * cmd
        df[k + 1] = kp * cmd + fi[k + 1]

        # VCO: frequency -> phase
        phi_clk[k + 1] = phi_clk[k] + df[k + 1]

    phase_err = wrap_ui(phi_data - phi_clk)

    ss = slice(N_BURN, None)
    dphi_pp = np.ptp(phase_err[ss])

    return {
        "n": n,
        "phi_data": phi_data,
        "phi_clk": phi_clk,
        "phase_err": phase_err,
        "bb": bb,
        "fi": fi,
        "df": df,
        "dphi_pp": dphi_pp,
    }

```







---

![image-20260831230916152](eq-cdr/image-20260831230916152.png)

![image-20260831231004522](eq-cdr/image-20260831231004522.png)

## CTLE/AGC/Slicer adaptation in RX

> Oh, Kyung Suk, and Xingchao Yuan. *High Speed Signaling Jitter Modeling, Analysis, and Budgeting*. Pearson Education, 2012

AGC block may be used to ensure that amplitudes of analog signal are neither too low nor too high for input to ADC to ensure an acceptable quantization error during operation of ADC



---

> F. Spagna *et al*., "A 78mW 11.8Gb/s serial link transceiver with adaptive RX equalization and baud-rate CDR in 32nm CMOS," *2010 IEEE International Solid-State Circuits Conference - (ISSCC)*, San Francisco, CA, USA, 2010, pp. 366-367

<span style="color:white; background-color:black">**error samplers**</span>

![image-20270102182109319](eq-cdr/image-20270102182109319.png)





## reference

Hall, Stephen H., and Howard L. Heck. *Advanced Signal Integrity for High-speed Digital Designs*. Wiley : IEEE, 2009

Oh, Kyung, and Xing Yuan. *High-Speed Signaling: Jitter Modeling, Analysis, and Budgeting*. 1st edition. Prentice Hall, 2011

John M. Cioffi, [[Chapter 3 - Equalization](https://cioffi-group.stanford.edu/doc/book/chap3.pdf)], [[Chapter 6 - Fundamentals of Synchronization](https://cioffi-group.stanford.edu/doc/book/chap6.pdf)]

---

David Johns. ECE1392H - Integrated Circuits for Digital Communications - Fall 2001: [[Equalization](https://www.eecg.utoronto.ca/~johns/ece1392/slides/equalization.pdf)], [[Timing Recovery](https://www.eecg.utoronto.ca/~johns/ece1392/slides/timing.pdf)]

B. Kim, "Tutorial: Basics of Equalization Techniques: Channels, Equalization, and Circuits," 2022 IEEE International Solid-State Circuits Conference (ISSCC), San Francisco, CA, USA, 2022 

Masum Hossain, ISSCC2023 T11: "Digital Equalization and Timing Recovery Techniques for ADC-DSP-based Highspeed Links" [[https://www.nishanchettri.com/isscc-slides/2023%20ISSCC/TUTORIALS/T11.pdf](https://www.nishanchettri.com/isscc-slides/2023%20ISSCC/TUTORIALS/T11.pdf)]

—, "LOW POWER DIGITAL EQUALIZATION FOR HIGH SPEED SERDES" [[https://www.ieeetoronto.ca/wp-content/uploads/2020/06/SSCS_invited_talk.pdf](https://www.ieeetoronto.ca/wp-content/uploads/2020/06/SSCS_invited_talk.pdf)]

Vivek Telang, 2012, Equalization for High-Speed Serdes: System-level Comparison of Analog and Digital Techniques [[https://ewh.ieee.org/r5/denver/sscs/Presentations/2012_08_Telang.pdf](https://ewh.ieee.org/r5/denver/sscs/Presentations/2012_08_Telang.pdf)]

Gain Kim, 2023. Equalization, Architecture, and Circuit Design for High-Speed Serial Link Receiver [[pdf](https://www.theise.org/wp-content/uploads/2023/10/Analog_1_%EA%B9%80%EA%B0%80%EC%9D%B8%EA%B5%90%EC%88%98%EB%8B%98_DGIST_LectureNote-Min-Jae-Seo.pdf)]

—, CICC2022 ES4: Equalization, Architecture, and Circuit Design for High-Speed Serial Link Receiver

S. Laxman, "Equalization algorithms in Millimeter wave communication systems," *2017 IEEE Custom Integrated Circuits Conference (CICC)*, Austin, TX, USA, 2017 [[https://sci-hub.ru/10.1109/CICC.2017.7993714](https://sci-hub.ru/10.1109/CICC.2017.7993714)]

A. Amirkhany, "Basics of Clock and Data Recovery Circuits: Exploring High-Speed Serial Links," in *IEEE Solid-State Circuits Magazine*, vol. 12, no. 1, pp. 25-38, Winter 2020 [[https://sci-hub.jp/10.1109/MSSC.2019.2939342](https://sci-hub.jp/10.1109/MSSC.2019.2939342)]

—, ISSCC2019 T6: "Basics of Clock and Data Recovery Circuits"

Fulvio Spagna, CICC2018 Clock and Data Recovery Systems

Wei-Zen Chen, ISSCC2026. T9: Clocking and CDR Techniques for High-Performance Wireline Transceiver

B. Razavi, "The Design of a Clock and Data Recovery Circuit [The Analog Mind]," in *IEEE Solid-State Circuits Magazine*, vol. 18, no. 3, pp. 11-116, Summer 2026, doi: 10.1109/MSSC.2026.3706674.

---

A. A. Bazargani, H. Shakiba and D. A. Johns, "MMSE Equalizer Design Optimization for Wireline SerDes Applications," in *IEEE Transactions on Circuits and Systems I: Regular Papers* [[https://www.eecg.utoronto.ca/~johns/nobots/papers/pdf/2024_bazaragani.pdf](https://www.eecg.utoronto.ca/~johns/nobots/papers/pdf/2024_bazaragani.pdf)]

A. Sharif-Bakhtiar, A. Chan Carusone, "A Methodology for Accurate DFE Characterization," *IEEE RFIC Symposium*, Philadelphia, Pennsylvania, June 2018. [[PDF](http://www.eecg.utoronto.ca/~tcc/Sharif-Bakhtiar_RFIC18.pdf)] [[Slides – PDF](http://www.eecg.utoronto.ca/~tcc/Sharif-Bakhtiar_RFIC18_slides.pdf)]

Tony Chan Carusone. High Speed Communications Part 11 – SerDes DSP Interactions [[https://youtu.be/YIAwLskuVPc](https://youtu.be/YIAwLskuVPc)]

—, 2022 Optimization Tools for Future Wireline Transceivers [[https://www.ieeetoronto.ca/wp-content/uploads/2022/12/UofT-Future-of-Wireline-Workshop-2022.pdf](https://www.ieeetoronto.ca/wp-content/uploads/2022/12/UofT-Future-of-Wireline-Workshop-2022.pdf)]

Alphawave IP CEO. How DSP is Killing the Analog in SerDes [[https://youtu.be/OY2Dn4EDPiA](https://youtu.be/OY2Dn4EDPiA)]

---

S. Kiran, S. Cai, Y. Zhu, S. Hoyos and S. Palermo, "Digital Equalization With ADC-Based Receivers: Two Important Roles Played by Digital Signal Processingin Designing Analog-to-Digital-Converter-Based Wireline Communication Receivers," in *IEEE Microwave Magazine*, vol. 20, no. 5, pp. 62-79, May 2019 [[https://sci-hub.se/10.1109/MMM.2019.2898025](https://sci-hub.se/10.1109/MMM.2019.2898025)]

K. K. Parhi, "Design of multigigabit multiplexer-loop-based decision feedback equalizers," in *IEEE Transactions on Very Large Scale Integration (VLSI) Systems*, vol. 13, no. 4, pp. 489-493, April 2005 [[http://sci-hub.se/10.1109/TVLSI.2004.842935](http://sci-hub.se/10.1109/TVLSI.2004.842935)]

T. Toifl *et al*., "A 3.5pJ/bit 8-tap-feed-forward 8-tap-decision feedback digital equalizer for 16Gb/s I/Os," *ESSCIRC 2014 - 40th European Solid State Circuits Conference (ESSCIRC)*, Venice Lido, Italy, 2014 [[https://sci-hub.se/10.1109/ESSCIRC.2014.6942120](https://sci-hub.se/10.1109/ESSCIRC.2014.6942120)]

---

Daniel Friedman, 2018 Considerations and Implementations for High data Rate Serial Link Design [[https://www.ieeetoronto.ca/wp-content/uploads/2020/06/DL-Toronto-Nov-2018.pdf](https://www.ieeetoronto.ca/wp-content/uploads/2020/06/DL-Toronto-Nov-2018.pdf)]

Hongtao Zhang, DesignCon 2016. PAM4 Signaling for 56G Serial Link Applications − A Tutorial [[https://www.xilinx.com/publications/events/designcon/2016/slides-pam4signalingfor56gserial-zhang-designcon.pdf](https://www.xilinx.com/publications/events/designcon/2016/slides-pam4signalingfor56gserial-zhang-designcon.pdf)]

---

**Tony Chan Carusone** Integrated Systems Laboratory, University of Toronto [[https://isl.utoronto.ca/publications/](https://isl.utoronto.ca/publications/)]

Tony Chan Carusone 2022. Optimization Tools for Future Wireline Transceivers [[https://www.ieeetoronto.ca/wp-content/uploads/2022/12/UofT-Future-of-Wireline-Workshop-2022.pdf](https://www.ieeetoronto.ca/wp-content/uploads/2022/12/UofT-Future-of-Wireline-Workshop-2022.pdf)]

Aleksey Tyshchenko, SeriaLink Systems Clinton Walker, Alphawave IP. DesignCon 2022. IBIS-AMI Modeling and Correlation Methodology for ADC-Based SerDes Beyond 100 Gb/s [[https://static1.squarespace.com/static/5fb343ad64be791dab79a44f/t/63d807441bcd266de258b975/1675102025481/SLIDES_Track02_IBIS_AMI_Modeling_and_Correlation_Tyshchenko.pdf](https://static1.squarespace.com/static/5fb343ad64be791dab79a44f/t/63d807441bcd266de258b975/1675102025481/SLIDES_Track02_IBIS_AMI_Modeling_and_Correlation_Tyshchenko.pdf)]

[[https://ibis.org/summits/apr22/tyshchenko.pdf](https://ibis.org/summits/apr22/tyshchenko.pdf)]

[[https://www.mathworks.com/content/dam/mathworks/conference-or-academic-paper/ibis-ami-modeling-and-correlation.pdf](https://www.mathworks.com/content/dam/mathworks/conference-or-academic-paper/ibis-ami-modeling-and-correlation.pdf)]

---

**Ali Sheikholeslami** Electronics Group, University of Toronto [[https://www.eecg.utoronto.ca/~ali/](https://www.eecg.utoronto.ca/~ali/)]

J. Liang, A. Sheikholeslami, H. Tamura, Y. Ogata and H. Yamaguchi, "Loop Gain Adaptation for Optimum Jitter Tolerance in Digital CDRs," in *IEEE Journal of Solid-State Circuits*, vol. 53, no. 9, pp. 2696-2708, Sept. 2018  [[https://sci-hub.jp/10.1109/JSSC.2018.2839038](https://sci-hub.jp/10.1109/JSSC.2018.2839038)]
