---
title: Digital Delta-Sigma Modulators (DDSM)
date: 2024-09-09 18:54:55
tags:
categories:
- dsp
mathjax: true
---

![ddsm_single_quantizer_vs_mash](ddsm/ddsm_single_quantizer_vs_mash.svg)

The DDSM performs **integer arithmetic** (equivalently, fixed-point with the binary point at the LSB) to realize a fractional value.

![image-20250906072230725](ddsm/image-20250906072230725.png)

![image-20250906072050727](ddsm/image-20250906072050727.png)

![image-20250906171710938](ddsm/image-20250906171710938.png)

## linearized model

> ***Noise Cancellation Network***

![image-20260602071603557](ddsm/image-20260602071603557.png)

![image-20260911213529659](ddsm/image-20260911213529659.png)$$\begin{align}
v[n] = \{0,1,2,...,M-1\} &\quad\Longrightarrow\quad  y[n] = 0 \quad\Longrightarrow\quad  e_q[n] = \{0, -\frac{1}{M},-\frac{2}{M},...,-\frac{M-1}{M}\} \\
v[n] = \{M,M+1,M2,...,2M-1\} &\quad\Longrightarrow\quad  y[n] = 1 \quad\Longrightarrow\quad  e_q[n] = \{0, -\frac{1}{M},-\frac{2}{M},...,-\frac{M-1}{M}\}
\end{align}$$

> ![image-20250823232924985](ddsm/image-20250823232924985.png)
>
> $(1 − z^{−1})^3$

For the three stages of the MASH 1-1-1 DDSM

![image-20250823232212295](ddsm/image-20250823232212295.png)

---

***1st order DDSM (digital accumulator)***

![image-20250604000323199](ddsm/image-20250604000323199.png)

assuming $n_0=2$

| $x[n]+s[n]$ | $v$   | $e[n]$ | $c[n]$, y |
| ----------- | ----- | ------ | --------- |
| 0\|00       | 0     | 0      | 0         |
| 0\|01       | 1     | 1      | 0         |
| 0\|10       | 2     | 2      | 0         |
| 0\|11       | 3     | 3      | 0         |
| 1\|00       | **4** | 0      | 1         |
| 1\|01       | 5     | 1      | 1         |
| 1\|10       | 6     | 2      | 1         |
| 1\|11       | 7     | 3      | 1         |

yield $M=2^{n_0}=4$



***2nd order DDSM***

![image-20250601170123635](ddsm/image-20250601170123635.png)

In $z$-domain
$$
\left\{(A + D - Y)\frac{z^{-1}}{1-z^{-1}} - 2Y \right\}\frac{z^{-1}}{1-z^{-1}} + Q = Y
$$
That is
$$
Y = A z^{-2} + Dz^{-2} + Q(1-z^{-1})^2
$$
In time domain
$$\begin{align}
y[n] &= \alpha[n-2] + d[n-2] +  q[n]-2q[n-1]+q[n-2] \\
&= \alpha + d[n-2] + q[n]-2q[n-1]+q[n-2]
\end{align}$$






## LSB Dither

![image-20250905064118796](ddsm/image-20250905064118796.png)

![image-20250905064139686](ddsm/image-20250905064139686.png)



---

![image-20250905065402176](ddsm/image-20250905065402176.png)

??  ***integer valued impulse responses***

> S. Pamarti, J. Welz and I. Galton, "Statistics of the Quantization Noise in 1-Bit Dithered Single-Quantizer Digital Delta–Sigma Modulators," in *IEEE Transactions on Circuits and Systems I: Regular Papers*, vol. 54, no. 3, pp. 492-503, March 2007 [[pdf](https://ispg.ucsd.edu/wordpress/wp-content/uploads/2017/05/2007-TCASI-S.-Pamarti-Statistics-of-the-Quantization-Noise-in-1-Bit-Dithered-Single-Quantizer-Digital-Delta-Sigma-Modulators.pdf)]







##   DSM stability

![image-20250908213730155](ddsm/image-20250908213730155.png)

![image-20250908213849546](ddsm/image-20250908213849546.png)

![image-20250913161933338](ddsm/image-20250913161933338.png)

### accumulator wordlength

> Z. Ye and M. P. Kennedy, "Hardware Reduction in Digital Delta–Sigma Modulators Via Error Masking—Part II: SQ-DDSM," in *IEEE Transactions on Circuits and Systems II: Express Briefs*, vol. 56, no. 2, pp. 112-116, Feb. 2009 [[https://sci-hub.se/10.1109/TCSII.2008.2010188](https://sci-hub.se/10.1109/TCSII.2008.2010188)]
>
> —, "Hardware Reduction in Digital Delta-Sigma Modulators Via Error Masking - Part I: MASH DDSM," in *IEEE Transactions on Circuits and Systems I: Regular Papers*, vol. 56, no. 4, pp. 714-726, April 2009 [[https://sci-hub.se/10.1109/TCSI.2008.2003383](https://sci-hub.se/10.1109/TCSI.2008.2003383)]

![image-20250906134655253](ddsm/image-20250906134655253.png)

### Truncation DAC

> ***accumulator is implicit quantizer***

![image-20241022204239594](ddsm/image-20241022204239594.png)

with $\frac{y}{2^{m_2}} + q= v$,  where $v = \lfloor\frac{y}{2^{m_2}}\rfloor$

$$
\left\{ \begin{array}{cl}
Y + 2^{m_2} Q &= 2^{m_2}V   \\
U - z^{-1}2^{m_2}Q &= Y
\end{array} \right.
$$

The STF & NTF is shown as below
$$
V = \frac{1}{2^{m_2}}U + (1-z^{-1})Q
$$

To avoid accumulator overflow, ***stable input range is only of a fraction of the full scale*** ( $2^{m_1+m_2}-1$)
$$
u \leq 2^{m_1+m_2} - 2^{m_2}
$$

```python
m1 = 2  # MSBs
m2 = 4  # LSBs

ymax = 2**(m1 + m2)
umax = 2**(m1 + m2) - 2**m2     # int(m1*'1'+m2*'0', 2)
# format(48, '06b')
# Out[4]: '110000'

u = 48
assert u <= umax

ylist = [0]; vlist = [0]
elist = []; outlist = []

Niter = 2**10
for _ in range(Niter):
    ecur = vlist[-1] - ylist[-1]
    elist.append(ecur)
    ycur = (u - ecur)
    assert ycur < ymax, print(ycur)
    ylist.append(ycur)
    ycur_bin = format(ycur, f'0{m1+m2}b')
    vcur = int(ycur_bin[:-m2]+'0'*m2, 2)
    vlist.append(vcur)
    outlist.append(int(ycur_bin[:-m2], 2))

print(vlist); print(ylist)
print(sum(vlist)/len(vlist)); print(sum(outlist)/len(outlist)*2**m2)
```

---

![acc-wordlength.drawio](ddsm/acc-wordlength.drawio.svg)

A conservative sufficient condition for avoiding accumulator overflow is

$$
\log_2(2^k + 2^{N-m}) \leq N
$$

Thus
$$
N \ge k - \log_2(1 - \frac{1}{2^m}) = k+m -\log_2(2^m-1)
$$

For an integer quantizer width $m\geq 1$,
$$
k < k - \log_2(1 - \frac{1}{2^m}) \leq k + 1
$$
The minimum integer $N$ satisfying this bound is
$$
N_{\min}=\left\lceil k-\log_2(1-2^{-m})\right\rceil=k+1.
$$

> In the above Temes's slides, $N = m_1+m_2$ and $m=m_1$, we have
> $$
> 2^k \leq 2^{m_1+m_2}\cdot (1-\frac{1}{2^{m_1}}) = 2^{m_1+m_2} - 2^{m_2}
> $$

Thus, this bound requires one guard bit beyond the $k$-bit input width, independent of $m$.
For a single-bit quantizer ($m=1$), the guard bit is the adder carry-out.



## DSM Order & Output Range

> 7.4.1 Delta-Sigma Modulator [[https://iic-jku.github.io/radio-frequency-integrated-circuits/rfic.html#sec-pll-delta-sigma](https://iic-jku.github.io/radio-frequency-integrated-circuits/rfic.html#sec-pll-delta-sigma)]
>

![image-20260307120539781](ddsm/image-20260307120539781.png)

![image-20260307120745402](ddsm/image-20260307120745402.png)

![image-20261129211247787](ddsm/image-20261129211247787.png)



## Fractional-N PLL

> S. Pamarti, J. Welz and I. Galton, "Statistics of the Quantization Noise in 1-Bit Dithered Single-Quantizer Digital Delta–Sigma Modulators," in *IEEE Transactions on Circuits and Systems I: Regular Papers*, vol. 54, no. 3, pp. 492-503, March 2007 [[https://ispg.ucsd.edu/wordpress/wp-content/uploads/2017/05/2007-TCASI-S.-Pamarti-Statistics-of-the-Quantization-Noise-in-1-Bit-Dithered-Single-Quantizer-Digital-Delta-Sigma-Modulators.pdf](https://ispg.ucsd.edu/wordpress/wp-content/uploads/2017/05/2007-TCASI-S.-Pamarti-Statistics-of-the-Quantization-Noise-in-1-Bit-Dithered-Single-Quantizer-Digital-Delta-Sigma-Modulators.pdf)]
>
> —. "LSB Dithering in MASH Delta–Sigma D/A Converters," in *IEEE Transactions on Circuits and Systems I: Regular Papers*, vol. 54, no. 4, pp. 779-790, April 2007 [[https://sci-hub.se/10.1109/TCSI.2006.888780](https://sci-hub.se/10.1109/TCSI.2006.888780)]
>
> —. CICC 2020 ES2-2: Basics of Closed- and Open-Loop Fractional Frequency Synthesis [[https://youtu.be/t1TY-D95CY8](https://youtu.be/t1TY-D95CY8)]
>
> Ian Galton. Delta-Sigma Fractional-N Phase-Locked Loops [[https://ispg.ucsd.edu/wordpress/wp-content/uploads/2022/10/fnpll_ieee_tutorial_2003_corrected.pdf](https://ispg.ucsd.edu/wordpress/wp-content/uploads/2022/10/fnpll_ieee_tutorial_2003_corrected.pdf)]
>
> —. ISSCC 2010 SC3: Fractional-N PLLs
>
> —. “Delta-Sigma Fractional-N Phase-Locked Loops.” (2003)
>
> Mike Shuo-Wei Chen, ISSCC 2020 T6: Digital Fractional-N Phase Locked Loop Design

![image-20250824103717743](ddsm/image-20250824103717743.png)

![image-20250824103933652](ddsm/image-20250824103933652.png)



### Accumulated Quantization Error (AQE)

![image-20250824221530772](ddsm/image-20250824221530772.png)
$$
(N+\alpha)T_{PLL}  - \tau[n-1] +\tau[n] =  (N+y[n])T_{PLL}
$$

i.e.
$$
\tau[n] = \tau[n-1] + (y[n] - \alpha)T_{PLL}
$$

where $\tau[n] = t_{v_{DIV}} -  t_{v_{DIV}, desired}$

![image-20250824221741018](ddsm/image-20250824221741018.png)

---

> Y. Zhang *et al*., "A Fractional- N PLL With Space–Time Averaging for Quantization Noise Reduction," in *IEEE Journal of Solid-State Circuits*, vol. 55, no. 3, pp. 602-614, March 2020, [[pdf](https://labs.engineering.asu.edu/mixedsignals/wp-content/uploads/sites/58/2020/04/PLL_JSSC_2020.pdf)]

![image-20260319212257566](ddsm/image-20260319212257566.png)

![image-20260319212741334](ddsm/image-20260319212741334.png)

---

> X. Wang and M. P. Kennedy, "Unified Analysis of Digital Δ-Σ Modulators (DDSMs) for Fractional-N Frequency Synthesis—Introducing the PASS Family of DDSMs Featuring Independent Shaping of the Probability Density and Spectral Envelope," in IEEE Transactions on Circuits and Systems I: Regular Papers [[link](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11436020)]
>
> X. Wang and M. P. Kennedy, "Performance Limits of Fractional-N Digital PLLs with Mid-Rise TDCs," 2023 18th Conference on Ph.D Research in Microelectronics and Electronics (PRIME), Valencia, Spain, 2023 [[link](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10161782)]

![image-20260319213514456](ddsm/image-20260319213514456.png)


### $\Delta\Sigma$ Noise in PLL

![image-20250824162417584](ddsm/image-20250824162417584.png)

![image-20250824183123922](ddsm/image-20250824183123922.png)

![image-20250824210526248](ddsm/image-20250824210526248.png)

---

![image-20251014070517171](ddsm/image-20251014070517171.png)

![ddsm_fracpll_zoh.drawio](ddsm/ddsm_fracpll_zoh.drawio.svg)

$$\begin{align}
S_\phi(f) &= \frac{1}{12F_{ref}}|1-z^{-1}|^{2L}\cdot \left|\frac{2\pi z_{-1}}{1-z^{-1}}\right|^2\cdot \frac{1}{T_{ref}^2} T_{ref}^2 \\
&= \frac{1}{12F_{ref}} |1-z^{-1}|^{2L-2} 4\pi^2
\end{align}$$

with $|1-z^{-1}| = |2\sin\frac{\pi f}{F_{ref}}|$

$$
S_\phi(f) = \frac{1}{12F_{ref}} \cdot \left|2\sin\frac{\pi f}{F_{ref}}\right|^{2(L-1)}\cdot 4\pi^2 = \frac{\pi^2}{3F_{ref}} \cdot \left|2\sin\frac{\pi f}{F_{ref}}\right|^{2(L-1)}
$$

---

---



> Jri Lee,【【鳌中堂笔记·抢先体验版】 锁相环08】[[bilibili link](https://www.bilibili.com/video/BV1wA7r6PEjq/?share_source=copy_web&vd_source=5a095c2d604a5d4392ea78fa2bbc7249)]

![image-20260607215611364](ddsm/image-20260607215611364.png)



![image-20260607215728273](ddsm/image-20260607215728273.png)

![image-20260607215746424](ddsm/image-20260607215746424.png)

![image-20260607215804072](ddsm/image-20260607215804072.png)![image-20260607215824057](ddsm/image-20260607215824057.png)







---

> 俞思辰, Analog and Digital PLL Phase Noise Model [[https://bbs.eetop.cn/thread-996183-1-1.html](https://bbs.eetop.cn/thread-996183-1-1.html)]

![image-20260619134758155](ddsm/image-20260619134758155.png)



### Frequency & Time-Domian Model for Q-noise

> metroidman, fractional N量化噪声对系统相位噪声的影响 两种分析方法 LTI频域法和时域采样DFT法 [[link](https://www.bilibili.com/video/BV1RCw4zREcJ/?share_source=copy_web&vd_source=5a095c2d604a5d4392ea78fa2bbc7249)]
>

***LTI Frequency domain model & analysis***

![image-20260505134611228](ddsm/image-20260505134611228.png)



![image-20260505104140230](ddsm/image-20260505104140230.png)


> **fcw**: **Frequency Control Word**

![image-20260505132857159](ddsm/image-20260505132857159.png)

> note
>
> $z=e^{j2\pi f \color{red}T_\text{ref}}$ — model's time tick is reference clock period
>
> $\frac{\Phi}{N}(z)$ — relationship between $\Phi$ and $N$

```matlab
% --- System Parameters ---
fref = 40e6;
fcw = 360.123;
kvco = 2 * pi * 300e6;

% Components
icp = 60e-6; C0 = 40e-12;
R1 = 14000; C1 = 360e-12;
R2 = 1000; C2 = 20e-12;

% --- Frequency Vector ---
f = logspace(2, 9, 1000);
s = 1i * 2 * pi * f;

% --- Loop Filter Transfer Function ---
num_lf = s .* R1 .* C1 + 1;
den_lf = (s.^3 .* R1 .* R2 .* C0 .* C1 .* C2 + ...
          s.^2 .* (R1.*C1.*C0 + R1.*C1.*C2 + R2.*C2.*C0 + R2.*C2.*C1) + ...
          s .* (C0 + C1 + C2));
loopfilter = num_lf ./ den_lf;

% --- Loop Gain and Noise Transfer Function ---
loopgain = (icp / (2*pi)) .* loopfilter .* (kvco ./ s) .* (1 / fcw);
hfra = (loopgain ./ (1 + loopgain)) .* 2*pi./(exp(s./fref) - 1) .* (1 - exp(-s./fref)).^3;

% --- Spectral Density calculation ---
sfra = 10 * log10((1 / (12 * fref)) .* abs(hfra).^2);

% --- Plot ---
semilogx(f, sfra, LineWidth=2);
ylim([-250, -100]); yticks(-250:10:-100);
grid on; xlabel('Frequency (Hz)'); ylabel('dB');
title('Quantization Noise Effects', FontSize=14);
```

![image-20260505161445944](ddsm/image-20260505161445944.png)

---

---

***Time domain model & DFT analysis***



![image-20260508010742912](ddsm/image-20260508010742912.png)



![image-20260505141430979](ddsm/image-20260505141430979.png)

> `Round` in `In[24]` is **redundant** and likely unnecessary for the logic to function
>
> $\phi$ and `phi` is frequency (cycles per second) instead of angular frequency (radians per second)

![image-20260507004159940](ddsm/image-20260507004159940.png)

![image-20260505134433533](ddsm/image-20260505134433533.png)





## $\Delta\Sigma$ DAC

### LPF (RC Filter)

> Neil Robertson, Model a Sigma-Delta DAC Plus RC Filter [[https://www.dsprelated.com/showarticle/1642.php](https://www.dsprelated.com/showarticle/1642.php)]



Sigma-delta digital-to-analog converters (SD DAC’s) are often used for *discrete-time signals* with *sample rate much higher than their bandwidth*

- Because of the high sample rate relative to signal bandwidth, ***a very simple DAC reconstruction filter* (*Analog lowpass filter*)** suffices, often just a *one-pole RC lowpass*

![image-20250616000829208](ddsm/image-20250616000829208.png)





```matlab
R= 4.7e3;                 % ohms resistor value
C= .01e-6;                % F capacitor value
fs= 1e6;                  % Hz DAC sample rate
% input signal
x= [zeros(1,20) .9*ones(1,200) .1*ones(1,200)];
% find output y of SD DAC and output y_filt of RC filter
[y,y_filt]= sd_dacRC(x,R,C,fs);

t = linspace(0,length(x)-1, length(x))*1/fs*1e3;
subplot(3,1,1)
plot(t, x, '.'); title('x'); grid on
subplot(3,1,2)
plot(t, y, '.'); title('y'); grid on
subplot(3,1,3)
plot(t, y_filt); title('y_{filt}'); xlabel('t(ms)'); grid on
```

![image-20250621223451691](ddsm/image-20250621223451691.png)



---

```matlab
% https://www.dsprelated.com/showarticle/1642.php
% Neil Robertson, Model a Sigma-Delta DAC Plus RC Filter

% function [y,y_filt] = sd_dacRC(x,R,C,fs)  2/5/24 Neil Robertson
% 1-bit sigma-delta DAC with RC filter
% Model does not include a zero-order hold.
%
% x = input signal vector, 0 <= x < 1
% R = series resistor value, Ohms.  Normally R > 1000 for 3.3 V logic.
% C = shunt capacitor value, Farads
% fs = sample frequency, Hz
% y = DAC output signal vector, y(n) = 0 or 1
% y_filt = RC filter output signal vector
%
function [y,y_filt] = sd_dacRC(x,R,C,fs)
N= length(x);
x= fix(x*2^16)/2^16;        % quantize x to 16 bits
%I 1-bit Sigma-delta DAC
s= [x(1) zeros(1,N-1)];
for n= 2:N
    u= x(n) + s(n-1);
    s(n)= mod(u,1);        % sum
    y(n)= fix(u);          % carry
end

%II One-pole RC filter model
% Matched z-Transform https://ocw.mit.edu/courses/2-161-signal-processing-continuous-and-discrete-fall-2008/cc00ac6d468dc9dcf2238fc1d1a194d4_lecture_19.pdf
Ts= 1/fs;
Wc= 1/(R*C);               % rad -3 dB frequency
fc= Wc/(2*pi);             % Hz -3 dB frequency
a1= -exp(-Wc*Ts);
b0= 1 + a1;                % numerator coefficient
a= [1 a1];                 % denominator coeffs
y_filt= filter(b0,a,y);    % filter the DAC's output signal y

```



### ZOH (Zero-Order Hold Models)

> Neil Robertson, DAC Zero-Order Hold Models [[https://www.dsprelated.com/showarticle/1627.php](https://www.dsprelated.com/showarticle/1627.php)]



![image-20250628204404959](ddsm/image-20250628204404959.png)

> The last D2C is in human vision, which connect discrete time $y(m)$ with line, implicitly

![image-20250628203216965](ddsm/image-20250628203216965.png)

### Sinc Corrector

> Neil Robertson, Design a DAC sinx/x Corrector [[https://www.dsprelated.com/showarticle/1191.php](https://www.dsprelated.com/showarticle/1191.php)]
>
> Dan Boschen. how to make CIC compensation filter [[https://dsp.stackexchange.com/a/31596/59253](https://dsp.stackexchange.com/a/31596/59253)]
>
> —. Core Building Blocks for Software Defined Radio (SDR): DDC, DUC, NCO) [[https://lnkd.in/p/e2MtC9QK](https://lnkd.in/p/e2MtC9QK)]
>
> Equalizing Techniques Flatten DAC Frequency Response [[https://www.analog.com/en/resources/technical-articles/equalizing-techniques-flatten-dac-frequency-response.html](https://www.analog.com/en/resources/technical-articles/equalizing-techniques-flatten-dac-frequency-response.html)]

aka. ***Inverse Sinc Compensation***

*TODO* &#128197;

![img](ddsm/figure%202_13891.png)




### OSR & NS

***maximum output signal 22kHz***

![image-20250906195627446](ddsm/image-20250906195627446.png)

$$SNR = 16\times 6.02 + 1.76 =  98.08$$

![image-20250906200230380](ddsm/image-20250906200230380.png)

---

![image-20250906205517957](ddsm/image-20250906205517957.png)

```matlab
OSR = 5.65e6/(2*22e3);
Nin = 16;
Nout = 1;

SNR_in = 6.02*Nin + 1.76;

SNR_ds = 6.02*Nout + 1.76 - 10*log10(pi^4/5) + 50*log10(OSR);

QN_in = 1/10^(SNR_in/10);
QN_ds = 1/10^(SNR_ds/10);

SNR_out = 10*log10(1/(QN_in + QN_ds));
```

![image-20250906205622949](ddsm/image-20250906205622949.png)

---

> Y. Liu, J. Gao and X. Yang, "24-bit low-power low-cost digital audio sigma-delta DAC," in Tsinghua Science and Technology, vol. 16, no. 1, pp. 74-82, Feb. 2011 [[https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6077939](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6077939)]

![image-20250922224650348](ddsm/image-20250922224650348.png)


```matlab
snr_if = 144;
snr_ds = 135;
snr_ana = 95;

n_if = 1/10^(snr_if/10);
n_ds = 1/10^(snr_ds/10);
n_ana = 1/10^(snr_ana/10);

snr_tot = 10*log10(1/(n_if + n_ds + n_ana))

%
% snr_tot =
%
%    94.9995
```



## MASH 1-1-1

> J. W. M. Rogers, F. F. Dai, M. S. Cavin and D. G. Rahn, "A multiband /spl Delta//spl Sigma/ fractional-N frequency synthesizer for a MIMO WLAN transceiver RFIC," in *IEEE Journal of Solid-State Circuits*, vol. 40, no. 3, pp. 678-689, March 2005 [[https://sci-hub.se/10.1109/JSSC.2005.843604](https://sci-hub.se/10.1109/JSSC.2005.843604)]



![image-20260904225009193](ddsm/image-20260904225009193.png)

---

***(a) a fractional accumulator, and (b) a triple-loop $\Delta\Sigma$ accumulator for $N(z) = 100 + 1/32$***

> $n=5$

![image-20250927091310965](ddsm/image-20250927091310965.png)

![image-20250926205608397](ddsm/image-20250926205608397.png)

```python
import numpy as np
import matplotlib.pyplot as plt
import scipy.fft as fft
import scipy.signal.windows as windows

def acc_nbit(din, nbit=5, ncycles=2**10):
    mod = 2**nbit
    acc = 0
    eq = 0
    colist = []
    eqlist = []
    for i in range(ncycles):
        acc = din[i] + eq
        eq = acc % mod
        #print(acc, eq)
        co_tmp = int(acc >= mod)
        colist.append(co_tmp)
        eqlist.append(eq)
    return colist, eqlist

Ncyl = 2**16
cin1 = [1]*Ncyl

c1,eq1 = acc_nbit(cin1, ncycles=Ncyl)
cin2 = [0,*eq1[:-1]]
#cin2 = eq1

c2,eq2 = acc_nbit(cin2, ncycles=Ncyl)
cin3 = [0,*eq2[:-1]]
#cin3 =  eq2

c3,eq3 = acc_nbit(cin3, ncycles=Ncyl)

ctot = []

for i in range(2, Ncyl):
    # C1(z) + (1 − z^−1)C2(z) + (1 − z^−1)^2 C3(z)
    ctot_cur = c1[i] + c2[i]-c2[i-1] + c3[i]-2*c3[i-1] + c3[i-2]
    ctot.append(ctot_cur)

print(sum(c1)/len(c1))      # 0.03125
print(sum(ctot)/len(ctot))  # 0.03128147221289712

plt.figure(figsize=(20,8))
plt.subplot(1,2,1)
plt.plot(c1[:200], 'o-', label='c1')
plt.legend(loc='upper left'); plt.grid(True)
plt.subplot(1,2,2)
plt.plot(ctot[:200], 'o-', label='ctot')
plt.legend(loc='upper left'); plt.grid(True)


Ntot = int(2**np.floor(np.log2(len(ctot))))
c1_4fft = np.array(c1[:Ntot])
ctot_4fft = np.array(ctot[:Ntot])
whann = windows.hann(Ntot)
Y_c1 = abs(fft.rfft(c1_4fft*whann))/sum(whann)
Y_ctot = abs(fft.rfft(ctot_4fft*whann))/sum(whann)

print(Y_c1[0])      # 0.031250000002717625
print(Y_ctot[0])    # 0.031249999999526525

plt.figure(figsize=(20,8))
plt.subplot(2, 1, 1)
_, stemlines, _ = plt.stem(Y_c1, markerfmt=" ", label='c1')
plt.setp(stemlines, 'linewidth', 4)
plt.ylim([0,0.04]); plt.grid(True); plt.legend(loc='upper left')
plt.subplot(2, 1, 2)
_, stemlines, _ = plt.stem(Y_ctot, markerfmt=" ", label='ctot')
plt.setp(stemlines, 'linewidth', 4)
plt.ylim([0,0.04]); plt.grid(True); plt.legend(loc='upper left')

plt.show()
```



---

> Harald Pretl, Radio-Frequency Integrated Circuits. 7.4 Fractional-N PLL [[note](https://iic-jku.github.io/radio-frequency-integrated-circuits/rfic.html#sec-pll-frac-n)] [[MASH Modulator (3rd Order) code](https://iic-jku.github.io/radio-frequency-integrated-circuits/content/pll/delta_sigma_modulator-preview.html)] [[github link](https://github.com/iic-jku/radio-frequency-integrated-circuits/blob/d3ef0c6f682c47eb8a9a9bc487aed8c437243680/content/pll/delta_sigma_modulator.ipynb)]

3rd order MASH (1-1-1) modulator that converts a constant input value **(0-1)** into a multi-bit sequence

![image-20260307140247849](ddsm/image-20260307140247849.png)

for this unipolar 1-bit implementation, the valid instantaneous input is:

$$
\boxed{0 \le x \le 1}
$$
At each stage, the accumulator is quantized to `0` or `1`, leaving the remainder:
$$
e_i = \text{accumulator}_i-y_i,\qquad 0\le e_i<1
$$


```python
# Parameters
input_value = 0.125  # Constant input (0-1)
sequence_length = 2**15  # Length of sequence
display_samples = 100  # Number of samples to display in time plot
dither_seed = 0  # RNG seed for reproducible dithering (None for random)

# Dithering configurations to compare
dither_amplitude_no_dither = 0.0  # No dithering
dither_amplitude_with_dither = 0.000001  # With dithering


# Stage 1: 1st order modulator with input signal
self.integrator1 += input_value
y1 = 1 if self.integrator1 >= 1.0 else 0
e1 = self.integrator1 - y1  # Quantization error
self.integrator1 = e1  # Store error for next iteration

# Stage 2: 1st order modulator fed with quantization error from stage 1
self.integrator2 += e1
y2 = 1 if self.integrator2 >= 1.0 else 0
e2 = self.integrator2 - y2
self.integrator2 = e2

# Stage 3: 1st order modulator fed with quantization error from stage 2
self.integrator3 += e2
y3 = 1 if self.integrator3 >= 1.0 else 0
e3 = self.integrator3 - y3
self.integrator3 = e3

# Digital noise cancellation logic for MASH 1-1-1
# Output = Y1 + (1-z^-1)*Y2 + (1-z^-1)^2*Y3
# Expanding (1-z^-1)^2 = 1 - 2*z^-1 + z^-2:
# Output = Y1 + Y2 - Y2[z^-1] + Y3 - 2*Y3[z^-1] + Y3[z^-2]

combined = y1 + (y2 - self.y2_prev) + (y3 - 2*self.y3_prev + self.y3_prev2)
```



```python
for i in range(length):
    dither = rng.uniform(-dither_amplitude, dither_amplitude) if dither_amplitude > 0 else 0.0
    combined, y1, y2, y3 = self.step(input_value + dither)
    combined_output[i] = combined
    y1_output[i] = y1
    y2_output[i] = y2
    y3_output[i] = y3
```



```python
# Plot 2: Frequency spectrum (with dither)
ax2 = plt.subplot(1, 2, 2)
N = len(mash_combined_with_dither)
fft_freq = np.fft.fftfreq(N)
pos_freq = fft_freq >= 0
fft_no = np.fft.fft(mash_combined_with_dither)
psd_no = 20 * np.log10(np.abs(fft_no) / N + 1e-12)
```

![fig-mash-dither](ddsm/fig-mash-dither-1772863879951-5.png)

---

> metroidman, 用Simulink Excel Mathematica三种不同工具从零搭建3阶ΣΔ调制器并进行时域和频率分析 [[link](https://www.bilibili.com/video/BV1cAFFzHERD/?share_source=copy_web&vd_source=5a095c2d604a5d4392ea78fa2bbc7249)]

<span style="color:white; background-color:black">output-feedback MASH 1-1-1 DDSM</span>





***Simulink***

for a fractional frequency-control word:

$$
\mathrm{FCW} = \underbrace{\lfloor\mathrm{FCW}\rfloor}_{\text{integer}} + \underbrace{x}_{\text{fractional}}
$$

with the fractional part entering the MASH and the integer part added back at the output.

![image-20260506224056912](ddsm/image-20260506224056912.png)



Each stage contains an accumulator

$$
H(z)=\frac{1}{1-z^{-1}}
$$

followed by a quantizer (`floor`), and the **quantizer output is fed back** around the accumulator. That is why it is called **output-feedback**

For the three stages, using your labels, the quantization errors are approximately

$$\begin{align}
q_1&=u_1-y_1\\
q_2&=u_2-y_2\\
q_3&=u_3-y_3
\end{align}$$

The important MASH feature is that the quantization error of one stage drives the next stage:

$$
q_1 \rightarrow \text{stage 2}, \qquad q_2 \rightarrow \text{stage 3}
$$

At the top, the blocks labeled

$$
\frac{z-1}{z}=1-z^{-1}
$$

form the **digital noise-cancellation network**. Ignoring sign-convention differences, the MASH output has the standard form

$$
\boxed{ y_{\mathrm{MASH}} = y_1 + (1-z^{-1})y_2 + (1-z^{-1})^2y_3 }
$$

so that the first- and second-stage quantization errors cancel, leaving the third-stage error shaped by

$$
\boxed{ (1-z^{-1})^3}
$$

**with the usual additive quantizer-noise convention**, your $q_1,q_2,q_3$ are the **negative of the quantization errors**



***Excel***

The table is consistent with the labels in your Simulink diagram

![image-20260505164717508](ddsm/image-20260505164717508.png)

***Mathematica***

![image-20260507002107990](ddsm/image-20260507002107990.png)

The code `fcwit = Table[fcwi[i], {i, 9999}];` is the command that actually **runs the simulation** for a set duration.

Here is the breakdown of what is happening:

- **`Table[..., {i, 9999}]`**: This creates a list by repeating an operation 9,999 times. It acts like a `for` loop in other programming languages.
- **`fcwi[i]`**: This calls the function you defined earlier. For every value of `i` from 1 to 9,999, it calculates the instantaneous integer division ratio produced by the MASH modulator.
- **`fcwit = ...`**: It stores all 9,999 results into a single long list (an array) named `fcwit`.
- **`;` (Semicolon)**: This is important—it suppresses the output. Without it, Mathematica would print all 9,999 numbers on your screen, which would be a huge mess!



---

![image-20260906142413731](ddsm/image-20260906142413731.png)

For each first-order stage,
$$
\begin{aligned}
y_1 &=z^{-1}x+(1-z^{-1})q_1\\
y_2 &=-z^{-1}q_1+(1-z^{-1})q_2\\
y_3 &=-z^{-1}q_2+(1-z^{-1})q_3
\end{aligned}
$$
The error-cancellation network is
$$
y=z^{-2}y_1 +z^{-1}(1-z^{-1})y_2 +(1-z^{-1})^2y_3
$$
Substitute:
$$
\begin{aligned}
y ={}&z^{-2}\left[z^{-1}x+(1-z^{-1})q_1\right] \\
&+z^{-1}(1-z^{-1}) \left[-z^{-1}q_1+(1-z^{-1})q_2\right]\\
&+(1-z^{-1})^2 \left[-z^{-1}q_2+(1-z^{-1})q_3\right]
\end{aligned}
$$
Now $q_1$ cancels:
$$
z^{-2}(1-z^{-1})q_1 -z^{-2}(1-z^{-1})q_1=0
$$
And $q_2$ cancels:
$$
z^{-1}(1-z^{-1})^2q_2 -z^{-1}(1-z^{-1})^2q_2=0
$$
What remains is
$$
\boxed{ y=z^{-3}x+(1-z^{-1})^3\textcolor{red}{q_3} }
$$
Only the last stage's quantization error survives — that is the defining property of a MASH.

![image-20260904224324472](ddsm/image-20260904224324472.png)

- Fig. 3.10 style (**delaying integrators**): <span style="background-color:yellow">**delays are mandator**y, $H_1=z^{-2}$ minimum</span>
- **non-delaying accumulators** style (**STF = 1**): <span style="background-color:yellow">no delays needed</span>

So, in short:
$$
\boxed{\text{The delays are necessary in Fig. 3.10, but not universally necessary for MASH 1-1-1}}
$$
They compensate for the one-cycle STF delay introduced by each $\frac{z^{-1}}{1-z^{-1}}$ stage.

| Realization    | First-order accumulator/integrator                       | Cancellation                                                 |
| -------------- | -------------------------------------------------------- | ------------------------------------------------------------ |
| Fig. 3.10      | $\displaystyle \frac{\textcolor{red}{z^{-1}}}{1-z^{-1}}$ | $\displaystyle z^{-2}Y_1+z^{-1}(1-z^{-1})Y_2+(1-z^{-1})^2Y_3$ |
| Fig. 9.18/9.21 | $\displaystyle \frac{1}{1-z^{-1}}$ / carry-based timing  | $\displaystyle C_1+(1-z^{-1})C_2+(1-z^{-1})^2C_3$            |

![image-20261112205321619](ddsm/image-20261112205321619.png)



From Eq. (9.47),
$$
N_{\text{frac}}[k] = C_1[k] +(1-z^{-1})C_2[k] +(1-z^{-1})^2 C_3[k]
$$
or
$$
N_{\text{frac}}[k] = C_1[k] +\big(C_2[k]-C_2[k-1]\big) +\big(C_3[k]-2C_3[k-1]+C_3[k-2]\big)
$$
Since each carry is one bit,
$$
C_i[k]\in\{0,1\}
$$
Therefore,
$$
C_1\in[0,1],\qquad (1-z^{-1})C_2\in[-1,1]
$$
and
$$
(1-z^{-1})^2C_3\in[-2,2]
$$
So the worst-case sum is
$$
\boxed{-3\le N_{\text{frac}}\le 4}
$$
A 3-bit two's-complement number only represents
$$
\boxed{-4,\ldots,+3}
$$
so it cannot represent $+4$. Therefore that implementation uses 4 bits:
$$
\boxed{\text{signed }[-3,+4]\Rightarrow 4\text{ bits}}
$$
whereas Fig. 3.14 uses
$$
\boxed{\text{8 encoded levels}\Rightarrow 3\text{ bits}}
$$
So the distinction is:
$$
\boxed{ \begin{array}{ll} 3\text{ bits} & \text{enough to encode the 8 possible levels with special coding},\\[2mm] 4\text{ bits} & \text{needed for straightforward signed two's-complement arithmetic.} \end{array}}
$$


So there is no fundamental disagreement:
$$
\boxed{ \begin{array}{c} \text{Fig. 9.21: signed arithmetic representation} \rightarrow 4\text{ bits}\\[2mm] \text{Fig. 3.14: encoded divider-selection word} \rightarrow 3\text{ bits} \end{array}}
$$

The important fact is that a MASH 1-1-1 only needs to select **8 divider levels**; therefore the final divider control can indeed be implemented with **3 physical bits**.



## MASH structures

> MASH 1-1-1 DDSM — output feedback vs error feedback [[https://github.com/raytroop/mash_of_ef_int](https://github.com/raytroop/mash_of_ef_int)]



<span style="color:white; background-color:black">Output-feedback (OF)</span>

![mash_circuits-1 Output feedback – mash_of().drawio](ddsm/mash_circuits-1%20Output%20feedback%20%E2%80%93%20mash_of().drawio.svg)

> ![image-20260506224056912](ddsm/image-20260506224056912.png)



<span style="color:white; background-color:black">Error-feedback (EF), non-pipelined</span>

![mash_circuits-2 Error feedback – mash_ef().drawio](ddsm/mash_circuits-2%20Error%20feedback%20%E2%80%93%20mash_ef().drawio.svg)



<span style="color:white; background-color:black">Error-feedback (EF), pipelined</span>

![mash_circuits-3 Error feedback, pipelined – mash_ef(pipelined).drawio](ddsm/mash_circuits-3%20Error%20feedback,%20pipelined%20%E2%80%93%20mash_ef(pipelined).drawio.svg)



In a MASH 1-1-1, <span style="color:blue">**pipelined**</span> means registers are inserted between the three stages.

At clock $n$:

- **Non-pipelined:** Stage 2 uses Stage 1’s newly computed residue from clock $n$; Stage 3 similarly uses Stage 2’s new residue.
- **Pipelined:** Stage 2 uses Stage 1’s residue from clock $n-1$, and Stage 3 uses Stage 2’s residue from clock $n-1$

This allows all stages to **operate concurrently on different samples, shortening the hardware critical path**. The tradeoff is two clocks of latency, although throughput remains one output per clock after startup

The noise-cancellation outputs must therefore be realigned:

$$
\boxed{y_1[n-2],\qquad y_2[n-1],\qquad y_3[n]}
$$



<span style="color:white; background-color:black">Output-feedback (OF), Exact integer model</span>

![mash_circuits-4 Output feedback, integer – mash_of_int().drawio](ddsm/mash_circuits-4%20Output%20feedback,%20integer%20%E2%80%93%20mash_of_int().drawio.svg)

The models add the integer part, so the average of `out` is $\text{ip} + k/M$, not $k/M$ alone. Call `mash_of_int(k, M, 0, …)` with $ip = 0$ and the average is exactly $k/M$
$$
\boxed{\operatorname{mean}(\text{out}) \to \text{integer}+\frac{k}{M}}
$$



```python
def mash_ef_int(k, M, integer, n_samples, r_init=(0, 0, 0)):
    r = list(r_init)
    ncl_y3_prev = ncl_s_prev = 0
    out, carries, residues = [], [], []
    for _ in range(n_samples):
        stage_in = k
        y = [0, 0, 0]
        for i in range(3):
            a = r[i] + stage_in
            y[i] = a // M
            r[i] = a - M * y[i]
            stage_in = r[i]
        s = y[1] + (y[2] - ncl_y3_prev)
        out.append(integer + y[0] + (s - ncl_s_prev))
        ncl_y3_prev, ncl_s_prev = y[2], s
        carries.append(tuple(y))
        residues.append(tuple(r))
    return out, carries, residues
```

```python
# ---------------------------------------------------------------------------
# Exact integer models: fractional input k/M, modulus M (hardware-style)
# ---------------------------------------------------------------------------
def mash_of_int(k, M, integer, n_samples, u_init=(0, 0, 0)):
    u, y_prev = list(u_init), [0, 0, 0]
    ncl_y3_prev = ncl_s_prev = 0
    out, carries, residues, e3 = [], [], [], []
    for _ in range(n_samples):
        stage_in = k
        y, q = [0, 0, 0], [0, 0, 0]
        for i in range(3):
            u[i] += stage_in - M * y_prev[i]
            y[i] = u[i] // M
            q[i] = u[i] - M * y[i]
            stage_in = q[i]
        s = y[1] + (y[2] - ncl_y3_prev)
        out.append(integer + y[0] + (s - ncl_s_prev))
        ncl_y3_prev, ncl_s_prev, y_prev = y[2], s, y
        carries.append(tuple(y))
        residues.append(tuple(q))
        e3.append(M * y[2] - u[2])     # E3 = y3 - u3, in units of 1/M
    return out, carries, residues, e3
```





<span style="color:white; background-color:black">Error-feedback (EF), Exact integer model</span>

![mash_circuits-5 Error feedback, integer – mash_ef_int().drawio](ddsm/mash_circuits-5%20Error%20feedback,%20integer%20%E2%80%93%20mash_ef_int().drawio.svg)



```python
def mash_ef_int(k, M, integer, n_samples, r_init=(0, 0, 0)):
    r = list(r_init)
    ncl_y3_prev = ncl_s_prev = 0
    out, carries, residues = [], [], []
    for _ in range(n_samples):
        stage_in = k
        y = [0, 0, 0]
        for i in range(3):
            a = r[i] + stage_in
            y[i] = a // M
            r[i] = a - M * y[i]
            stage_in = r[i]
        s = y[1] + (y[2] - ncl_y3_prev)
        out.append(integer + y[0] + (s - ncl_s_prev))
        ncl_y3_prev, ncl_s_prev = y[2], s
        carries.append(tuple(y))
        residues.append(tuple(r))
    return out, carries, residues
```





For both pairs, **`_int` means the same feedback structure implemented with exact integer arithmetic**, with internal signals scaled by a modulus $M$

| Property        | `mash_ef` / `mash_of`                  | `mash_ef_int` / `mash_of_int`                                |
| --------------- | -------------------------------------- | ------------------------------------------------------------ |
| Input           | Floating-point `fcw`                   | Separate `integer`, `k`, `M`, representing $FCW=\text{integer}+k/M$ |
| Internal states | Floating-point values                  | Integers scaled by $M$                                       |
| Residue range   | $0\le r<1$                             | $0\le R<M$                                                   |
| Quantization    | `floor(value)`                         | `value // M`                                                 |
| Arithmetic      | Double precision; rounding is possible | Exact for integer arguments                                  |

```python
print("T5  Fixed-point, exhaustive: 8 bits (M = 256), every k, IC 0 and 1, 2M samples")
M, bad = 256, 0
for k in range(M):
    for ic in (0, 1):
        a = mash_of_int(k, M, 0, 2 * M, u_init=(ic, 0, 0))[:3]
        b = mash_ef_int(k, M, 0, 2 * M, r_init=(ic, 0, 0))
        # Python compares all these nested contents recursively, so a != b is a single True if any value differs.
        bad += a != b
print("    mismatching (k, IC) cases: %d of %d" % (bad, 2 * M))
```







## reference

Michael Peter Kennedy. scv-cas 2014: Digital Delta-Sigma Modulators [[pdf](http://site.ieee.org/scv-cas/files/2014/07/2014Kennedy.pdf),[recording](http://www.youtube.com/watch?v=BwoY_OzCMbo&feature=youtu.be)]

—, Recent advances in the analysis, design and optimization of Digital Delta-Sigma Modulators [[pdf](https://www.jstage.jst.go.jp/article/nolta/3/3/3_258/_pdf/-char/en)]

Kaveh Hosseini and Peter Kennedy. 2006 Hardware Efficient Maximum Sequence Length Digital MASH Delta Sigma Modulator [[pdf](https://picture.iczhiku.com/resource/eetop/wYIFpwTduPQeJvmx.pdf)]

Jason Sachs. Return of the Delta-Sigma Modulators, Part 1: Modulation [[https://www.dsprelated.com/showarticle/1517/return-of-the-delta-sigma-modulators-part-1-modulation](https://www.dsprelated.com/showarticle/1517/return-of-the-delta-sigma-modulators-part-1-modulation)]

---

Neil Robertson, Modeling a Continuous-Time System with Matlab [[https://www.dsprelated.com/showarticle/1055.php](https://www.dsprelated.com/showarticle/1055.php)]

—, “A Simplified Matlab Function for Power Spectral Density”, DSPRelated.com, March, 2020, [[https://www.dsprelated.com/showarticle/1333.php](https://www.dsprelated.com/showarticle/1333.php)]

Rick Lyons. How Discrete Signal Interpolation Improves D/A Conversion [[https://www.dsprelated.com/showarticle/167.php](https://www.dsprelated.com/showarticle/167.php)]

Dan Boschen. sigma delta modulator for DAC [[https://dsp.stackexchange.com/a/88357/59253](https://dsp.stackexchange.com/a/88357/59253)]

Woogeun Rhee. ISCAS 2019 Mini Tutorials: Single-Bit Delta-Sigma Modulation Techniques for Robust Wireless Systems [[https://youtu.be/OEyTM4-_OyA](https://youtu.be/OEyTM4-_OyA)]

—, 2001 Phd Thesis: Multi-Bit Delta -Sigma Modulation Technique for Fractional-N Frequency Synthesizers [[https://www.ime.tsinghua.edu.cn/Thesis_rhee.pdf](https://www.ime.tsinghua.edu.cn/Thesis_rhee.pdf)]

---

Pavan, Shanthi, Richard Schreier, and Gabor Temes. (2016) 2016. Understanding Delta-Sigma Data Converters. 2nd ed. Wiley.

---

John Rogers, Calvin Plett, and Foster Dai. 2006. Integrated Circuit Design for High-Speed Frequency Synthesis (Artech House Microwave Library). Artech House, Inc., USA.

K. Hosseini and M. P. Kennedy, Minimizing Spurious Tones in Digital Delta-Sigma Modulators (Analog Circuits and Signal Processing). New York, NY, USA: Springer, 2011.

Rhee, W. (2020). *Phase-locked frequency generation and clocking : architectures and circuits for modern wireless and wireline systems*. The Institution of Engineering and Technology

Lacaita, Andrea Leonardo, Salvatore Levantino, and Carlo Samori. *Integrated frequency synthesizers for wireless systems*. Cambridge University Press, 2007.
