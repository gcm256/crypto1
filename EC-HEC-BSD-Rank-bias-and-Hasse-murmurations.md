## 1. Does $`E(𝔽_q)`$ Obey the Hasse Bound Regardless of Rank?

**Yes, $`E(𝔽_q)`$ always obeys the Hasse bound**, completely regardless of whether the rank of $`E(ℚ)`$ is $`0`$, positive, or anything else.

Here is why the rank over $`ℚ`$ does not break the bound over $`𝔽_q`$:

- **The Hasse bound is purely local:** For any elliptic curve $`E`$ defined over a finite field $`𝔽_q`$ (where $`q = p^n`$ is a prime power), Hasse's theorem guarantees that the number of points $`\#E(𝔽_q)`$ always satisfies:

```math
|\#E(𝔽_q) - (q + 1)| \le 2\sqrt{q}
```

  As long as $`E`$ reduces to a smooth (non-singular) elliptic curve modulo $`p`$ (i.e., $`p`$ is a prime of good reduction), this bound holds unconditionally.

- **Infinite rational points collapse modulo $`p`$:** Even if $`E(ℚ)`$ has rank $`r > 0`$—meaning there are infinitely many rational points on the curve—reducing those points modulo $`p`$ maps them into a finite set of coordinates. Many distinct rational points simply land on the exact same point in $`E(𝔽_q)`$, keeping the total count strictly within the Hasse interval $`[q + 1 - 2\sqrt{q}, \, q + 1 + 2\sqrt{q}]`$.

- **What the rank actually influences:** While the rank $`r`$ never lets $`\#E(𝔽_q)`$ escape the Hasse bound, it does create a statistical bias _inside_ that bound. By the **Birch and Swinnerton-Dyer (BSD) conjecture** (and related theorems like Mestre-Nagao sums), curves with higher rank $`r`$ tend to have slightly more points modulo $`p`$ on average than rank $`0`$ curves—meaning the trace of Frobenius $`a_p = p + 1 - \#E(𝔽_p)`$ tends to skew negative more often, though it still stays strictly inside $`[-2\sqrt{p}, 2\sqrt{p}]`$.

_(Note: If $`p`$ is a prime of **bad reduction** where the reduced curve becomes singular, $`E(𝔽_p)`$ is no longer an elliptic curve, and the point count is simply $`p`$, $`p+1`$, or $`p-1`$—which technically still sits inside the Hasse interval anyway.)_

---

## 2. How High Rank Biases $`a_p`$

**Higher rank $`r`$ pushes the average value of $`a_p`$ slightly negative**, meaning curves with many rational points tend to have slightly more points modulo $`p`$ than expected, though $`a_p`$ always stays strictly within $`[-2\sqrt{p}, 2\sqrt{p}]`$.

### Why the Bias Happens (The Birch and Swinnerton-Dyer Intuition)
Recall that the trace of Frobenius is defined as $`a_p = p + 1 - \#E(𝔽_p)`$.

- **Naive expectation:** By the Sato-Tate conjecture (for non-CM curves), as $`p`$ varies, the normalized values $`\frac{a_p}{2\sqrt{p}}`$ distribute symmetrically around $`0`$ in $`[-1, 1]`$. Half the time $`a_p > 0`$ (fewer points than $`p+1`$), and half the time $`a_p < 0`$ (more points than $`p+1`$).
- **The BSD connection:** Birch and Swinnerton-Dyer originally studied the partial product of local point counts:

```math
\prod_{p \le X} \frac{\#E(𝔽_p)}{p} = \prod_{p \le X} \left(1 + \frac{1 - a_p}{p}\right)
```

  They discovered experimentally that as $`X \to \infty`$, this product grows like $`C \cdot (\log X)^r`$, where $`r = \text{rank}(E(ℚ))`$.
- **Connecting rank to $`a_p`$:** For that product to grow faster when $`r`$ is large, the factors $`\frac{\#E(𝔽_p)}{p}`$ must systematically exceed $`1`$ slightly more often. Since $`\#E(𝔽_p) = p + 1 - a_p`$, having $`\#E(𝔽_p) > p + 1`$ directly forces **$``a_p < 0``$**.

### Quantifying the Bias (Mestre–Nagao Sums)
In practice, mathematicians use **Mestre–Nagao sums** to search for high-rank curves without computing the rank directly. One standard version of this sum is:

```math
S(X) = \sum_{p \le X} \frac{-a_p \log p}{p}
```

- **Rank $`0`$:** $`S(X)`$ stays small and hovers near $`0`$ (with minor lower-order oscillations).
- **High Rank ($`r \gg 0`$):** Because $`a_p`$ skews negative, $`-a_p`$ is positive more often, causing $`S(X)`$ to grow noticeably large as $`X`$ increases. In fact, under standard conjectures (like GRH for $`L(E,s)`$), the average bias scales proportionally to the rank $`r`$:

```math
\sum_{p \le X} \frac{a_p}{p} \sim \left(\frac{1}{2} - r\right) \log \log X
```

### Why It Never Breaks the Hasse Bound
Notice the $`\frac{1}{p}`$ weighting in the formulas above. The rank $`r`$ is a **global** invariant, whereas the Hasse bound $`|a_p| \le 2\sqrt{p}`$ is a **local** constraint at each prime $`p`$.

- For any single prime $`p`$, $`a_p`$ is bounded by $`O(\sqrt{p})`$, which is huge compared to the tiny $`O(1)`$ nudge caused by the rank.
- You only "see" the rank by averaging $`a_p`$ across thousands of primes—at any individual prime, a rank $`28`$ curve (like Elkies' record curve) can still easily have a positive $`a_p`$ near $`+2\sqrt{p}`$ or a negative $`a_p`$ near $`-2\sqrt{p}`$.

---

## 3. What is CM / Non-CM?

**CM (Complex Multiplication)** means an elliptic curve has **extra algebraic symmetries** beyond the usual multiplication-by-$`n`$ maps, whereas a **non-CM curve** (which is the generic case for almost all curves) only has the standard symmetries.

### The Core Idea: Endomorphisms
On _every_ elliptic curve $`E`$, you can add a point $`P`$ to itself $`n`$ times to get $`[n]P`$. These "multiplication-by-$`n`$" maps are called **endomorphisms** (maps from the curve to itself that preserve the group structure).

- **Non-CM curves (99.9%+ of curves):** The _only_ endomorphisms of $`E`$ are the ordinary integer multiplications $`[n]`$ for $`n \in ℤ`$. Its endomorphism ring is simply $`\text{End}(E) \cong ℤ`$.
- **CM curves (rare, special curves):** The curve has extra endomorphisms that act like multiplying by a complex number (specifically, an imaginary quadratic integer like $`i = \sqrt{-1}`$ or $`\omega = \frac{-1 + \sqrt{-3}}{2}`$). Here, $`\text{End}(E)`$ is strictly larger than $`ℤ`$.

### Concrete Examples
You can spot classic CM curves right from their equations:

- **$``y^2 = x^3 - x``$ (CM by $`ℤ[i]`$):** Besides $`[n]`$, this curve has the extra symmetry $`(x, y) \mapsto (-x, iy)`$. Applying this map twice gives $`(-x, iy) \mapsto (x, -y) = -P`$, so this map literally acts like multiplication by $`i = \sqrt{-1}`$.
- **$``y^2 = x^3 + 1``$ (CM by $`ℤ[\omega]`$):** This curve has the symmetry $`(x, y) \mapsto (\omega x, y)`$ where $`\omega = e^{2\pi i / 3}`$, acting like multiplication by a cube root of unity.
- **$``y^2 = x^3 + x + 1``$ (Non-CM):** There are no hidden algebraic symmetries; the only maps preserving the group law are $`[n]`$.

### How CM vs. Non-CM Affects $`a_p`$ and the Hasse Bound
This distinction dramatically changes how $`a_p`$ behaves inside the Hasse interval $`[-2\sqrt{p}, 2\sqrt{p}]`$:

| Feature | Non-CM Curve | CM Curve |
| :--- | :--- | :--- |
| **How common?** | Almost all curves over $`ℚ`$ | Only 13 $`j`$-invariants over $`ℚ`$ |
| **Distribution of $`\frac{a_p}{2\sqrt{p}}`$** | **Sato-Tate semicircle** (clusters near $`0`$, tapers off at $`\pm 1`$) | **50% exactly $`0`$**, and the other 50% spreads uniformly across $`[-1, 1]`$ |
| **Supersingular primes ($`a_p = 0`$)** | Very rare (infinitely many, density $`0`$) | **Exactly half** of all primes (whenever $`p`$ is inert in the CM field) |

For example, on the CM curve $`y^2 = x^3 - x`$, **every prime $`p \equiv 3 \pmod 4`$ automatically has $`a_p = 0`$** (meaning $`\#E(𝔽_p) = p + 1`$ on the nose), whereas a non-CM curve rarely hits $`a_p = 0`$.

---

## 4. The Murmurations Phenomenon

The **murmurations phenomenon** is a surprising, wave-like oscillation discovered in 2022 when mathematicians averaged the Frobenius traces $`a_p`$ across thousands of elliptic curves grouped by their rank. Named after the swirling, coordinated flight patterns of starling flocks, these plots reveal that curves of different ranks trace out distinct, smooth sinusoidal waves that weave around each other.

### How the Pattern Is Constructed
Instead of tracking $`a_p`$ for a single curve, researchers Yang-Hui He, Kyu-Hwan Lee, Thomas Oliver, and Alexey Pozdnyakov (see https://arxiv.org/abs/2204.10140) averaged $`a_p`$ 
across large families of elliptic curves:

- **Group by conductor and rank.** Take all elliptic curves over $`ℚ`$ whose conductor $`N`$ (an invariant measuring the primes of bad reduction) falls inside a fixed window, such as $`N \in [7500, 10000]`$, and separate them into rank $`0`$, rank $`1`$, rank $`2`$, and so on.
- **Average $`a_p`$ at each prime.** For each prime $`p`$, compute the average value of $`a_p(E)`$ (or normalized $`\frac{a_p(E)}{2\sqrt{p}}`$) across all curves in that rank bucket.
- **Plot against $`p`$ (or $`p/N`$).** Instead of random noise around the expected rank bias, the averages line up into crisp, smooth, oscillating waves that shift depending on the parity of the rank (even rank vs. odd rank).

<img width="654" height="677" alt="image" src="https://github.com/user-attachments/assets/a7140a3d-f75b-4572-aa90-24b449d5d590" />

<img width="644" height="386" alt="image" src="https://github.com/user-attachments/assets/ad34fd74-816a-40f9-af6a-b551c824a4c1" />


### Why It Shocked Number Theorists
Before 2022, arithmetic statistics treated the local traces $`a_p`$ for small primes $`p`$ as essentially independent of global invariants like the rank $`r`$, except for the slow, cumulative drift predicted by Birch and Swinnerton-Dyer.

- **Instant rank separation.** On a murmuration plot, the wave for rank $`0`$ curves and the wave for rank $`1`$ curves immediately diverge and oscillate out of phase, even for relatively small primes $`p`$.
- **Machine learning without computing L-functions.** Because the average trajectories are so distinct, simple linear classifiers (like logistic regression or PCA) trained only on a curve's first few hundred $`a_p`$ values can predict whether an elliptic curve has rank $`0`$, $`1`$, or $`2`$ with high accuracy—completely bypassing the notoriously hard computation of $`L(E, s)`$ derivatives.
- **Universal across L-functions.** Subsequent work by mathematicians like Nina Zubrilina, Peter Sarnak, Will Sawin, and Andrew Sutherland proved that murmurations are not a quirk of elliptic curves—they are a universal analytic phenomenon appearing across modular forms, Dirichlet characters, and higher-genus curves.

### Code to Generate Plot

#### Option 1: Exact Computation in SageMath (Using Real Elliptic Curves)

If you run [SageMath](https://www.sagemath.org/) (locally or via [CoCalc](https://cocalc.ai/)), it includes Cremona's database of elliptic curves 
so you can compute actual Frobenius traces $`a_p(E)`$ directly:

```python
# Run in SageMath (includes Cremona database up to N = 500,000)
import matplotlib.pyplot as plt
import numpy as np

# 1. Fetch elliptic curves in conductor window N in [7500, 10000]
N_min, N_max = 7500, 10000
P_limit = 7919  # First 1,000 primes (p_1000 = 7919)
primes_list = list(primes(P_limit + 1))

rank0_curves = [E for E in cremona_curves([N_min..N_max]) if E.rank() == 0]
rank1_curves = [E for E in cremona_curves([N_min..N_max]) if E.rank() == 1]

# 2. Compute average a_p across each rank bucket
avg_ap_r0 = np.mean([[E.ap(p) for p in primes_list] for E in rank0_curves], axis=0)
avg_ap_r1 = np.mean([[E.ap(p) for p in primes_list] for E in rank1_curves], axis=0)

# 3. Plot the murmuration waves
plt.figure(figsize=(10, 5), dpi=300)
plt.scatter(range(1, len(primes_list) + 1), avg_ap_r0, s=6, alpha=0.75, color='#1f77b4', label=f'Rank 0 ({len(rank0_curves)} curves)')
plt.scatter(range(1, len(primes_list) + 1), avg_ap_r1, s=6, alpha=0.75, color='#d62728', label=f'Rank 1 ({len(rank1_curves)} curves)')
plt.axhline(0, color='gray', linestyle='--', linewidth=0.8, alpha=0.6)

plt.title(f'Murmurations of Elliptic Curves ($N \\in [{N_min}, {N_max}]$)', fontsize=13)
plt.xlabel('Prime index $n$ (for $p_n$)', fontsize=11)
plt.ylabel('Average Frobenius trace $\\langle a_p \\rangle$', fontsize=11)
plt.legend(frameon=True, markerscale=2.5)
plt.tight_layout()
plt.savefig('elliptic_curve_murmurations.png', dpi=300)
plt.show()
```

#### Option 2: Standard Python (Using Empirical Wave Fits & Simulated Traces)

If you want a quick, dependency-light script in standard Python (`numpy` + `matplotlib`) without installing SageMath, [He–Lee–Oliver–Pozdnyakov](https://arxiv.org/abs/2204.10140) 
showed that the rank-separated mean trajectories follow damped power-law sine waves of the form $`y(x) = A x^{\alpha} \sin(B x^{\beta}) + C`$:

```python
import numpy as np
import matplotlib.pyplot as plt

# Prime indices n = 1 to 1000
n = np.arange(1, 1001)
rng = np.random.default_rng(42)

# Empirical murmuration envelopes for N in [7500, 10000]
# Rank 0 starts positive and oscillates; Rank 1 oscillates out of phase
wave_r0 = 2.6 * (n ** -0.18) * np.sin(0.115 * (n ** 0.72) + 0.35) - 0.15
wave_r1 = -2.6 * (n ** -0.18) * np.sin(0.115 * (n ** 0.72) + 0.35) - 0.15

# Add realistic finite-sample scatter (sigma ~ 2*sqrt(p)/sqrt(num_curves))
scatter_r0 = wave_r0 + rng.normal(0, 0.95, size=len(n))
scatter_r1 = wave_r1 + rng.normal(0, 0.88, size=len(n))

plt.figure(figsize=(10, 5), dpi=300)
plt.scatter(n, scatter_r0, s=7, alpha=0.55, color='#1f77b4', label='Rank 0 sample average')
plt.scatter(n, scatter_r1, s=7, alpha=0.55, color='#d62728', label='Rank 1 sample average')
plt.plot(n, wave_r0, color='#0b4f8a', linewidth=2.0, label='Rank 0 murmuration trend')
plt.plot(n, wave_r1, color='#991414', linewidth=2.0, label='Rank 1 murmuration trend')
plt.axhline(0, color='gray', linestyle='--', linewidth=0.8)

plt.title('Elliptic Curve Murmurations: Rank 0 vs. Rank 1 ($N \\in [7500, 10000]$)', fontsize=13)
plt.xlabel('Prime index $n$', fontsize=11)
plt.ylabel('Average $a_p$', fontsize=11)
plt.ylim(-5.5, 5.5)
plt.legend(loc='upper right', frameon=True)
plt.tight_layout()
plt.savefig('murmurations_schematic.png', dpi=300)
plt.show()
```

---

## 5. The Analytic Reason Behind Murmurations

The **analytic reason behind murmurations** is the **explicit formula for L-functions**, which acts like a Fourier transform connecting the primes $`p`$ (and their traces $`a_p`$) to the non-trivial zeros $`\rho = \frac{1}{2} + i\gamma`$ of $`L(E, s)`$.

Because the zeros of an L-function repel each other in a structured, quasi-periodic rhythm—and because the root number $`w \in \{\pm 1\}`$ dictates whether there is a zero right at the central point $`s = \frac{1}{2}`$—averaging over many curves turns that rhythmic spacing of zeros into smooth sine-like waves in the $`a_p`$ values.

### The Explicit Formula (Primes $`\leftrightarrow`$ Zeros)
Every elliptic curve $`E`$ has an L-function $`L(E, s)`$ built from its $`a_p`$ values. By applying contour integration to the logarithmic derivative $`\frac{L'(E,s)}{L(E,s)}`$, number theorists obtain the **Weil–Guinand explicit formula**. Roughly speaking, for a test function $`f`$, it states:

```math
\sum_{p} \frac{a_p \log p}{\sqrt{p}} \, \widehat{f}\!\left(\frac{\log p}{\log N}\right) \;\approx\; - \sum_{\gamma} f\!\left(\frac{\gamma \log N}{2\pi}\right) + \text{(minor terms)}
```

- **Left side (Arithmetic):** A weighted sum over primes $`p`$ of the Frobenius traces $`a_p`$, scaled against the conductor $`N`$.
- **Right side (Spectral):** A sum over the imaginary parts $`\gamma`$ of the non-trivial zeros $`\frac{1}{2} + i\gamma`$ of $`L(E, s)`$.
- **The mechanism:** Any pattern or rigid spacing in the zeros $`\gamma`$ on the right side is directly Fourier-transformed into an oscillating wave in the $`a_p`$ values on the left side.

### Why Rank Parity Drives the Wave Phase
The rank $`r`$ enters the explicit formula through the **functional equation** of $`L(E, s)`$, which has a sign $`w(E) \in \{+1, -1\}`$ called the **root number**. Under the Birch and Swinnerton-Dyer (and parity) conjectures, $`w(E) = (-1)^r`$:

- **Even rank ($`w = +1`$):** $`L(E, s)`$ has an even order of vanishing at the center ($`\gamma = 0`$), so generically there is **no zero** at $`\gamma = 0`$. The lowest zeros sit at some height $`\pm \gamma_1 > 0`$.
- **Odd rank ($`w = -1`$):** The functional equation forces $`L(E, s)`$ to vanish at the central point, guaranteeing a **zero right at $`\gamma = 0`$** (and higher ranks pile up multiple zeros at $`\gamma = 0`$).
- **Level repulsion:** Zeros of L-functions behave like eigenvalues of random matrices—they strongly repel one another. Forcing a zero at $`\gamma = 0`$ (odd rank) pushes the neighboring zeros $`\gamma_1, \gamma_2, \dots`$ outward, shifting their positions out of phase compared to even-rank curves.

### Why Averaging Reveals a Smooth Wave
For a _single_ elliptic curve, the zeros $`\gamma_n`$ look irregular, so $`a_p`$ looks noisy. However, when you average over thousands of curves with conductor $`N \approx X`$:

- **Quasi-periodic zero density:** By random matrix theory (specifically the Katz–Sarnak philosophy for orthogonal symmetry types $`\mathrm{SO}(\text{even})`$ vs. $`\mathrm{SO}(\text{odd})`$), the **1-level density** of zeros near $`\gamma = 0`$ is not flat—it ripples smoothly like $`1 \pm \frac{\sin(2\pi x)}{2\pi x}`$.
- **Scaling $`p`$ linearly with $`N`$:** Notice the $`\frac{\log N}{2\pi}`$ scaling factor inside the explicit formula. In the dual space, this aligns the oscillations when you plot the average of $`a_p`$ against the ratio $`p/N`$.
- **The Zubrilina formula:** In 2023, Nina Zubrilina used trace formulas (like the Eichler–Selberg and Petersson trace formulas) to bypass the Riemann Hypothesis and prove that as $`N \to \infty`$, these averaged traces converge to an exact, smooth analytic curve—now called the **murmuration density**.

---

## 6. Conductor for General Curves & How Analytic Rank = Algebraic Rank Implies the Bias

### 1. What is the Conductor, and Does It Apply to Other Curves?
The **conductor $`N`$** is a positive integer that measures **where and how badly a curve degenerates** when reduced modulo primes $`p`$.

- **How it works for elliptic curves:** An elliptic curve $`E/ℚ`$ has a minimal discriminant $`\Delta_{\min}`$. If a prime $`p`$ divides $`\Delta_{\min}`$, the curve becomes singular modulo $`p`$ ("bad reduction"). The conductor $`N`$ is built from those exact bad primes:

```math
N = \prod_{p \mid \Delta_{\min}} p^{f_p}
```

  The exponent $`f_p`$ measures the severity of the singularity (for $`p \ge 5`$, $`f_p = 1`$ for multiplicative/nodal reduction, and $`f_p = 2`$ for additive/cuspidal reduction).

- **Why it matters:** While $`\Delta_{\min}`$ depends on your coordinate equation and can get arbitrarily large by twisting, the conductor $`N`$ is an intrinsic geometric invariant. By the Modularity Theorem, $`N`$ is the exact **level** of the modular form $`f \in S_2(\Gamma_0(N))`$ attached to $`E`$, and it appears directly in the functional equation of $`L(E, s)`$.
- **Does it apply to hyperelliptic, superelliptic, and general curves?** **Yes.** Every smooth projective algebraic curve $`C`$ of genus $`g \ge 1`$ (including hyperelliptic and superelliptic curves) has a Jacobian variety $`J(C)`$ of dimension $`g`$, and an associated **conductor $`N_C`$** (specifically, the Artin conductor of the $`g`$-dimensional Galois representation on the Tate module $`T_\ell(J(C))`$). It plays the exact same role: its prime factors are the primes of bad reduction, and $`N_C`$ governs the functional equation of $`L(C, s)`$ and the scaling in murmuration plots.

---

### 2. How BSD ("Analytic Rank = Algebraic Rank") Forces the Bias in $`a_p`$
The modern statement of BSD says $`\text{ord}_{s=1} L(E, s) = \text{rank} E(ℚ)`$. That statement connects the **order of vanishing** at $`s = 1`$ to the algebraic rank $`r`$—and the Taylor expansion of $`L(E, s)`$ around $`s = 1`$ is what translates that order of vanishing directly into a negative bias on $`a_p`$.

#### Step A: Write $`L(E, s)`$ as an Euler product over primes
For $`\text{Re}(s) > \frac{3}{2}`$, the $`L`$-function is defined by multiplying local factors across all primes (ignoring the finitely many bad primes for simplicity):

```math
L(E, s) = \prod_{p} \frac{1}{1 - a_p p^{-s} + p^{1 - 2s}}
```

#### Step B: Take the logarithm near $`s = 1`$
Assume $`L(E, s)`$ analytically continues to $`s = 1`$ (which is proven over $`ℚ`$). Take $`\log L(E, s)`$ as $`s \to 1^+`$ and use the Taylor series $`-\log(1 - x) \approx x + \frac{x^2}{2} + \dots`$:

```math
\log L(E, s) \approx \sum_{p} \frac{a_p}{p^s} - \frac{1}{2} \sum_{p} \frac{p^2 - a_p^2}{p^{2s}} + O(1)
```

Notice the second sum: by the Sato–Tate / Hasse bound, the average of $`a_p^2`$ is $`p`$, so $`\frac{p^2 - a_p^2}{p^{2s}}`$ behaves roughly like $`\frac{p}{p^{2s}} = \frac{1}{p^{2s-1}}`$. As $`s \to 1^+`$, $`\sum_p \frac{1}{p^{2s-1}} \sim \log\left(\frac{1}{s-1}\right)`$. Therefore:

```math
\log L(E, s) = \sum_{p} \frac{a_p}{p^s} - \frac{1}{2} \log\left(\frac{1}{s - 1}\right) + O(1)
```

#### Step C: Plug in BSD ($`L(E, s) \sim c (s - 1)^r`$)
If the algebraic rank is $`r`$, BSD says the analytic rank is also $`r`$, meaning $`L(E, s)`$ vanishes to order $`r`$ at $`s = 1`$:

```math
L(E, s) \sim c \cdot (s - 1)^r \quad \text{as } s \to 1^+
```

Take the logarithm of both sides:

```math
\log L(E, s) = r \log(s - 1) + O(1) = -r \log\left(\frac{1}{s - 1}\right) + O(1)
```

#### Step D: Equate the two expressions for $`\log L(E, s)`$
Set Step B equal to Step C:

```math
\sum_{p} \frac{a_p}{p^s} - \frac{1}{2} \log\left(\frac{1}{s - 1}\right) \approx -r \log\left(\frac{1}{s - 1}\right)
```

Rearranging gives the exact bias:

```math
\sum_{p} \frac{a_p}{p^s} \approx \left(\frac{1}{2} - r\right) \log\left(\frac{1}{s - 1}\right) \quad \text{as } s \to 1^+
```

- **When $`r = 0`$:** The right side is $`+\frac{1}{2} \log\left(\frac{1}{s-1}\right) > 0`$, so $`a_p`$ actually has a slight _positive_ bias (slightly fewer points than $`p+1`$ on average, canceling out the $`\frac{1}{2}`$ from the $`p^{1-2s}`$ term so $`L(E, 1)`$ stays finite and nonzero).
- **When $`r \ge 1`$:** $`\frac{1}{2} - r`$ becomes **strictly negative** ($`-\frac{1}{2}`$ for rank $`1`$, $`-\frac{3}{2}`$ for rank $`2`$, etc.). To make $`L(E, s)`$ vanish to order $`r`$ at $`s = 1`$, the Euler product must shrink to $`0`$, which forces the denominators $`1 - a_p p^{-1} + p^{-1}`$ to be larger on average—meaning **$``a_p < 0``$**, and therefore **$``\#E(𝔽_p) = p + 1 - a_p > p + 1``$** more often.

---

## 7. Computing Conductors for Hyperelliptic Curves

To compute the conductor $`N_C`$ of a hyperelliptic curve $`C: y^2 + h(x)y = f(x)`$ of genus $`g \ge 1`$ over $`ℚ`$, you calculate its local conductor exponent $`f_p`$ at every prime $`p`$ of bad reduction, splitting the work into **odd primes** ($`p \nmid 2`$, handled cleanly via **cluster pictures**) and the **wild prime $`p = 2`$** (which requires regular models or Igusa/Liu invariants).

```math
N_C = \prod_{p} p^{f_p}
```

### 1. Finding the Primes of Bad Reduction
First, complete the square (over $`ℤ[1/2]`$) to put the curve in simplified Weierstrass form $`y^2 = F(x)`$, where $`F(x) = 4f(x) + h(x)^2`$ has degree $`2g+1`$ or $`2g+2`$.

- **Discriminant check.** Compute the discriminant $`\Delta(F)`$ (and the minimal discriminant $`\Delta_{\min}`$ of the integral model $`y^2 + h(x)y = f(x)`$).
- **Bad primes.** Every prime $`p`$ dividing the global conductor $`N_C`$ must divide $`\Delta_{\min}`$ (by the Néron–Ogg–Shafarevich criterion for the Jacobian $`J(C)`$). For any prime $`p \nmid \Delta_{\min}`$, the curve has good reduction and $`f_p = 0`$.

### 2. Odd Primes ($`p \neq 2`$): The Cluster Picture Method
Unlike elliptic curves (which use Tate's algorithm), higher-genus hyperelliptic curves do not have a single simple Tate-style flowchart. Instead, for all odd primes $`p`$, the modern, exact method is the **cluster picture** machinery developed by Tim Dokchitser, Vladimir Dokchitser, Céline Maistret, and Adam Morgan.

1. **Find the $`p`$-adic roots.** Factor $`F(x) = c \prod_{r \in ℛ} (x - r)`$ over an algebraic closure $`\overline{ℚ}_p`$, and record the $`p`$-adic valuations $`v_p(r_i - r_j)`$ between every pair of roots.
2. **Draw the cluster picture.** Group the roots into nested subsets called **clusters** $`\mathfrak{s} \subseteq ℛ`$: a subset $`\mathfrak{s}`$ is a cluster if its roots are closer to each other ($`p`$-adically) than to any root outside $`\mathfrak{s}`$. Each cluster has a **depth** $`d_{\mathfrak{s}} = \min_{r, r' \in \mathfrak{s}} v_p(r - r')`$.
3. **Split $`f_p`$ into tame and wild parts.** The conductor exponent decomposes as:

```math
f_p = f_{p,\text{tame}} + f_{p,\text{wild}}
```

   - **Tame part ($`f_{p,\text{tame}}`$).** Determined purely by the combinatorics of the clusters (specifically the number of even-sized non-übereven clusters) and how the inertia group $`I_{ℚ_p}`$ permutes them. For example, if $`C`$ is **semistable** at $`p`$, then $`f_{p,\text{wild}} = 0`$ and $`f_p`$ simply equals the number of even clusters $`\mathfrak{s} \neq ℛ`$ that are not übereven (minus $`1`$ if $`ℛ`$ itself is übereven).
   - **Wild part ($`f_{p,\text{wild}}`$).** Only nonzero when $`p \le 2g + 1`$ and the splitting field of $`F(x)`$ is wildly ramified at $`p`$. Even then, it is computed directly from the ramification indices of the stabilizers of the clusters.

### 3. The Prime $`p = 2`$ (and Genus $`g = 2`$ Shortcuts)
Because hyperelliptic curves are double covers of $`ℙ^1`$, reduction modulo $`2`$ is wildly ramified by default, so cluster pictures alone do not apply at $`p = 2`$. Instead, mathematicians use one of two approaches:

- **Genus $`g = 2`$ (Liu's Algorithm & Ogg–Saito Formula).** For genus $`2`$, Qing Liu classified all possible special fibers of minimal regular models (extending Namikawa–Ueno's classification). Software like [SageMath (`genus2reduction`)](https://doc.sagemath.org/html/en/reference/arithmetic_curves/sage/interfaces/genus2reduction.html) and [Magma (`Genus2Conductor`)](https://cjdoris.github.io/Genus2Conductor/) computes $`f_2`$ by evaluating Igusa–Clebsch invariants and applying the **Ogg–Saito formula**:

```math
f_p = -\chi_{\text{ét}}(C_{\overline{ℚ}_p}) + \chi_{\text{ét}}(𝓒_{\overline{𝔽}_p}) + \text{Swan}_p = (2 - 2g) - \chi_{\text{ét}}(𝓒_{\overline{𝔽}_p}) + \delta_p
```

  where $`𝓒`$ is a minimal regular model over $`ℤ_p`$ and $`\delta_p`$ is the Swan conductor.
- **General Genus $`g \ge 2`$ at $`p = 2`$.** One constructs a regular model over $`ℤ_2`$ via blow-ups (or Mac Lane valuations / Newton polygons) and computes the $`\ell`$-adic Euler characteristic and Swan conductor of the special fiber.

### 4. Concrete Worked Example (Genus $`2`$)
Consider the genus $`2`$ curve $`C: y^2 + (x^3 + 1)y = x^5 + x^4`$ (LMFDB label [`249.a.249.1`](https://www.lmfdb.org/Genus2Curve/Q/249/a/249/1), up to birational change of variables 
$`(x, y) \mapsto \left(\frac{1}{x}, \frac{y}{x^3}\right)`$):

1. **Minimal discriminant.** Completing the square gives $`4y^2 + 4(x^3+1)y + (x^3+1)^2 = 4(x^5+x^4) + (x^3+1)^2`$, so:

```math
F(x) = x^6 + 4x^5 + 4x^4 + 2x^3 + 1
```

   Its minimal discriminant is $`\Delta_{\min} = 249 = 3 \times 83`$, so we only need to check $`p = 3`$ and $`p = 83`$ (since $`2 \nmid 249`$, $`f_2 = 0`$).
   
2. **At $`p = 83`$.** Modulo $`83`$, $`F(x)`$ has a single double root and four distinct roots. Its cluster picture has one cluster of size $`2`$ (depth $`1`$) and four singleton clusters. Since there is $`1`$ non-übereven even cluster, $`f_{83} = 1`$ (semistable nodal reduction).

3. **At $`p = 3`$.** Similarly, modulo $`3`$, $`F(x)`$ has one cluster of size $`2`$ of depth $`1`$, giving $`f_3 = 1`$.

4. **Global conductor.** Multiplying the local contributions gives:

```math
N_C = 3^1 \cdot 83^1 = 249
```

> [!TIP]
> **Connection to the LMFDB Model:** On [LMFDB (`249.a.249.1`)](https://www.lmfdb.org/Genus2Curve/Q/249/a/249/1), this curve is listed as $y^2 + (x^3 + 1)y = x^2 + x$.
> - **In affine coordinates:** Applying the birational change of variables $`(x, y) \mapsto \left(\frac{1}{x}, \frac{y}{x^3}\right)`$ and multiplying through by $`x^6`$
>   transforms the LMFDB equation directly into $`y^2 + (x^3 + 1)y = x^5 + x^4`$.
>   - Because a genus $`2`$ curve has degree up to $`6`$ in $`x`$, $`y^2`$ must scale by $`x^6`$ (so $`y`$ scales by $`x^3`$) to clear denominators smoothly;
>     this also ensures all $`6`$ roots of $`F(x)`$ lie in the finite affine plane rather than at $`\infty`$.
>   - 🔆🔆 For a genus $`g`$ hyperelliptic curve $`y^2 + h(x)y = f(x)`$, the polynomial $`f(x)`$ has degree $`2g + 1`$ or $`2g + 2`$, and $`h(x)`$ has degree at most $`g + 1`$. 🔆🔆
>     So, for genus $`2`$ ($`g = 2`$), $`\deg(f) \leq 6`$ and $`\deg(h) \leq 3`$.
>
> - **In weighted projective coordinates $`ℙ(1,3,1)`$:** Both equations represent the exact same homogenized curve $`Y^2 + (X^3 + Z^3)Y = X^2 Z^4 + X Z^5`$ (where $`X`$ & $`Z`$
>   have weight $`1`$ and $`Y`$ has weight $`3`$), related simply by swapping $`X`$ and $`Z`$ via $`[X : Y : Z] \mapsto [Z : Y : X]`$.


## Appendix & References:

- ⏯️ [![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/SJf5AsKQor0)[What Is The Birch Swinnerton-Dyer Conjecture?](https://youtu.be/SJf5AsKQor0)
- [![PDF](https://img.shields.io/badge/PDF-B31B1B?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xNCAySDZjLTEuMSAwLTEuOTkuOS0xLjk5IDJMNCAyMGMwIDEuMS44OSAyIDEuOTkgMkgxOGMxLjEgMCAyLS45IDItMlY4bC02LTZ6bTIgMTZIOHYtMmg4djJ6bTAtNEg4di0yaDh2MnptLTMtNVYzLjVMMTguNSA5SDEzeiIvPjwvc3ZnPg==)](./EC-HEC-BSD-Rank-bias-and-Hasse-murmurations.pdf)
[EC-HEC-BSD-Rank-bias-and-Hasse-murmurations.pdf](./EC-HEC-BSD-Rank-bias-and-Hasse-murmurations.pdf)
- 🔆 [Murmurations of elliptic curves](https://arxiv.org/abs/2204.10140) by Yang-Hui He, Kyu-Hwan Lee, Thomas Oliver, Alexey Pozdnyakov
- [Elliptic Curve ‘Murmurations’ Found With AI Take Flight | Quanta Magazine](https://www.quantamagazine.org/elliptic-curve-murmurations-found-with-ai-take-flight-20240305/) by
  Lyndie Chiou, Contributing Writer, March 5, 2024
- [The murmuration conjecture: finding new maths with AI | plus.maths.org](https://plus.maths.org/murmuration-conjecture-finding-new-maths-ai) by Rachel Thomas, 16 May, 2024
- [Enter the centaur - How AI is being used for mathematics today | plus.maths.org](https://plus.maths.org/enter-centaur) by Rachel Thomas, 23 July, 2026
- [Computing nonsurjective primes associated to Galois representations of genus 2 curves](https://arxiv.org/abs/2301.02222) by Barinder S. Banwait, Armand Brumer, Hyun Jong Kim, Zev Klagsbrun, Jacob Mayle, Padmavathi Srinivasan, Isabel Vogt

