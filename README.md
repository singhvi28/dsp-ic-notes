# Digital Signal Processing: Filter Structures Study Guide

## 1. Introduction to Filter Structures

In Digital Signal Processing (DSP), a digital filter is fundamentally defined by its **Linear Constant-Coefficient Difference Equation (LCCDE)** or its **System Function (Z-Transform)**.

The goal of a "structure" is to map these mathematical equations into a physical hardware or software architecture using three basic building blocks:

1. **Adders**
2. **Multipliers**
3. **Unit Delays** ($z^{-1}$)

### 1.1 Mathematical Definitions

**Linear Constant-Coefficient Difference Equation (LCCDE):**

$$y(n) = - \sum_{k=1}^{N} a_k y(n-k) + \sum_{k=0}^{M} b_k x(n-k)$$

**System Function (Z-Transform):**

$$H(z) = \frac{Y(z)}{X(z)} = \frac{\sum_{k=0}^{M} b_k z^{-k}}{1 + \sum_{k=1}^{N} a_k z^{-k}}$$

---

## 2. Direct Form I (DF-I)

Direct Form I is the most literal translation of the difference equation into a structure. It generally treats the system as two cascaded stages:

1. **Stage 1 (All-Zero / FIR part):** Processes the input $x(n)$ using coefficients $b_k$.
2. **Stage 2 (All-Pole / IIR part):** Processes the intermediate result using coefficients $a_k$ to produce $y(n)$.

**Key Characteristics:**

- It requires $M + N + 1$ multipliers.
- It requires $M + N$ delay elements.
- **Disadvantage:** Because it uses separate delay chains for the input and output types, it is memory-inefficient and non-canonical.

---

## 3. Direct Form II (DF-II) — The Canonical Form

Since these filters are **Linear Time-Invariant (LTI)** systems, the order of the All-Zero and All-Pole stages can be swapped without changing the system's input-output relationship.

**Transformation:** By swapping the stages, the delay elements for both the input processing and output processing align in the middle. Since they store the same delayed signals, they can be merged.

**Benefits:**

- **Memory Efficiency:** It only requires $\max(M, N)$ delay elements.
- **Canonical Structure:** Any structure that uses the minimum possible number of delays (equal to the order of the system) is termed a *Canonical Structure*.

---

## 4. Solved Example: Direct Form II

**Problem:** Realize the following second-order IIR filter in Direct Form II.

$$H(z) = \frac{0.5(1 + z^{-2})}{1 - 0.3z^{-1} + 0.02z^{-2}}$$

### Step 1: Identify Coefficients

Compare the given $H(z)$ with the standard form:

$$H(z) = \frac{b_0 + b_1 z^{-1} + b_2 z^{-2}}{1 + a_1 z^{-1} + a_2 z^{-2}}$$

**Numerator (Feedforward coefficients $b_k$):** $b_0 = 0.5$, $b_1 = 0$, $b_2 = 0.5$

**Denominator (Feedback coefficients $a_k$):** $a_1 = -0.3$, $a_2 = 0.02$

### Step 2: Formulate Difference Equations

In Direct Form II, we introduce an intermediate variable $w(n)$:

**Intermediate Variable $w(n)$ (Feedback Loop):**

$$w(n) = x(n) - \sum_{k=1}^{N} a_k w(n-k)$$

Substituting our values:

$$w(n) = x(n) + 0.3w(n-1) - 0.02w(n-2)$$

*(Note the sign flip for $a_k$ in the feedback loop.)*

**Output Variable $y(n)$ (Feedforward Loop):**

$$y(n) = \sum_{k=0}^{M} b_k w(n-k) = 0.5w(n) + 0.5w(n-2)$$

### Step 3: Structural Implementation

1. **Delays:** Place a central column of two delay elements ($z^{-1}$) to store $w(n-1)$ and $w(n-2)$.
2. **Left Side (Feedback):** Take $w(n-1)$, multiply by $0.3$. Take $w(n-2)$, multiply by $-0.02$. Sum these with $x(n)$ to generate $w(n)$.
3. **Right Side (Feedforward):** Take $w(n)$, multiply by $0.5$. Take $w(n-2)$, multiply by $0.5$. Sum these to get $y(n)$.

---

## 5. Critical Insights & Analysis

**Why check for Canonical Forms?** Minimizing memory registers (delays) was historically critical for hardware implementation (FPGA/ASIC) to save area and power.

**Direct Form II Limitations:** While DF-II saves memory, Proakis notes a significant trade-off: **Quantization Sensitivity**. DF-II is highly sensitive to parameter quantization effects, especially in high-order filters. Small errors in coefficients $a_k$ (due to finite bit precision) can drastically move the poles, potentially causing instability. **Solution:** For high-order systems, it is standard practice to decompose the filter into a **Cascade** or **Parallel** combination of lower-order (1st and 2nd order) sections.

---

## 6. The Cascade Structure

### 6.1 Concept and Motivation

The **Cascade Structure** is based on factoring the system function $H(z)$ into a product of second-order sections (SOS):

$$H(z) = \prod_{k=1}^{K} H_k(z)$$

Each $H_k(z)$ is typically a second-order (biquad) section:

$$H_k(z) = \frac{b_{k0} + b_{k1}z^{-1} + b_{k2}z^{-2}}{1 + a_{k1}z^{-1} + a_{k2}z^{-2}}$$

**Why Second-Order?** If the system has complex poles or zeros, they always appear in conjugate pairs (assuming real-valued coefficients). A second-order section allows us to group a conjugate pair together, ensuring all hardware coefficients remain real numbers.

### 6.2 Realization Steps

1. **Factorize:** Find the roots of the numerator and denominator of $H(z)$.
2. **Pairing:** Pair a set of poles with a set of zeros to form each $H_k(z)$. *(The pairing strategy affects noise performance.)*
3. **Order:** Decide the sequence of the cascaded sections.
4. **Implement:** Realize each $H_k(z)$ using Direct Form II.

### 6.3 Solved Example

**Problem:** Realize a 4th-order system where $H(z) = H_1(z) \cdot H_2(z)$ given:

$$H_1(z) = \frac{1 + z^{-1}}{1 - 0.5z^{-1}} \qquad \text{and} \qquad H_2(z) = \frac{1 - z^{-1}}{1 + 0.25z^{-1}}$$

**Step 1: Realize $H_1(z)$ in DF-II.** This is a first-order section. The intermediate signal $w_1(n)$ is created using feedback of $0.5w_1(n-1)$. The output is $w_1(n) + w_1(n-1)$.

**Step 2: Connect to $H_2(z)$.** The output of $H_1(z)$ becomes the input to $H_2(z)$. Realize $H_2(z)$ similarly in DF-II. The total system output is the output of the final section.

### 6.4 Advantages

- **Lower Sensitivity:** Errors in one coefficient only affect that specific pair of poles/zeros.
- **Modular Design:** The same hardware block (the biquad) is reused multiple times.
- **Pairing Strategy:** Proakis suggests pairing the pole closest to the unit circle with the zero closest to it to reduce total output noise.

---

## 7. The Parallel Structure (IIR)

### 7.1 Concept

The **Parallel Structure** is based on the **Partial Fraction Expansion (PFE)** of $H(z)$:

$$H(z) = C + \sum_{k=1}^{K} H_k(z)$$

$C$ is a constant (present if numerator degree $M \geq$ denominator degree $N$). Each $H_k(z)$ is typically a second-order section:

$$H_k(z) = \frac{b_{k0} + b_{k1}z^{-1}}{1 + a_{k1}z^{-1} + a_{k2}z^{-2}}$$

**Error Independence:** Quantization errors do not propagate from one section to another. An error in one branch only affects that component of the sum.

### 7.2 Solved Example

**Problem:** Realize the following system in parallel form:

$$H(z) = \frac{3(2 + z^{-1})}{(1 - z^{-1})(1 - 0.5z^{-1})}$$

**Step 1: Partial Fraction Expansion.**

$$H(z) = \frac{A}{1-z^{-1}} + \frac{B}{1-0.5z^{-1}}$$

To find $A$ (multiply by $1-z^{-1}$, set $z=1$):

$$A = \frac{3(2+1)}{1-0.5} = \frac{9}{0.5} = 18$$

To find $B$ (multiply by $1-0.5z^{-1}$, set $z=0.5$):

$$B = \frac{3(2+2)}{1-2} = \frac{12}{-1} = -12$$

**Step 2: The Resulting System.**

$$H(z) = \frac{18}{1-z^{-1}} + \frac{-12}{1-0.5z^{-1}}$$

**Step 3: Structural Implementation.**

- **Top Branch:** A DF-II realization of $H_1(z) = \frac{18}{1-z^{-1}}$ (accumulator with gain 18).
- **Bottom Branch:** A DF-II realization of $H_2(z) = \frac{-12}{1-0.5z^{-1}}$.
- **Summation:** $y(n) = y_\text{top}(n) + y_\text{bottom}(n)$.

### 7.3 Cascade vs. Parallel Comparison

| Feature | Cascade Form | Parallel Form |
| :--- | :--- | :--- |
| **Logic** | Product of SOS (Factoring) | Sum of SOS (PFE) |
| **Quantization Sensitivity** | Low | Lowest |
| **Zeros** | Explicitly realized as zeros of $H_k(z)$ | Formed implicitly by the summation |
| **Computation** | Serial (higher latency) | Parallel (lower latency possible) |

---

## 8. The Frequency Sampling Structure (FIR)

### 8.1 Concept

For FIR filters, instead of using time-domain coefficients $h(n)$, we can use **frequency-domain samples** $H(k)$. An FIR filter of length $M$ is uniquely determined by its samples at $M$ equally spaced frequencies:

$$\omega_k = \frac{2\pi}{M}k, \quad k=0, 1, \dots, M-1$$

The system function can be expressed as:

$$H(z) = \frac{1 - z^{-M}}{M} \sum_{k=0}^{M-1} \frac{H(k)}{1 - e^{j2\pi k/M} z^{-1}}$$

This structure consists of two cascaded parts:

1. **A Comb Filter:** $\frac{1}{M}(1 - z^{-M})$, which introduces $M$ zeros equally spaced on the unit circle.
2. **A Parallel Bank of Resonators:** Terms $\frac{1}{1 - p_k z^{-1}}$ where the pole $p_k$ cancels one zero of the comb filter.

### 8.2 Realization Steps

Since $H(k)$ and poles are complex, we combine conjugate pairs into second-order sections to keep coefficients real:

$$H_k(z) = \frac{|H(k)| \cos \theta_k - |H(k)| \cos(\theta_k - 2\pi k/M)\,z^{-1}}{1 - 2\cos(2\pi k/M)\,z^{-1} + z^{-2}}$$

where $\theta_k$ is the phase of $H(k)$.

### 8.3 Advantages & Disadvantages

- **Efficiency:** For narrow-band filters, many $H(k)$ values are zero. You only implement the non-zero branches.
- **Stability Issue:** Quantization errors may misalign the pole-zero cancellation. If a pole moves outside the unit circle, the system becomes unstable. **Fix:** Move both zeros and poles slightly inside the unit circle ($r \approx 0.99$).

### 8.4 Solved Example

**Problem:** A linear-phase FIR filter has length $M=3$ and frequency samples $H(0)=1$, $H(1)=0.5$, $H(2)=0.5$. Sketch the structure.

**Step 1: The Comb Filter.**

$$H_c(z) = \frac{1}{3}(1 - z^{-3})$$

**Step 2: The Resonators.**

- **$k=0$:** Real pole. Section is $\frac{H(0)}{1-z^{-1}} = \frac{1}{1-z^{-1}}$.
- **$k=1, 2$:** Complex conjugates ($\omega = 2\pi/3$). Combine into a second-order section. Denominator: $1 - 2\cos(2\pi/3)z^{-1} + z^{-2} = 1 + z^{-1} + z^{-2}$.

**Step 3: Assembly.** Input $\to$ Comb Filter $\to$ Split to parallel branches ($k=0$ and $k=1,2$) $\to$ Sum outputs $\to$ $y(n)$.

> **Summary Tip:** Think of this structure as "Interpolation." The comb filter creates a flat spectrum with holes (zeros), and the resonators "plug" the specific holes with the desired gain $H(k)$.

---

## 9. The Lattice Structure (FIR)

### 9.1 Concept

The **Lattice Structure** is built from a cascade of identical stages, unlike the Direct, Cascade, or Parallel forms. An FIR lattice of order $M$ consists of $M$ stages, each characterized by a single **Reflection Coefficient** $K_m$ (also called a PARCOR coefficient).

For each stage $m$, we have two outputs:

**Forward Prediction Error:**

$$f_m(n) = f_{m-1}(n) + K_m g_{m-1}(n-1)$$

**Backward Prediction Error:**

$$g_m(n) = K_m f_{m-1}(n) + g_{m-1}(n-1)$$

**Boundary conditions:** $f_0(n) = g_0(n) = x(n)$, and final output $y(n) = f_M(n)$.

### 9.2 Conversion: Direct Form to Lattice

To convert a Direct Form FIR filter (coefficients $a_M(k)$) to a Lattice structure (coefficients $K_m$), use the following recursive algorithm:

1. **Initialization:** Set $K_M = a_M(M)$.
2. **Recursion:** Compute coefficients for the lower-order filter using:

$$a_{m-1}(k) = \frac{a_m(k) - K_m \, a_m(m-k)}{1 - K_m^2}$$

3. **Repeat:** Decrement $m$ and repeat until all $K_m$ are found.

### 9.3 Solved Example

**Problem:** Find the lattice coefficients $K_1, K_2$ for an FIR filter with impulse response $h(n) = \{1, 0.6, 0.3\}$.

**Step 1: Identify Direct Form coefficients.**

$$H(z) = 1 + 0.6z^{-1} + 0.3z^{-2}$$

So $a_2(0) = 1$, $a_2(1) = 0.6$, $a_2(2) = 0.3$. Filter order $M = 2$.

**Step 2: Find $K_2$.**

$$K_2 = a_2(2) = 0.3$$

**Step 3: Find $K_1$.**

$$a_1(1) = \frac{a_2(1) - K_2 \, a_2(1)}{1 - K_2^2} = \frac{0.6 - (0.3)(0.6)}{1 - (0.3)^2} = \frac{0.42}{0.91} \approx 0.4615$$

Thus $K_1 = a_1(1) \approx 0.4615$.

**Result:** Two stages with $K_1 = 0.4615$ and $K_2 = 0.3$.

### 9.4 Why Use Lattice?

- **Stability:** For IIR filters, the system is stable if and only if $|K_m| < 1$ for all $m$, making stability checking trivial.
- **Sensitivity:** Lattice structures are generally less sensitive to coefficient quantization than Direct Form.
- **Modularity:** Additional stages can be appended to increase filter order without redesigning existing stages.

---

## 10. Summary of Filter Structures

| Structure | Key Characteristics | Usage |
| :--- | :--- | :--- |
| **Direct Forms** | Direct translation of difference equation. Memory-inefficient (DF-I) or canonical (DF-II). | Basic implementation, conceptual understanding. |
| **Cascade / Parallel** | Decomposes high-order systems into 2nd-order sections. Low quantization sensitivity. | Standard for high-order **IIR** filters. |
| **Frequency Sampling** | Interpolates frequency samples $H(k)$ using a comb filter + resonators. | Efficient for narrow-band **FIR** filters. |
| **Lattice** | Cascade of prediction error stages. Modular and robust. | Advanced **FIR** implementation, speech processing. |

---

## 11. Errors in Digital Filters (Finite Word-Length Effects)

*Covers Sections 9.4 and 9.5 of Proakis & Manolakis (4th Ed).*

In a theoretical world, we use infinite precision. In the real world, digital systems use a fixed number of bits (e.g., 16-bit or 32-bit), which introduces three main types of errors: aliasing (during A/D conversion), coefficient quantization (rounding filter coefficients), and round-off noise & overflow (arithmetic errors).

### 11.1 Aliasing

- **Source:** Sampling at a rate $F_s < 2F_\text{max}$ (violation of Nyquist theorem).
- **The Error:** Once aliasing occurs, it is indistinguishable from the actual signal and cannot be removed by the digital filter.
- **Fix:** Use an **analog anti-aliasing filter** before the A/D converter.

### 11.2 Number Representation

- **Fixed-Point:** The binary point is fixed (usually just after the sign bit). Fast and cheap, but limited dynamic range and susceptible to overflow. Most DSP hardware uses **Two's Complement** arithmetic.
- **Floating-Point:** Represented as $M \cdot 2^E$ (mantissa and exponent). Large dynamic range, but more complex hardware.

### 11.3 Quantization of Filter Coefficients

When implementing a filter, coefficients $a_k$ and $b_k$ calculated at high precision must be quantized to a fixed number of bits.

- **The Problem:** Quantizing coefficients moves poles and zeros from their ideal positions to a grid of allowable positions.
- **The Risk:** If a pole is close to the unit circle (e.g., $r=0.99$), quantization might push it outside ($r > 1$), causing **instability**.
- **Proakis Insight:** High-order Direct Form filters are extremely sensitive to this. This is the primary reason for using **Cascade** or **Parallel** forms.

### 11.4 Round-off Noise

Multiplication of two $B$-bit numbers results in a $2B$-bit product. Truncating back to $B$ bits introduces an error $e(n)$.

**Statistical Model (Proakis 9.5.1):** The quantization error is modeled as white noise with mean $\mu_e = 0$ and variance:

$$\sigma_e^2 = \frac{\Delta^2}{12}, \qquad \Delta = 2^{-B+1}$$

**Total Output Noise Power:**

$$P_{on} = \sigma_e^2 \sum_{n=0}^{\infty} |h(n)|^2$$

### 11.5 Overflow and Scaling

**Overflow** occurs when a calculation exceeds the register's range. In Two's Complement, a large positive number can wrap around to a large negative number, causing large oscillations. **Fix:** **Scaling** — multiply the input by a factor $S < 1$ to ensure internal nodes never exceed the maximum range.

### 11.6 Solved Example: Noise Power Calculation

**Problem:** A 1st-order filter $H(z) = \frac{1}{1-0.5z^{-1}}$ is implemented with **8-bit fixed-point** arithmetic. Calculate the output noise power due to rounding.

**Step 1: Calculate Step Size and Input Noise Power.**

$$\Delta = 2^{-8+1} = 2^{-7}, \qquad \sigma_e^2 = \frac{\Delta^2}{12} = \frac{2^{-14}}{12}$$

**Step 2: Calculate System Energy.**

The impulse response is $h(n) = (0.5)^n u(n)$.

$$\sum_{n=0}^{\infty} |h(n)|^2 = \sum_{n=0}^{\infty} (0.25)^n = \frac{1}{1 - 0.25} = \frac{4}{3}$$

**Step 3: Calculate Total Output Noise Power.**

$$P_{on} = \frac{2^{-14}}{12} \cdot \frac{4}{3} = \frac{1}{9} \cdot 2^{-14}$$

### 11.7 Limit Cycle Oscillations

*Covers Section 9.5.4 of Proakis & Manolakis.*

In an ideal IIR filter, if the input $x(n)$ becomes zero, the output $y(n)$ should decay to zero. However, due to rounding and overflow in the feedback loop, the output may instead enter a permanent oscillating state.

**A. Zero-Input Limit Cycles (Due to Rounding)**

When the input is zero, tiny residues in the delay elements are rounded up or down, creating a small-amplitude oscillation that never dies out. The **dead band** is the range of values for which the filter gets "stuck." For a first-order filter $y(n) = ay(n-1) + x(n)$:

$$|y(n-1)| \leq \frac{0.5 \cdot 2^{-B}}{1 - |a|}$$

**B. Overflow Limit Cycles**

These occur when an addition in the feedback loop exceeds the register range and "wraps around," creating a large-amplitude oscillation.

**Prevention Strategies:**

1. **Saturation Arithmetic:** Force values to the maximum/minimum limit instead of wrapping around. This eliminates overflow limit cycles.
2. **Increase Word Length:** Using more bits reduces the dead band and the noise floor.
3. **Cascade/Parallel Structures:** Use these instead of Direct Form II for high-order filters.

**Solved Example: Dead Band Calculation**

*Problem:* First-order IIR filter $y(n) = 0.95y(n-1) + x(n)$ with 8-bit fixed-point precision. Calculate the dead band.

- $a = 0.95$, $\Delta = 2^{-8} \approx 0.0039$

$$\text{Dead Band} = \frac{0.5 \cdot 0.0039}{1 - 0.95} = \frac{0.00195}{0.05} = 0.039$$

*Conclusion:* Even if $x(n)=0$, the output could remain stuck at any value in $[-0.039, +0.039]$ instead of decaying to zero.

---

## 12. Design of FIR Filters (Symmetry & Linear Phase)

*Covers Chapter 10 of Proakis & Manolakis.*

The primary advantage of FIR filters is their ability to achieve **exact Linear Phase**.

### 12.1 Linear Phase Characteristics

A filter has linear phase if its phase response is a linear function of frequency:

$$\Theta(\omega) = -\alpha\omega$$

where $\alpha$ is the constant **group delay** (in samples). This ensures all frequency components are delayed by the same amount, preventing phase distortion.

### 12.2 Symmetry Conditions

For an FIR filter to have linear phase, its impulse response $h(n)$ must be symmetric or anti-symmetric around its center $M/2$:

- **Symmetry:** $h(n) = h(M-1-n)$, resulting in linear phase with $\alpha = (M-1)/2$.
- **Anti-symmetry:** $h(n) = -h(M-1-n)$, resulting in linear phase with a $90°$ phase shift (used for differentiators).

### 12.3 The Four Types of Linear-Phase FIR Filters

| Type | Symmetry | Length ($M$) | Property / Restriction |
| :--- | :--- | :--- | :--- |
| **Type I** | Symmetric | Odd | Most versatile: low-pass, high-pass, band-pass. |
| **Type II** | Symmetric | Even | Always $H(\pi)=0$. **Cannot** be high-pass. |
| **Type III** | Anti-symmetric | Odd | Always $H(0)=0$, $H(\pi)=0$. Band-pass only. |
| **Type IV** | Anti-symmetric | Even | Always $H(0)=0$. Can be high-pass. |

### 12.4 Hardware Efficiency

Symmetry reduces the number of multipliers by approximately 50%:

$$y(n) = h(0)[x(n) + x(n-M+1)] + h(1)[x(n-1) + x(n-M+2)] + \cdots$$

We add the symmetric samples *before* multiplying by the shared coefficient.

---

## 13. FIR Design: The Windowing Method

### 13.1 The Core Logic

The ideal "brick-wall" frequency response $H_d(\omega)$ has an Inverse Fourier Transform that is a sinc function:

$$h_d(n) = \frac{\sin(\omega_c n)}{\pi n}$$

**The Problem:** The sinc function is infinite in length. **The Solution:** Truncate it by multiplying by a finite-length **Window Function** $w(n)$:

$$h(n) = h_d(n) \cdot w(n)$$

### 13.2 The Rectangular Window

$$w(n) = \begin{cases} 1, & 0 \leq n \leq M-1 \\ 0, & \text{otherwise} \end{cases}$$

Abrupt truncation causes **Gibbs Phenomenon** — ripples in the frequency domain. Transition width $\approx \frac{4\pi}{M}$, peak side-lobe $\approx -13$ dB.

### 13.3 Solved Example: Rectangular Window Design

**Problem:** Design a low-pass FIR filter, $M=7$, $\omega_c = \pi/4$.

Center of filter: $n_d = (M-1)/2 = 3$.

- **Center ($n=3$):** $h(3) = \frac{\omega_c}{\pi} = 0.25$.
- **Neighbors ($n=2,4$):** $h(n) \approx 0.225$.
- **Next ($n=1,5$):** $h(n) \approx 0.159$.
- **Ends ($n=0,6$):** $h(n) \approx 0.075$.

**Final Coefficients:** $\{0.075,\ 0.159,\ 0.225,\ 0.25,\ 0.225,\ 0.159,\ 0.075\}$

---

## 14. Advanced Windowing Techniques

To reduce Gibbs ripples, we use tapered windows that smooth the edges to zero.

### 14.1 Hanning and Hamming Windows

Both are defined by a "raised cosine" shape:

$$w(n) = \alpha - (1-\alpha) \cos\!\left(\frac{2\pi n}{M-1}\right)$$

1. **Hanning Window ($\alpha = 0.5$):** Tapers fully to zero. Side-lobes: $-31$ dB. Transition width: $\frac{8\pi}{M}$.
2. **Hamming Window ($\alpha = 0.54$):** Does not taper fully to zero ($0.08$ at edges). Optimized to cancel the first side-lobe. Side-lobes: $-41$ dB. Transition width: $\frac{8\pi}{M}$.

### 14.2 The Blackman Window

$$w(n) = 0.42 - 0.5 \cos\!\left(\frac{2\pi n}{M-1}\right) + 0.08 \cos\!\left(\frac{4\pi n}{M-1}\right)$$

Side-lobes: $-57$ dB. Transition width: $\frac{12\pi}{M}$.

### 14.3 The Trade-off (Golden Rule)

Better attenuation (lower side-lobes) requires a wider transition band. Moving from Rectangular to Hamming to Blackman, ripples decrease but the transition width increases.

### 14.4 Selection Example

**Requirement:** Transition width $\leq 0.1\pi$, stopband attenuation $\geq 40$ dB.

1. **Choose Window:** Rectangular ($-13$ dB) and Hanning ($-31$ dB) fail. **Hamming** ($-41$ dB) passes.
2. **Calculate Length:**

$$\Delta\omega = \frac{8\pi}{M} \implies 0.1\pi = \frac{8\pi}{M} \implies M = 80$$

Choose $M = 81$ (next odd integer for a Type I filter).

---

## 15. The Kaiser Window

The Kaiser Window introduces a tunable parameter $\beta$, allowing a continuous trade-off between side-lobe attenuation and transition width.

### 15.1 Mathematical Definition

$$w(n) = \frac{I_0\!\left[\beta \sqrt{1 - \left(\frac{n - \alpha}{\alpha}\right)^2}\right]}{I_0(\beta)}, \qquad \alpha = \frac{M-1}{2}$$

where $I_0(\cdot)$ is the Modified Bessel Function of the zeroth kind. The parameter $\beta$ controls the shape: $\beta = 0$ gives a Rectangular window, $\beta \approx 5.44$ approximates Hamming, and $\beta \approx 8.89$ approximates Blackman.

### 15.2 Design Procedure

Given peak ripple $\delta$ (in dB, $A = -20\log_{10}\delta$) and transition width $\Delta\omega$:

**Calculate $\beta$:**

$$\beta = \begin{cases} 0.1102(A - 8.7) & A > 50 \\ 0.5842(A-21)^{0.4} + 0.07886(A-21) & 21 \leq A \leq 50 \\ 0 & A < 21 \end{cases}$$

**Calculate Filter Length:**

$$M \approx \frac{A - 8}{2.285 \cdot \Delta\omega} + 1$$

---

## 16. Conclusion

This document covers the core syllabus for DSP Filter Design:

1. **Structures:** Derivation and implementation of Direct, Cascade, Parallel, Frequency Sampling, and Lattice forms.
2. **Errors:** Analysis of finite word-length effects including quantization noise, overflow, and limit cycles.
3. **FIR Design:** Linear phase theory, symmetry types, and practical filter design using fixed windows (Rectangular, Hanning, Hamming, Blackman) and the Kaiser window.
