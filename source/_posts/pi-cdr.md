---
title: Phase Interpolator & PI-based CDR
date: 2025-08-15 22:14:29
tags:
categories:
- link
mathjax: true
---

![image-20260918203511797](pi-cdr/image-20260918203511797.png)

> Wang, Zhaowen. *Efficient and High-Performance Clocking Circuits for High-Speed Data Links*. 2022. Columbia University, PhD dissertation. *Academic Commons*,[[https://academiccommons.columbia.edu/doi/10.7916/g3f1-4e71](https://academiccommons.columbia.edu/doi/10.7916/g3f1-4e71)]

The PI-based architecture decouples the high-frequency clock synthesis and local clock deskew, allowing to optimize the power consumption and circuit area at a system level





## Current-Mode Phase Interpolator (CMPI)

> A. K. Mishra, Y. Li, P. Agarwal and S. Shekhar, "17.7 A 9b-Linear 14GHz Integrating-Mode Phase Interpolator in 5nm FinFET Process," *2022 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2022, pp. 1-3 [[https://sci-hub.jp/10.1109/ISSCC42614.2022.9731703](https://sci-hub.jp/10.1109/ISSCC42614.2022.9731703)]
>
> —, "Improving Linearity in CMOS Phase Interpolators," in *IEEE Journal of Solid-State Circuits*, vol. 58, no. 6, pp. 1623-1635, June 2023 [[https://sci-net.xyz/10.1109/JSSC.2023.3243305](https://sci-net.xyz/10.1109/JSSC.2023.3243305)]
>
> D. Xu *et al*., "8.5 A Scalable Adaptive ADC/DSP-Based 1.25-to-56Gbps/112Gbps High-Speed Transceiver Architecture Using Decision-Directed MMSE CDR in 16nm and 7nm," *2021 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2021, pp. 134-136 [[https://sci-hub.ru/10.1109/ISSCC42613.2021.9366063](https://sci-hub.ru/10.1109/ISSCC42613.2021.9366063)]

Current-mode PIs (CMPIs) can achieve high linearity but at the cost of digital overhead to generate **sinusoidal weights**

![image-20261012235108905](pi-cdr/image-20261012235108905.png)

![image-20261025195127121](pi-cdr/image-20261025195127121.png)

> $\alpha^2 + \beta^2=1$ ensure constant amplitude, however $\alpha$ still needed be selected with $\tan\phi = \frac{1-\alpha^2}{\alpha^2}$ for constant phase step

A **constant Output amplitude** is desired because the *swing-dependent delay characteristic* of the **CML-to-CMOS (C2C)** circuit results in *AM–PM distortion* which eventually manifests as phase nonlinearity

![image-20261019235127269](pi-cdr/image-20261019235127269.png)

![image-20261025180111576](pi-cdr/image-20261025180111576.png)



## Voltage-Mode Phase Interpolator (VMPI)

> A. K. Mishra, Y. Li, P. Agarwal and S. Shekhar, "17.7 A 9b-Linear 14GHz Integrating-Mode Phase Interpolator in 5nm FinFET Process," *2022 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2022, pp. 1-3 [[https://sci-hub.jp/10.1109/ISSCC42614.2022.9731703](https://sci-hub.jp/10.1109/ISSCC42614.2022.9731703)]

![image-20261025210925791](pi-cdr/image-20261025210925791.png)

![image-20261025203937480](pi-cdr/image-20261025203937480.png)

![image-20261012233712634](pi-cdr/image-20261012233712634.png)







---

> B. Razavi, "The Design of a Phase Interpolator [The Analog Mind]," in *IEEE Solid-State Circuits Magazine*, vol. 15, no. 4, pp. 6-10, Fall 2023 [[https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_4_2023.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_4_2023.pdf)]



<span style="background-color:yellow">Use of **resistors** in the interpolation network</span>

![image-20261019221950869](pi-cdr/image-20261019221950869.png)

| R               | High Value | Low Value |
| --------------- | ---------- | --------- |
| *kink*          | &#10062;   | &#9989;   |
| *nonconformity* | &#9989;    | &#10062;  |

![pi_inv_res_iso](pi-cdr/pi_inv_res_iso.svg)

With $\tau_1 = R_1C_1$, $\tau_2 = R_2C_2$ and $\tau_{12} = R_1C_2$
$$
\frac{V_o}{V_{in}} = \frac{1}{D(s)}, \quad \frac{V_m}{V_{in}} = \frac{1+s\tau_2}{D(s)}
$$
where
$$
D(s) = 1 + s(\tau_1+\tau_2+\tau_{12}) + s^2\tau_1\tau_2 = (1+s\tau_a)(1+s\tau_b)
$$

$$
\tau_{a,b} = \frac{1}{2}\left[(\tau_1+\tau_2+\tau_{12}) \pm \sqrt{(\tau_1+\tau_2+\tau_{12})^2 - 4\tau_1\tau_2}\right], \quad \tau_a > \tau_2 > \tau_b
$$

The step responses are
$$\begin{align}
V_o(t) &= 1 - \frac{\tau_a e^{-t/\tau_a} - \tau_b e^{-t/\tau_b}}{\tau_a - \tau_b} \\
V_m(t) &= 1 - \frac{(\tau_a-\tau_2) e^{-t/\tau_a} + (\tau_2-\tau_b) e^{-t/\tau_b}}{\tau_a - \tau_b}
\end{align}$$

- initial slope: $V_m'(0^+) = \frac{1}{R_1C_1}$ for any $R_2$ ($V_m = V_o = 0$ at $t=0^+$, no current flows into $R_2$), while $V_o'(0^+) = 0$
- Elmore time constant of $V_m$: $\int_0^\infty (1-V_m)\,dt = \tau_a + \tau_b - \tau_2 = R_1(C_1+C_2)$, ***independent of $R_2$***, all of $C_2$'s charge still flows through $R_1$
- Elmore time constant of $V_o$: $\int_0^\infty (1-V_o)\,dt = \tau_a + \tau_b = R_1C_1 + (R_1+R_2)C_2$, grows with $R_2$

For $R_2 \gg R_1$ (well-separated poles)
$$
\boxed{V_m(t) \approx 1 - \frac{R_2}{R_1+R_2}e^{-\frac{t}{(R_1\parallel R_2)C_1}} - \frac{R_1}{R_1+R_2}e^{-\frac{t}{(R_1+R_2)C_2}}}
$$

<span style="background-color:yellow">For the internal node (the inverter output), increasing $R_2$ does not change its Elmore time constant $R_1(C_1+C_2)$, but it reshapes the response</span>: 

- most of the swing completes with a **fast pole** $\approx (R_1\parallel R_2)C_1 \to R_1C_1$, leaving a small tail of amplitude $\approx \frac{R_1}{R_1+R_2}$ with $\tau \approx (R_1+R_2)C_2$. 

So the inverter edge gets sharper (an earlier mid-rail crossing) even though the output-node time constant $R_1C_1+(R_1+R_2)C_2$ grows

![pi_inv_res_iso_step](pi-cdr/pi_inv_res_iso_step.png)

```python
import numpy as np
import matplotlib.pyplot as plt

R1, C1, C2 = 1, 1, 4    # normalized, t in units of R1*C1
t = np.linspace(0, 25, 25001)

def step(R2):
    tau1, tau2, tau12 = R1*C1, R2*C2, R1*C2
    b1, b2 = tau1 + tau2 + tau12, tau1*tau2
    ta = (b1 + np.sqrt(b1**2 - 4*b2))/2
    tb = (b1 - np.sqrt(b1**2 - 4*b2))/2
    vo = 1 - (ta*np.exp(-t/ta) - tb*np.exp(-t/tb))/(ta - tb)
    vm = 1 - ((ta - tau2)*np.exp(-t/ta) + (tau2 - tb)*np.exp(-t/tb))/(ta - tb)
    return vm, vo

plt.figure(figsize=(12, 4.5))
for R2 in [1e-3, 0.3, 1, 3, 10]:
    vm, vo = step(R2)
    label = r'$R_2 \to 0$' if R2 < 0.01 else rf'$R_2={R2:g}R_1$'
    plt.subplot(1, 2, 1); plt.plot(t, vm, linewidth=2, label=label)
    plt.subplot(1, 2, 2); plt.plot(t, vo, linewidth=2, label=label)

for i, title in enumerate([r'$V_m$ (inverter output)', r'$V_o$ (shared output)']):
    plt.subplot(1, 2, i+1)
    plt.axhline(0.5, linestyle='--', color='gray'); plt.grid(); plt.legend(fontsize=10)
    plt.title(title, fontsize=14); plt.xlabel(r'$t\,/\,R_1C_1$', fontsize=14)
plt.subplot(1, 2, 1); plt.ylabel('step response', fontsize=14)
plt.suptitle(r'$C_2 = 4C_1$', fontsize=14); plt.tight_layout()

plt.show()
```





## Integrating-Mode Phase Interpolator (IMPI)

> A. K. Mishra, Y. Li, P. Agarwal and S. Shekhar, "17.7 A 9b-Linear 14GHz Integrating-Mode Phase Interpolator in 5nm FinFET Process," *2022 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2022, pp. 1-3, doi: 10.1109/ISSCC42614.2022.9731703.
>
> Shaokang ZHAO, 2025, "Multi-Phase Clock Generator for High-Speed Wireline Systems," [[paper](https://yuegroup.hkust.edu.hk/sites/default/files/Thesis/1.Thesis/2.Mphil/Shaokang%20Thesis.pdf), [slides](https://yuegroup.hkust.edu.hk/sites/default/files/Thesis/2.Slides/2.Mphil/Shaokang_Zhao%20Slides.pdf)]

![image-20261017142858523](pi-cdr/image-20261017142858523.png)



## CMPI using LC-resonant load

> C. -f. Liang, S. -c. Hwu and S. -i. Liu, "A 10Gbps Burst-Mode CDR Circuit in 0.18μm CMOS," *IEEE Custom Integrated Circuits Conference 2006*, San Jose, CA, USA, 2006, pp. 599-602 [[https://sci-hub.ru/10.1109/CICC.2006.320828](https://sci-hub.ru/10.1109/CICC.2006.320828)]
>
> L. -m. Lee and C. -K. K. Yang, "Phase correction of a resonant clocking system using resonant interpolators," *2008 IEEE Symposium on VLSI Circuits*, Honolulu, HI, USA, 2008, pp. 170-171 [[https://sci-hub.jp/10.1109/VLSIC.2008.4585994](https://sci-hub.jp/10.1109/VLSIC.2008.4585994)] 
>
> M. Erett *et al*., "A 0.5–16.3 Gbps Multi-Standard Serial Transceiver With 219 mW/Channel in 16-nm FinFET," in *IEEE Journal of Solid-State Circuits*, vol. 52, no. 7, pp. 1783-1797, July 2017 [[https://sci-hub.jp/10.1109/JSSC.2017.2702711](https://sci-hub.jp/10.1109/JSSC.2017.2702711)]

<span style="background-color:yellow">**harmonic filtering for less jitter, better INL & DNL**</span>

![image-20261025211203236](pi-cdr/image-20261025211203236.png)

![image-20261025201329931](pi-cdr/image-20261025201329931.png)



![image-20261025203506679](pi-cdr/image-20261025203506679.png)





## reference clock edges

> **B. Razavi, **"The Design of a Phase Interpolator [The Analog Mind]," IEEE Solid-State Circuits Magazine, Volume. 15, Issue. 4, pp. 6-10, Fall 2023.([https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_4_2023.pdf](https://www.seas.ucla.edu/brweb/papers/Journals/BR_SSCM_4_2023.pdf))

<span style="background-color:yellow">***kink problem***</span>

![image-20240919223032380](pi-cdr/image-20240919223032380.png)



!!! Clock Edges

And for a phase interpolator, you need those reference clocks to be completely the opposite. Ideally they would be **triangular** shaped

![image-20240821203756602](pi-cdr/image-20240821203756602.png)

> *four input clocks given by the cyan, black, magenta, red*



## Predistortion



### Predistortion for sinusoidal

the interpolating inverters near the midscale can be made weaker so as to obtain more uniform phase increments. Alternatively, those at the top and bottom of the array can be made stronger

<span style="color:white; background-color:black">**Single-Quadrant PI**</span>

$$
V_o(t) = m \cdot \sin(\omega t + \frac{\pi}{2}) + p\cdot \sin(\omega t) = m\cdot \cos(\omega t) + p\cdot \sin(\omega t) = \sqrt{m^2+p^2} \sin(\omega t + \phi)
$$

where $\tan \phi = \frac{m}{p} = \frac{1-p}{p}$ and $p = \frac{1}{1+\tan \phi}$



![image-20251016235032393](pi-cdr/image-20251016235032393.png)

```matlab
phi = (32:-1:0)./32*pi/2;
p_ideal = 1./(1+tan(phi));
delta_p_ideal = abs(p_ideal(1:end-1) - p_ideal(2:end));
phi_ideal = atan((1-p_ideal)./p_ideal);


p_lin = (0:1:32)/32;
phi_lin = atan((1-p_lin)./p_lin);
delta_p_lin = abs(p_lin(1:end-1) - p_lin(2:end));


delta_plr_predist = ones(1,11)*0.035;
delta_pm_predist = ones(1,10) * (1-2*sum(delta_plr_predist))/10;
delta_p_predist = [delta_plr_predist delta_pm_predist delta_plr_predist];
p_predist = [0 cumsum(delta_p_predist)];
phi_predist = atan((1-p_predist)./p_predist);


subplot(2,2,1)
plot(phi/pi*180, p_ideal, 'ro-', LineWidth=3)
hold on
plot(phi_lin/pi*180, p_lin, 'bs-', LineWidth=3)
grid on; legend('ideal', 'linear', fontsize=12)
xlabel('Phase'); ylabel('p')

subplot(2,2,2)
plot(phi(1:end-1)/pi*180, delta_p_ideal, 'ro-', LineWidth=3)
hold on
plot(phi_lin(1:end-1)/pi*180, delta_p_lin, 'bs-', LineWidth=3)
plot(phi_predist(1:end-1)/pi*180, delta_p_predist, 'gd-', LineWidth=3)
grid on; legend('ideal', 'linear', 'predistortion', fontsize=12)
xlabel('Phase'); ylabel('\Delta p')

subplot(2,2, [3,4])

plot(0:1:32, phi/pi*180, 'ro-', LineWidth=3)
hold on
plot(0:1:32, phi_lin/pi*180, 'bs-', LineWidth=3)
plot(0:1:32, phi_predist/pi*180, 'gd-', LineWidth=3)
grid on; legend('ideal', 'linear', 'predistortion', fontsize=12)
xlabel('code p'); ylabel('Phase')
```



<span style="color:white; background-color:black">**Eight-Quadrant PI**</span>

![pi-region.drawio](pi-cdr/pi-region.drawio.svg)
$$\begin{align}
V_o(t) &= m \cdot \sin(\omega t + \frac{\pi}{4}) + p\cdot \sin(\omega t) = \frac{\sqrt{2}}{2}m\cdot \cos(\omega t) + \left( \frac{\sqrt{2}}{2}m + p\right)\cdot \sin(\omega t) \\
&= \sqrt{m^2 + p^2 +\sqrt{2}pm}\cdot \sin(\omega t + \phi)
\end{align}$$

where $\tan\phi = \frac{\sqrt{2}m}{\sqrt{2}m+2p} = \frac{\sqrt{2}-\sqrt{2}p}{\sqrt{2}+(2-\sqrt{2})p}$

![image-20251017002836647](pi-cdr/image-20251017002836647.png)

```matlab
phi = (16:-1:0)./16*pi/4;
p_ideal = 2^0.5*(1-tan(phi))./(2*tan(phi)+2^0.5*(1-tan(phi)));
delta_p_ideal = abs(p_ideal(1:end-1) - p_ideal(2:end));
phi_ideal = atan((2^0.5 - 2^0.5*p_ideal)./(2^0.5 + (2-2^0.5)*p_ideal));


p_lin = (0:1:16)/16;
phi_lin = atan((2^0.5 - 2^0.5*p_lin)./(2^0.5 + (2-2^0.5)*p_lin));
delta_p_lin = abs(p_lin(1:end-1) - p_lin(2:end));


delta_plr_predist = ones(1,4)*0.066;
delta_pm_predist = ones(1,8) * (1-2*sum(delta_plr_predist))/8;
delta_p_predist = [delta_plr_predist delta_pm_predist delta_plr_predist];
p_predist = [0 cumsum(delta_p_predist)];
phi_predist = atan((2^0.5 - 2^0.5*p_predist)./(2^0.5 + (2-2^0.5)*p_predist));


subplot(2,2,1)
plot(phi/pi*180, p_ideal, 'ro-', LineWidth=3)
hold on
plot(phi_lin/pi*180, p_lin, 'bs-', LineWidth=3)
grid on; legend('ideal', 'linear', fontsize=12)
xlabel('Phase'); ylabel('p')

subplot(2,2,2)
plot(phi(1:end-1)/pi*180, delta_p_ideal, 'ro-', LineWidth=3)
hold on
plot(phi_lin(1:end-1)/pi*180, delta_p_lin, 'bs-', LineWidth=3)
plot(phi_predist(1:end-1)/pi*180, delta_p_predist, 'gd-', LineWidth=3)
grid on; legend('ideal', 'linear', 'predistortion', fontsize=12)
xlabel('Phase'); ylabel('\Delta p')

subplot(2,2, [3,4])

plot(0:1:16, phi/pi*180, 'ro-', LineWidth=3)
hold on
plot(0:1:16, phi_lin/pi*180, 'bs-', LineWidth=3)
plot(0:1:16, phi_predist/pi*180, 'gd-', LineWidth=3)
grid on; legend('ideal', 'linear', 'predistortion', fontsize=12)
xlabel('code p'); ylabel('Phase')
```



### Predistortion for square wave

> Weinlader, Daniel, Thomas H. Lee and James A. Gasbarro. "Precision CMOS receivers for VLSI testing applications." (2001). [[https://www-vlsi.stanford.edu/people/alum/pdf/0111_Weinlader_Precision_CMOS_Receivers_.pdf](https://www-vlsi.stanford.edu/people/alum/pdf/0111_Weinlader_Precision_CMOS_Receivers_.pdf)]

![image-20251017213153657](pi-cdr/image-20251017213153657.png)

Normalize Eq. (3.1) with $\tau = RC$ and threshold at mid-swing, suppose $V_i(t) = 1- e^{-\frac{t}{\tau}}$ and $V_q(t) = 1-e^{-\frac{t-\Delta t}{\tau}}$ with $t\ge \Delta t$
$$
\frac{1}{2} = (1-\alpha)\cdot V_i(t) + \alpha \cdot V_q(t)
$$
yields the trigger time
$$
t = \tau \ln\left[ 1 + \alpha \left(e^{\frac{\Delta t}{\tau}}-1\right)\right] + \tau \ln 2
$$
which holds for all $\alpha$ only if $\Delta t \le \tau \ln 2$, i.e. the crossing always happens after $V_q$ starts rising; otherwise, at small $\alpha$ the output crosses before $V_q$ arrives → ***kink problem***

Then
$$\begin{align}
\frac{\partial t}{\partial \alpha} &= \tau \frac{e^{\frac{\Delta t}{\tau }}-1}{1+\alpha(e^{\frac{\Delta t}{\tau}}-1)} \gt 0 \\
\frac{\partial^2 t}{\partial \alpha^2} &= -\tau \frac{\left(e^{\frac{\Delta t}{\tau }}-1\right)^2}{\left(1+\alpha(e^{\frac{\Delta t}{\tau}}-1)\right)^2} \lt 0
\end{align}$$

- full span: $t(1) - t(0) = \Delta t$
- step ratio: $\left.\frac{\partial t}{\partial \alpha}\right|_{\alpha=0} \Big/ \left.\frac{\partial t}{\partial \alpha}\right|_{\alpha=1} = e^{\frac{\Delta t}{\tau}}$
- peak INL $\approx \frac{\Delta t^2}{8\tau}$ at $\alpha \approx \frac{1}{2}$

Hence, ***larger weight step $\Delta \alpha$ as $\alpha$ approaches 1*** in order to improve linearity. Unlike the sinusoidal case (symmetric, S-shaped), the correction is one-sided

For $N$ uniform delay steps $t_k - t_0 = \frac{k}{N}\Delta t$, the predistorted weight is
$$
\alpha_k = \frac{e^{\frac{k}{N}\frac{\Delta t}{\tau}}-1}{e^{\frac{\Delta t}{\tau}}-1}, \quad k = 0, 1, \dots, N
$$

![image-20261013001122226](pi-cdr/image-20261013001122226.png)

```python
import numpy as np
import matplotlib.pyplot as plt

tau = 15    # ps
dt = 6      # ps, \Delta t
N = 100     # number of codes
t = np.linspace(dt, 56, 500001)

vi = 1 - np.exp(-t/tau)
vq = 1 - np.exp(-(t-dt)/tau)

def t_cross(alpha):
    viq = (1-alpha)*vi + alpha*vq
    return t[np.argmin(np.abs(viq - 0.5))]

k = np.arange(N+1)
alpha_lin = k/N
alpha_predist = (np.exp(k/N*dt/tau) - 1)/(np.exp(dt/tau) - 1)

td_lin = np.array([t_cross(a) for a in alpha_lin])
td_lin = td_lin - td_lin[0]
td_predist = np.array([t_cross(a) for a in alpha_predist])
td_predist = td_predist - td_predist[0]
td_closed = tau*np.log(1 + alpha_lin*(np.exp(dt/tau) - 1))

plt.figure(figsize=(16,10))
plt.subplot(2, 2, 1)
for alpha in alpha_lin:
    plt.plot(t[::1000], ((1-alpha)*vi + alpha*vq)[::1000])
plt.plot([0, 60], [0.5,0.5], '--c', linewidth=3); plt.grid()
plt.xlabel('t', fontsize=14); plt.ylabel('Voltage', fontsize=14)

plt.subplot(2, 2, 2)
plt.plot(k, alpha_lin, 'bs-', label='linear')
plt.plot(k, alpha_predist, 'gd-', label='predistortion')
plt.grid(); plt.legend(fontsize=12)
plt.xlabel('code k', fontsize=14); plt.ylabel(r'$\alpha$', fontsize=14)

plt.subplot(2, 2, 3)
plt.plot(k, td_lin, 'bs-', label='linear')
plt.plot(k, td_closed, 'r--', linewidth=3, label='closed form', zorder=3)
plt.plot(k, td_predist, 'gd-', label='predistortion')
plt.grid(); plt.legend(fontsize=12)
plt.xlabel('code k', fontsize=14); plt.ylabel(r'$t_d$', fontsize=14)

plt.subplot(2, 2, 4)
plt.plot(k[:-1], np.diff(td_lin), 'bs-', label='linear')
plt.plot(k[:-1], np.diff(td_predist), 'gd-', label='predistortion')
plt.grid(); plt.legend(fontsize=12)
plt.xlabel('code k', fontsize=14); plt.ylabel(r'$\Delta t_d$', fontsize=14)

plt.show()
```








## PI static & dynamic linearity

> Wang, Zhaowen. *Efficient and High-Performance Clocking Circuits for High-Speed Data Links*. 2022. Columbia University, PhD dissertation. *Academic Commons*,[[https://academiccommons.columbia.edu/doi/10.7916/g3f1-4e71](https://academiccommons.columbia.edu/doi/10.7916/g3f1-4e71)]
>
> —, "Multi-Phase Clock Generation for Phase Interpolation With a Multi-Phase, Injection-Locked Ring Oscillator and a Quadrature DLL," in *IEEE Journal of Solid-State Circuits*, vol. 57, no. 6, pp. 1776-1787, June 2022, doi: 10.1109/JSSC.2021.3124486
>
> —, "A Very High Linearity Twin Phase Interpolator With a Low-Noise and Wideband Delta Quadrature DLL for High-Speed Data Link Clocking," in *IEEE Journal of Solid-State Circuits*, vol. 58, no. 4, pp. 1172-1184, April 2023 [[https://sci-hub.ru/10.1109/JSSC.2022.3197061](https://sci-hub.ru/10.1109/JSSC.2022.3197061)]



### sampling offset due to PI nonlinearity

> E. Monaco, G. Anzalone, G. Albasini, S. Erba, M. Bassi and A. Mazzanti, "A 2–11 GHz 7-Bit High-Linearity Phase Rotator Based on Wideband Injection-Locking Multi-Phase Generation for High-Speed Serial Links in 28-nm CMOS FDSOI," in *IEEE Journal of Solid-State Circuits*, vol. 52, no. 7, pp. 1739-1752, July 2017 [[https://sci-hub.jp/10.1109/JSSC.2017.2702742](https://sci-hub.jp/10.1109/JSSC.2017.2702742)]
>
> A. K. Mishra, Y. Li, P. Agarwal and S. Shekhar, "17.7 A 9b-Linear 14GHz Integrating-Mode Phase Interpolator in 5nm FinFET Process," *2022 IEEE International Solid-State Circuits Conference (ISSCC)*, San Francisco, CA, USA, 2022, pp. 1-3 [[https://sci-hub.jp/10.1109/ISSCC42614.2022.9731703](https://sci-hub.jp/10.1109/ISSCC42614.2022.9731703)]
>
> —, "Improving Linearity in CMOS Phase Interpolators," in *IEEE Journal of Solid-State Circuits*, vol. 58, no. 6, pp. 1623-1635, June 2023 [[https://sci-net.xyz/10.1109/JSSC.2023.3243305](https://sci-net.xyz/10.1109/JSSC.2023.3243305)]

**maximum deterministic jitter from the PI nonlinearity**
$$
\boxed{\color{red}|\text{DJ}| \leq  (1+\textcolor{gray}{|\text{DNL}_p|} + |\text{INL}_{pp}|)\times T_\text{LSB}}
$$
<span style="color:blue">The DNL contribution may be implicitly accounted for by $\text{INL}_{pp}$, as in *Wang JSSC 2023* and *Mishra JSSC 2023*</span>

![DJ_PI_DNL_INL_QN.drawio](pi-cdr/DJ_PI_DNL_INL_QN.drawio.svg)



<span style="color:white; background-color:black">**Monaco JSSC2017**</span>

![image-20261206090715688](pi-cdr/image-20261206090715688.png)
$$
|\text{DJ}| \leq  (1+\mathbf{\textcolor{gray}{|\text{DNL}_p|}} + |\text{INL}_{pp}|)\times T_\text{LSB}
$$




<span style="color:white; background-color:black">**Wang JSSC2022 & 2022 PhD dissertation**</span>

![image-20261206094621756](pi-cdr/image-20261206094621756.png)
$$
|\text{DJ}| \leq  (1+\mathbf{\textcolor{gray}{|\text{DNL}_p|}} + |\text{INL}_{pp}|)\times T_\text{LSB}
$$

<span style="color:white; background-color:black">**Wang JSSC2023**</span>

![image-20261206091028650](pi-cdr/image-20261206091028650.png)
$$
|\text{DJ}| \leq  (1+\cancel{\textcolor{gray}{|\text{DNL}_p|}} + |\text{INL}_{pp}|)\times T_\text{LSB}
$$

<span style="color:blue">$\text{DNL}$ is absorded into $\text{INL}_{pp}$</span>




<span style="color:white; background-color:black">**Mishra ISSCC2022**</span>

![image-20261206095709891](pi-cdr/image-20261206095709891.png)
$$
|\text{DJ}| \leq  (1+\mathbf{\textcolor{gray}{|\text{DNL}_p|}} + |\text{INL}_{pp}|)\times T_\text{LSB}
$$



<span style="color:white; background-color:black">**Mishra JSSC2023**</span>

![image-20261206100408049](pi-cdr/image-20261206100408049.png)
$$
|\text{DJ}| \leq  (1+\cancel{\textcolor{gray}{|\text{DNL}_p|}} + |\text{INL}_{pp}|)\times T_\text{LSB}
$$



### PI rotation for Frequency Shifting

![image-20260919083229868](pi-cdr/image-20260919083229868.png)

At a fixed update rate $f_m$, advancing one PI code per update completes a full rotation in $2^N$ updates, so the <span style="background-color:yellow">equivalent DCO gain $K_{f,PI}$ is independent of the nominal clock period $T_o$</span>
$$
K_{f,PI} = \frac{1/2^N}{T_m/T_o}\cdot \frac{1}{T_o} = \frac{f_m}{2^N}
$$
![pi-code.drawio](pi-cdr/pi-code.drawio.svg)

---

<span style="color:white; background-color:black">**For DCO**</span>
$$
K_{f,DCO} = \frac{K_T}{T_o}\cdot \frac{1}{T_o} = \frac{K_T}{T_o^2}
$$


---

![image-2026-10-13_12-46](pi-cdr/image-2026-10-13_12-46.png)



## PI vs. PLL based CDR

> PCI Express Jitter Modeling Revision 1.0RD July 14, 2004

![image-20250816121744921](pi-cdr/image-20250816121744921.png)

![image-20260602202522018](pi-cdr/image-20260602202522018.png)
$$
H_1 - \left[H_1(1-H_3) + H_2H_3\right] = (H_1-H_2)H_3
$$



## PI INL/DNL simulation

*TODO* &#128197;



## reference

Cortiula A, Menin D, Bandiziol A, Driussi F, Palestri P. Modeling of Phase-Interpolator-Based Clock and Data Recovery for High-Speed PAM-4 Serial Interfaces. *Electronics*. 2025; [[https://www.mdpi.com/2079-9292/14/10/1979](https://www.mdpi.com/2079-9292/14/10/1979)]

G. Souliotis, A. Tsimpos and S. Vlassis, "Phase Interpolator-Based Clock and Data Recovery With Jitter Optimization," in *IEEE Open Journal of Circuits and Systems*, vol. 4, pp. 203-217, 2023 [[https://ieeexplore.ieee.org/document/10184121](https://ieeexplore.ieee.org/document/10184121)]

T. Chan Carusone, T. O. Dickson, S. Palermo, S. Shekhar and M. Mansuri, "Modern Wireline Transceivers," in IEEE Journal of Solid-State Circuits, vol. 61, no. 2, pp. 395-422, Feb. 2026 [[https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11311714](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11311714)]

CHUNG-CHUN (CC) CHEN, *Why Phase Interpolator Based CDR?* [[https://youtu.be/FkoJwnAYbMs](https://youtu.be/FkoJwnAYbMs)]

—, *Why High Linearity Phase Interpolator with Low Power?* [[https://youtu.be/II9vQPH8MNM](https://youtu.be/II9vQPH8MNM)]

—, *Why Not A Voltage Mode or A Current Mode Phase Interpolator?* [[https://youtu.be/1vrBgDNTOMA](https://youtu.be/1vrBgDNTOMA)]

—, *Why An Integrating Mode Phase Interpolator?* [[https://youtu.be/VEkM8ZEcYnc](https://youtu.be/VEkM8ZEcYnc)]

—, *Why High-Speed Integrating Mode Phase Interpolator, IMPI?* [[https://youtu.be/6197voGpOek](https://youtu.be/6197voGpOek)]

rfinsights, phase rotator in serdes - every major topology, explained [[https://www.rfinsights.com/synthesizer/phase-rotator/](https://www.rfinsights.com/synthesizer/phase-rotator/)]