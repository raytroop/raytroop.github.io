---
title: Physical Layer (PHY) 
date: 2026-03-31 20:44:28
tags:
categories:
- link
mathjax: true
---

![image-20260331225337870](phy/image-20260331225337870.png)

| Sublayer | Layer Type      | Primary Responsibility | Key Processes                                        |
| :------- | :-------------- | :--------------------- | :--------------------------------------------------- |
| **PCS**  | Digital         | Data Preparation       | Encoding (64b/66b), Scrambling, Alignment            |
| **PMA**  | Mixed-Signal    | Serialization & Timing | SerDes, Clock Recovery, Data Framing                 |
| **PMD**  | Analog/Physical | Medium Interface       | Signal Conversion (Optics/Electrical), MDI Interface |



## RX Elastic Buffer

> Joe Winkles, *Elastic Buffer Implementations in PCI Express Devices* [[pdf](https://www.docdroid.net/B4VS5Nv/mindshare-pcie-elastic-buffer-pdf)]
>
> wikibooks, Clock and Data Recovery/Buffer Memory (Elastic Buffer)/Cascades of Buffers and CDRs, delays and tolerance [[link](https://en.wikibooks.org/wiki/Clock_and_Data_Recovery/Buffer_Memory_(Elastic_Buffer)/Cascades_of_Buffers_and_CDRs,_delays_and_tolerance)]
>
> Sakthivel Ramaiah, Design Engineering Architect Cadence Design Systems, PCI-SIG DevCon India 2026: *Clock Modelling for Formal Verification of PCIe® Elastic Buffer*

![image-20260402000348140](phy/image-20260402000348140.png)

bridge between ***Recovered Clock Domain*** and ***Local Clock Domain***

![image-20260331221404321](phy/image-20260331221404321.png)

**SKP Ordered Set (SKP OS)**

![image-20260331231925843](phy/image-20260331231925843.png)

The periodic slips (under or overflows) depend on buffer depth $N$ and  is approximately given by
$$
T_{per} = \frac{N/2 - 1}{\Delta f}
$$

---

![image-20260402232306002](phy/image-20260402232306002.png)

```matlab
f0 = 1;
f1 = f0*(1+300e-6); f2 = f0*(1-300e-6);
N_t0 = 1/(f1 - f2);  % 1.6667e+03
```

![image-20260402232626604](phy/image-20260402232626604.png)



---

> A. Sheikholeslami and H. Tamura, "Design metrics for blind ADC-based wireline receivers," *Proceedings of the IEEE 2013 Custom Integrated Circuits Conference*, San Jose, CA, USA, 2013 [[https://www.eecg.utoronto.ca/~ali/papers/cicc2013-p3-1.pdf](https://www.eecg.utoronto.ca/~ali/papers/cicc2013-p3-1.pdf)]



![image-20260815001847647](phy/image-20260815001847647.png)

Frequency offset minimization is required to limit latency (the depth of elastic buffer)



---

![image-20261117005124585](phy/image-20261117005124585.png)





## Lane-to-Lane Skew

*TODO* &#128197;



## First In First Out (FIFO) 

> Clifford E. Cummings, *Simulation and Synthesis Techniques for Asynchronous FIFO Design with Asynchronous Pointer Comparisons* [[pdf](https://twins.ee.nctu.edu.tw/courses/ip_core_04/resource_pdf/cummings1_final.pdf)]

*TODO* &#128197;



## Scrambler

*TODO* &#128197;



## Link Training and Initialization (LTSSM)

*TODO* &#128197;







## Viterbi-based MLSD

> M. Emami Meybodi, H. Gomez, Y. -C. Lu, H. Shakiba and A. Sheikholeslami, "Design and Implementation of an On-Demand Maximum-Likelihood Sequence Estimation (MLSE)," in IEEE Open Journal of Circuits and Systems, vol. 3, pp. 97-108, 2022 [[https://sci-hub.jp/10.1109/OJCAS.2022.3173686]](https://sci-hub.jp/10.1109/OJCAS.2022.3173686)
>
> Zaman, Arshad Kamruz (2019). A Maximum Likelihood Sequence Equalizing Architecture Using Viterbi Algorithm for ADC-Based Serial Link. Undergraduate Research Scholars Program. Available electronically from [[https://hdl.handle.net/1969.1/166485](https://hdl.handle.net/1969.1/166485)]
>
> S. Song, K. D. Choo, T. Chen, S. Jang, M. P. Flynn and Z. Zhang, "A Maximum-Likelihood Sequence Detection Powered ADC-Based Serial Link," in *IEEE Transactions on Circuits and Systems I: Regular Papers*, vol. 65, no. 7, pp. 2269-2278, July 2018 [[https://sci-hub.jp/10.1109/TCSI.2017.2775619](https://sci-hub.jp/10.1109/TCSI.2017.2775619)]
>
> Vineel Kumar Veludandi. Maximum likelihood sequence estimation (MLSE) using the Viterbi algorithm [[https://github.com/vineel49/mlse](https://github.com/vineel49/mlse)]
>
> David Banas, Keysight, DesignCon 2026, *Tutorial – Understanding the Viterbi Decoder*
>
> A. C. Singer, N. R. Shanbhag and H. -m. Bae, "Electronic dispersion compensation," in *IEEE Signal Processing Magazine*, vol. 25, no. 6, pp. 110-130, November 2008 [[https://shanbhag.ece.illinois.edu/publications/singer-spm-2008.pdf](https://shanbhag.ece.illinois.edu/publications/singer-spm-2008.pdf)]
>
> —, ISSCC2007 T10: Fundamentals of Electronic Dispersion Compensation (EDC)
>
> R. Barrie, M. Yang, H. Shakiba, A. Chan Carusone, “Post-FEC BER Analysis of 200 Gb/s Wireline Systems using an FPGA Platform”, *DesignCon*, Santa Clara, California, January 2025. [[http://www.eecg.utoronto.ca/~tcc/Barrie_DC25.pdf](http://www.eecg.utoronto.ca/~tcc/Barrie_DC25.pdf)]

![image-20260401215526089](phy/image-20260401215526089.png)

**Maximum-Likelihood Sequence Detection** performed by **Viterbi** on the **ISI trellis** induced by the channel

![image-20260401214642821](phy/image-20260401214642821.png)



### Simple soft-decision voting

![image-20260401223623584](phy/image-20260401223623584.png)

![image-20260401230936331](phy/image-20260401230936331.png)

Simple soft-decision voting can use more information than a slicer, but without a trellis/path-consistency rule, it can create impossible or unstable decision histories.



### Viterbi Decoder

![image-20260531002612870](phy/image-20260531002612870.png)



![image-20260531002943187](phy/image-20260531002943187.png)

Pre-cursor $h_{-1}=0.3$, Current (main) cursor $h_0=0.8$, Post-cursor $h_1=0.2$

![image-20260531084027728](phy/image-20260531084027728.png)



![image-20260531002828300](phy/image-20260531002828300.png)

> **trellis depth = N = 3** (consistent with 8 states); the **4** is the number of observation samples in that particular walk-through, i.e. the time axis — a different thing that unfortunately shares the label "N" on the slide



---

> David Banas, PyBERT  [[https://github.com/capn-freako/PyBERT/blob/master/src/pybert/models/viterbi.py](https://github.com/capn-freako/PyBERT/blob/master/src/pybert/models/viterbi.py)]



As currently built, `ViterbiDecoder_ISI` models **post-cursor ISI only**. `_states[ix][-1]` selecting the last element as the current symbol is consistent with that

```python
# https://github.com/capn-freako/PyBERT/blob/master/src/pybert/models/bert.py

def my_run_simulation(self, initial_run: bool = False, update_plots: bool = True,
                      aborted_sim: Optional[Callable[[], bool]] = None):
        if self.rx_viterbi_fec:

        else:
            self.status = "Running Viterbi..."
            L = self.L
            sigma = self.rn
            decoder = ViterbiDecoder_ISI(L, N, sigma, pulse_resp_samps)
            path = decoder.decode(list(sig_samps), dbg_dict=self.dbg_dict_viterbi)
            _states = decoder.states
            symbols_viterbi = list(map(lambda ix: _states[ix][-1], path))
            bits_out_viterbi = sum(list(map(lambda ss: dfe.decide(ss)[1], symbols_viterbi)), [])

        n_errs_viterbi, bit_errs_viterbi = calc_ber(bits_out_viterbi)
```

- **DFE (kept light):** recover timing, slice levels→bits, and optionally trim the *far* ISI tail beyond the trellis window — but **not** aggressively cancel the near post-cursors.
- **Viterbi:** handle the near post-cursor ISI (the cursor + N−1 taps) that was intentionally *left in*, via MLSE — which tolerates a closed eye where the DFE's hard decisions would error-propagate



| Group             | Members                                                | When set                     | Role                                           |
| ----------------- | ------------------------------------------------------ | ---------------------------- | ---------------------------------------------- |
| **Static model**  | `_states`, `_expecteds`, `_trans`, `_sigma`, `_v_prob` | once, in `__init__`          | the time-invariant channel/decoder description |
| **Dynamic state** | `_trellis`                                             | mutated every `step_trellis` | the evolving survivor metrics/back-pointers    |

All three derive purely from the constructor args `(L, N, pulse_resp_samps)`:

- **`_states`** — the `Lᴺ` symbol-window combinations (`all_combs`). Fixed because the *alphabet* and *memory depth* don't change.
- **`_expecteds`** — the noiseless expected sample per state, `Σ h[n]·s[-(n+1)]`. Fixed because it bakes in `pulse_resp_samps` (the ISI taps).
- **`_trans`** — the shift-register adjacency (which state can follow which), as a row-normalized PMF. Fixed because the trellis *topology* is structural, independent of data.



```python
# https://github.com/capn-freako/PyBERT/blob/master/src/pybert/models/viterbi.py

class ViterbiDecoder_ISI(ViterbiDecoder[State_ISI, float]):
    """
    Viterbi decoder using ISI to define observation probabilities.
    """

    # pylint: disable=too-many-locals
    def __init__(self, L: int, N: int, sigma: float, pulse_resp_samps: Rvec):
        """
        Args:
            L: Number of symbol voltage levels.
            N: Number of symbols per state.
            sigma: Standard deviation of Gaussian voltage noise (V).
            pulse_resp_samps: Upstream channel pulse response samples,
                one per UI, beginning with cursor (V).
                (Must have length >= ``N``!)

        """

vs = np.linspace(-2, 2, 4_000)        # voltage-error grid: −2..+2 V, 4000 pts → ~1 mV spacing
v_prob = sp.interpolate.interp1d(
    vs,
    [1e-3 * np.exp(-(v**2)/(2*sigma**2)) / np.sqrt(TWOPI*sigma**2) for v in vs],
    bounds_error=False, fill_value=0)

# bounds_error=False, fill_value=0 → any error magnitude beyond ±2 V returns probability 0 (treated as impossible — way outside the noise distribution)

    @property
    def v_prob(self):  # pylint: disable=missing-function-docstring
        return self._v_prob

    def prob(self, s: int, x: float) -> float:
        """
        Probability of state at index ``s`` given observation ``x``.
        """
        return self.v_prob(x - self.expectation(s))
```

$$
\mathcal{N}(v;0,\sigma^2)=\dfrac{1}{\sqrt{2\pi\sigma^2}}e^{-v^2/2\sigma^2}
$$

`v_prob(δ)` returns the probability (density) of seeing a noise voltage error `δ` under a zero-mean Gaussian with standard deviation `sigma`. It's the **emission probability** of the Viterbi algorithm.

In short: `v_prob` is the decoder's noise model — a fast Gaussian-likelihood lookup that converts "how far is this sample from what state `s` predicts?" into "how probable is that?", which is exactly the data-driven term the Viterbi trellis needs



```python
# https://github.com/capn-freako/PyBERT/blob/master/src/pybert/models/viterbi.py

class ViterbiDecoder_ISI(ViterbiDecoder[State_ISI, float]):
    def __init__(self, L: int, N: int, sigma: float, pulse_resp_samps: Rvec):
        # Build initial trellis.
        trellis = [[(1 / num_states, 0)] * num_states] * N
```

| size                               | set by              |                                       |
| ---------------------------------- | ------------------- | ------------------------------------- |
| depth (`len(trellis)`, # columns)  | `N`                 | `N` UIs (cursor + `N−1` post-cursors) |
| width (`len(trellis[-1])`, # rows) | `Lᴺ` = `num_states` | `L` and `N` via `all_combs`           |

1. Length of returned list gives trellis depth
2. Length of all inner lists should equal ``len(states)``.
3. Each location in the trellis matrix contains the **probability** and **previous state index** for the corresponding state  `( probability ,  prev_state_index )`



```python
# https://github.com/capn-freako/PyBERT/blob/master/src/pybert/models/viterbi.py

class ViterbiDecoder(ABC, Generic[S, X]):
    """
    Abstract definition of a Viterbi decoder.
    """
    
    def step_trellis(self, x: X, priming: bool = False) -> int:
    """
    Shift the trellis one column left, using the given observation sample.

    Args:
        x: The new observation sample.

    Keyword Args:
        priming: Don't perform backtrace when True.
            Default: False

    Returns:
        The decided state index of the exiting (i.e. - leftmost) column.
    """

    trellis = self.trellis
    num_states = len(trellis[-1])

    # Shift trellis contents one column left.
    for col in range(len(trellis) - 1):
        trellis[col] = trellis[col + 1]

    # Calculate maximum state probabilities, along w/ previous state, for new rightmost column.
    probs = np.zeros(num_states)
    prevs = np.arange(num_states)
    for r in range(num_states):
        new_probs = np.array(
            [0 if self.trans[r][s] == 0
             else trellis[-1][r][0] * self.trans[r][s] * self.prob(s, x)
             for s in range(num_states)])
        prevs = np.where(new_probs > probs, [r] * num_states, prevs)
        probs = np.maximum(new_probs, probs)

    probs /= probs.sum()
    trellis[-1] = list(zip(probs, prevs))

    prev = 0
    if not priming:
    	prev = self.path[0]

    return prev
```

The **core Viterbi recursion**  `trellis[-1][r][0] * self.trans[r][s] * self.prob(s, x)` — the candidate path metric for arriving at current state `s` through predecessor `r`
$$
P(r \to s \mid x) = \underbrace{\text{trellis}[-1][r][0]}{\text{(1) survivor prob of } r} \times \underbrace{\text{trans}[r][s]}{\text{(2) transition } r\to s} \times \underbrace{\text{prob}(s, x)}_{\text{(3) emission of } s}
$$

- **`trellis[-1][r][0]` — the survivor probability of the predecessor state `r`**
- **`self.trans[r][s]` — the transition probability `r → s`**
- **`self.prob(s, x)` — the emission probability of current state `s` given observation `x`**

$$
P(\text{path ending } r{\to}s,\ \text{obs}=x) = P(r)\cdot P(s\mid r)\cdot P(x\mid s)
$$



`decode()` has three phases

| Phase     | Samples        | Decisions emitted?                               |
| --------- | -------------- | ------------------------------------------------ |
| **Prime** | `samps[0 : N]` | No — just fill the depth-N window                |
| **Run**   | `samps[N : ]`  | Yes — one decided symbol per step                |
| **Purge** | (none)         | Flush the `N−1` symbols still held in the window |

`path` performs the **back-trace** (trace-back) step of the Viterbi algorithm: starting from the most-likely state in the newest column, it follows the back-pointers leftward through the trellis to recover the maximum-likelihood **sequence of states** held in the current window.

```python
# https://github.com/capn-freako/PyBERT/blob/master/src/pybert/models/viterbi.py

class ViterbiDecoder(ABC, Generic[S, X]):
    """
    Abstract definition of a Viterbi decoder.
    """

    @property
    def path(self) -> list[int]:
        """
        Maximum likelihood forward path through the trellis.

        Notes:
            1. First element in returned list corresponds to the time
            just before the first trellis column.
            2. The decided state of the final trellis column is *not* included.
        """

        trellis = self.trellis
        trellis_depth = len(trellis)

        # Starting with highest probability final state, backtrack through trellis.
        prevs = [trellis[-1][np.argmax(list(map(lambda pr: pr[0], trellis[-1])))][1]]
        for ix in range(2, trellis_depth + 1):
            prevs.append(trellis[-ix][prevs[-1]][1])
        prevs.reverse()
        return prevs
```



At the end you drain the `N−1` symbols still sitting in the trellis

```python
# https://github.com/capn-freako/PyBERT/blob/master/src/pybert/models/viterbi.py

class ViterbiDecoder(ABC, Generic[S, X]):
 
    def decode(self, samps: list[X], dbg_dict: Optional[dict[str, Any]] = None) -> list[int]:

        # Purge the trellis.
        states.extend(self.path[1:])
        states.append(int(np.argmax(list(map(fst, trellis[-1])))))
```



Standalone demo

```python
"""
Standalone demo: run the PyBERT Viterbi (ISI) decoder on a synthetic link.

Builds a ``ViterbiDecoder_ISI`` for a 2-level (NRZ) channel with strong
post-cursor ISI, generates a noisy received waveform, decodes it via maximum
likelihood sequence estimation (MLSE), and compares the error count against a
naive symbol-by-symbol slicer.

Run (from the repository root)::

    PYTHONPATH=src python examples/run_viterbi.py

This example depends only on ``numpy``/``scipy`` -- not on the optional
``pyibisami`` dependency.
"""

import numpy as np

from pybert.models.viterbi import ViterbiDecoder_ISI

rng = np.random.default_rng(42)

# --- Link / decoder parameters ---
L = 2                                # NRZ (2 levels: -1, +1)
N = 2                                # symbols of memory per state
sigma = 0.22                         # Gaussian noise std-dev (V)
pulse_resp = np.array([1.0, 0.8])    # cursor + strong post-cursor ISI tap (V/UI)

dec = ViterbiDecoder_ISI(L=L, N=N, sigma=sigma, pulse_resp_samps=pulse_resp)
expecteds = [dec.expectation(i) for i in range(len(dec.states))]
print(f"States ({len(dec.states)}): {dec.states}")
print(f"Expected observations:     {np.round(expecteds, 3)}")
print(f"State Transition Probability matrix:\n{dec.trans}\n")

# --- Generate a random NRZ symbol stream (-1/+1) ---
n_syms = 5000
levels = np.array([-1.0, 1.0])
tx = rng.choice(levels, size=n_syms)

# --- Pass through the ISI channel + add noise to make the received waveform ---
clean = np.convolve(tx, pulse_resp)[:n_syms]
rx = clean + rng.normal(0.0, sigma, size=n_syms)

# --- Decode ---
state_idxs = dec.decode(list(rx))
# Each decoded state is an N-symbol vector; the current symbol is its last element.
decoded = np.array([dec.states[i][-1] for i in state_idxs])

# Align (decoder output corresponds to the symbol stream) and count errors.
m = min(len(tx), len(decoded))
errs = int(np.sum(tx[:m] != decoded[:m]))

# --- Compare against a naive symbol-by-symbol slicer (threshold at 0) ---
slicer = np.where(rx > 0, 1.0, -1.0)
slicer_errs = int(np.sum(tx[:m] != slicer[:m]))

idx_erros = np.where(tx[:m] != slicer[:m])[0]

print(f"Symbols decoded     : {m}")
print(f"Viterbi MLSE errors : {errs}  (BER ~ {errs / m:.3g})")
print(f"Naive slicer errors : {slicer_errs}  (BER ~ {slicer_errs / m:.3g})")

print("\nFirst 10 errors (index, original symbol, decoded symbol, slicer symbol):")
print("index: ", idx_erros[:10])
print("original symbols: ", tx[idx_erros[:10]])
print("decoded symbols: ", decoded[idx_erros[:10]])
print("slicer symbols:  ", slicer[idx_erros[:10]])


#  [0.  0.  0.5 0.5]
#  [0.5 0.5 0.  0. ]
#  [0.  0.  0.5 0.5]]

# Decoding 5000 samples with trellis depth 2 and 4 states...
# Symbols decoded     : 5000
# Viterbi MLSE errors : 0  (BER ~ 0)
# Naive slicer errors : 452  (BER ~ 0.0904)

# First 10 errors (index, original symbol, decoded symbol, slicer symbol):
# index:  [ 21  71  75  91 101 102 104 113 116 126]
# original symbols:  [-1. -1. -1.  1. -1.  1.  1. -1. -1. -1.]
# decoded symbols:  [-1. -1. -1.  1. -1.  1.  1. -1. -1. -1.]
# slicer symbols:   [ 1.  1.  1. -1.  1. -1. -1.  1.  1.  1.]
```





---

---



![image-20260601071327138](phy/image-20260601071327138.png)

> Proakis, John G., and Masoud Salehi. *Digital Communications. 5th ed. McGraw-Hill, 2008.* [[pdf](https://daskalakispiros.com/files/Ebooks/digital-communication-proakis-salehi-5th-edition.pdf)]

![image-20260601071629821](phy/image-20260601071629821.png)

***whitening filter***

![image-20260601072615963](phy/image-20260601072615963.png)



### Partial Response

> David Johns, Partial Response and Viterbi Detection [[https://www.eecg.utoronto.ca/~johns/ece1392/slides/partial_response.pdf](https://www.eecg.utoronto.ca/~johns/ece1392/slides/partial_response.pdf)]
>
> Dariush Dabiri , Enabling Improved DSP Based Receivers for 100G Backplane [[https://www.ieee802.org/3/bj/public/sep11/dabiri_01_0911.pdf](https://www.ieee802.org/3/bj/public/sep11/dabiri_01_0911.pdf)]


Partial Response Signaling (PRS) and Maximum Likelihood Sequence Detection (MLSD) are paired together to maximize data rates in bandwidth-limited, noisy channels like fiber optics, magnetic hard drives, and high-speed backplanes

![image-20260528202037244](phy/image-20260528202037244.png)

A general partial-response target is

$$
h(D) = 1 + h_1 D + h_2 D^2 + \dots + h_L D^L
$$

Precursor terms like $h_{-1}D^{-1}$ can also appear, but they only shift the time reference.

- The classic integer-coefficient "partial response classes" include $1+D$ (duobinary), $1-D$ (dicode), $1-D^2$ (PR4), and EPR4 $=(1-D)(1+D)^2$
- $1+\alpha D$ has two taps: the main cursor (1) and one post-cursor ($\alpha$). So people often call it a "**2-tap MLSD**"



## Flit (flow control unit)

*TODO* &#128197;


## FBER (First Bit Error Rate)

*TODO* &#128197;

```
FBER is like BER except that, for example, a 10-bit burst error counts as one FBER but would count as 10 BER.
The FEC in Flit Mode can correct up to a single 16-bit burst error in any given Flit.
```

## FEC (Feed-Forward Error Correction)

> Cathy Liu, Broadcom. DesignCon 2024: *200+ Gbps Ethernet Forward Error Correction (FEC) Analysis*
>
> —, Broadcom, DesignCon 2026 *What is FEC and how do I use it in 200G/400G/800G/1.6T Ethernet?*
>
> Leslie A. Rusch , GEL7114 Digital Communications, Module 5 - Error Correcting Codes [[https://wcours.gel.ulaval.ca/GEL7114/assets/pdfs/Module5_en_1by1_1.pdf](https://wcours.gel.ulaval.ca/GEL7114/assets/pdfs/Module5_en_1by1_1.pdf)]
>
> R. Barrie, M. Yang, H. Shakiba, A. Chan Carusone, “Post-FEC BER Analysis of 200 Gb/s Wireline Systems using an FPGA Platform”, *DesignCon*, Santa Clara, California, January 2025. [[http://www.eecg.utoronto.ca/~tcc/Barrie_DC25.pdf](http://www.eecg.utoronto.ca/~tcc/Barrie_DC25.pdf)]


```
Steve Glaser, How to understand FBER?

Note that the PCIe FEC is weak as compared to Ethernet.
This is intentional. Stronger FEC codes incur higher latency penalty (because they cover more bits and require more computation).
PCIe Links are short and replays are quick. The tradeoff was made that additional delay due to an occasional replay was preferable to a constant delay due to a more powerful FEC. 
The PCIe FEC's purpose is to reduce the replay rate to an acceptable level, not eliminate replays. 
Ethernet has longer Links with longer replay times. That motivates their different tradeoff.
```

*TODO* &#128197;

| Feature              | Intersymbol Interference (ISI)                            | Forward Error Correction (FEC)                            |
| :------------------- | :-------------------------------------------------------- | :-------------------------------------------------------- |
| **Definition**       | A signal distortion where symbols overlap.                | A coding technique to detect/fix bit errors.              |
| **Origin**           | **Unintentional** (caused by channel physics).            | **Intentional** (added by the system designer).           |
| **Data Impact**      | Smears pulses together, making them unreadable.           | Adds redundant bits to protect original data.             |
| **Primary Cause**    | Multipath fading and limited bandwidth.                   | Noise, interference, and signal attenuation.              |
| **Relationship**     | Negative dependency (interference).                       | Positive dependency (structured redundancy).              |
| **Typical Solution** | Equalization or Pulse Shaping (e.g., Root-Raised Cosine). | Block Codes (Reed-Solomon) or Convolutional Codes (LDPC). |
| **Goal**             | To **clean** the signal before decoding.                  | To **recover** the data after decoding errors.            |



---

***Reed-Solomon (RS) codes***

RS is a forward error-correction (**FEC**) algorithm used to correct data corruption after it has been received





## ECC (Error Control Coding)

> Takayuki Kawahara, ISSCC2007 T5: *Error-Correcting Codes for Memories*
>
> 

*TODO* &#128197;






## PCIe® Retimer Latency

> Jay Li, Product Marketing Director, kandou, *T3S02_PCIe Retimer Latency*

![image-20260604204510926](phy/image-20260604204510926.png)

![image-20260604072254491](phy/image-20260604072254491.png)

![image-20260604072304996](phy/image-20260604072304996.png)



## PCI Express Standards Information

**CLB**: Compliance Load Board (System Board)

**CBB**: Compliance Base Board (Add-in Card)

**NCB (Non-ChangeBar)**: A clean version of the official specification document that contains the full text of the updated standard

**CB (ChangeBar)**: A version that highlights only the changes and additions made from the previous version of the specification. The added or modified lines typically have a vertical bar (a changebar) in the margin for easy scanning

**Base Specification:** The PCI Express Base describes the architecture, interconnect attributes, fabric management, and the programming interface required to design and build systems and peripherals that are compliant with the PCI Express Specification.

**CEM (Card Electromechanical) Specification:** The PCI Express CEM specifications define an implementation for small form factor PCI Express cards



## Endianness: Little-Endian vs Big-Endian

*TODO* &#128197;



## PHY Firmware

> Disha Puri Director, IPG Synopsys, PCI-SIG DevCon India 2026: *Formal Analysis of Production PCIe® PHY Firmware*

![image-20261117003952247](phy/image-20261117003952247.png)

![image-20261117004026209](phy/image-20261117004026209.png)



## Loopback Functions

> dwc_pcie7phy_tsmc3pff_x4ns_databook.pdf PHY Version: 1.05a February 23, 2026 [[https://bbs.eetop.cn/thread-1004193-1-1.html](https://bbs.eetop.cn/thread-1004193-1-1.html)]

<span style="color:white; background-color:black">**TX-to-RX Serial (Pre-Driver) Loopback**</span>

![image-20261218211646067](phy/image-20261218211646067.png)



<span style="color:white; background-color:black">**RX-to-TX Parallel Loopback**</span>

![image-20261218211756354](phy/image-20261218211756354.png)



## CMI & DMI

> Ahmed Sada Staff Silicon Validation Engineer, Synopsys. Don't Be Intimidated: Manual Calibration for Stressed Eye Testing
>
> Patrick Kennedy, Impact of Noise Coupler on 128 GT/s Rx Calibration and DUT Testing
>
> Anritsu White paper: PCIe® 6.0: Testing for a New Generation [[link](https://img.datacenterfrontier.com/files/base/ebm/datacenterfrontier/document/2022/09/1663627621780-pcie60testingforanewgenerationnewlogo.pdf?dl=1663627621780-pcie60testingforanewgenerationnewlogo.pdf)]
>
> Chung-Chun Chen (CC) 陳俊中, Why PCIe Adds a 2.1 GHz Interference Tone? [[https://youtu.be/8qN2-QVUJRs](https://youtu.be/8qN2-QVUJRs)]

<span style="background-color:yellow">**sinusoidal** differential mode interference (**DMI**)</span>, and <span style="background-color:yellow">common mode interference (**CMI**)</span>

![image-20250904225444111](phy/image-20250904225444111.png)

![image-20250904223855075](phy/image-20250904223855075.png)



---

![image-20250904204007383](phy/image-20250904204007383.png)



---

> Mike Dudek Marvell, *Differential-mode to Common-mode and Common-mode to Differential-mode reflection specifications* [[https://www.ieee802.org/3/dj/public/25_07/dudek_3dj_01_2507.pdf](https://www.ieee802.org/3/dj/public/25_07/dudek_3dj_01_2507.pdf)]
>
> Ali Ghiasi Ghiasi Quantum LLC, *Differential, Conversion, and Common Mode Return Losses* [[https://www.ieee802.org/3/ck/public/20_07/ghiasi_3ck_03a_0720.pdf](https://www.ieee802.org/3/ck/public/20_07/ghiasi_3ck_03a_0720.pdf)]

*TODO* &#128197;





## reference

T. Anand, “Wireline Link Performance Survey,” [Online].  [[https://web.engr.oregonstate.edu/~anandt/linksurvey](https://web.engr.oregonstate.edu/~anandt/linksurvey)]

John Swindle, *PCIe 1.1 Phy Design Considerations*

Hidehiro Toyoda, Shinji Nishimura, and Masato Shishikura, *PMD architecture with skew compensation mechanism for parallel link* [[https://www.ieee802.org/3/hssg/public/nov06/nishimura_01_1106.pdf](https://www.ieee802.org/3/hssg/public/nov06/nishimura_01_1106.pdf)]

Kamesh Velmail, Samsung, *Challenges, Complexities and Advanced Verification Techniques in Stress Testing of Elastic Buffer in High Speed SERDES IPs* [[pdf](https://dvcon-proceedings.org/wp-content/uploads/challenges-complexities-and-advanced-verification-techniques-in-stress-testing-of-elastic-buffer-in-high-speed-serdes-ips-paper.pdf)]

Marianne Nourzad (Intel), DesignCon 2022. Transmitter Jitter Measurement Methodologies for PAM-4 IOs

01signal.com, The basics of Multi-Gigabit transceivers [[https://www.01signal.com/using-ip/mgt/](https://www.01signal.com/using-ip/mgt/)]

