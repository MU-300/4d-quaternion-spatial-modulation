* **Author / 著者:** Moriaki Mizuno (`MU-300`)
* **Framework / 体系:** Principal Ideal Cosmology (単項イデアル宇宙論)
* [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25467651.svg)](https://doi.org/10.5281/zenodo.25467651)
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。

## Scope & Axiomatic Boundaries / 適用範囲および公理的境界

---

### 1. Axiom of Dimensionlessness & Metric-Free Formulation (無次元性および計量排除の公理)
All algebraic operations in this framework—specifically cyclic frame-rate rotation ($C_n$) and orthogonal projection ( $P_1 + P_2 = 1, \; P_1 P_2 = 0$ )—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.
本体系におけるすべての代数的演算――すなわち基本フレームレート $C_n$ における離散回転および直交射影（ $P_1 + P_2 = 1, \; P_1 P_2 = 0$ ）――は、**物理単位や連続時空の計量を一切排除した純粋な無次元構造**の上で厳密に定義される。メートル、秒、キログラム、ジュールなどの外部計量単位や経験的な次元付き物理定数は本公理系に含まれない。

### 2. Post-Hoc Nature of Physical Scales (物理的スケールの事後性)
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.
長さ・時間・質量・エネルギーなどの次元を持つ物理量は、本モデルの公理でも導出対象でもない。物理的スケールとは、観測者が外部の参照基準（ものさし）を導入した際に事後的に貼り付けられる解釈ラベルにすぎない。したがって、次元付き実験値への定量的フィッティングは本体系の **適用範囲外（Out of Scope）** とする。

### 3. Criteria for Structural & Topological Evaluation (構造的・トポロジカルな検証基準)
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
本体系の正当性は、連続計量値の近似精度ではなく、スケールを超えて保存される以下の離散代数的整合性と構造的不変量のみによって評価される：
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ($P_1$) condensation ratios, and root-system partitions.
  （**対称性の凝縮と縮退：** 許容される分岐数、単項イデアル $P_1$ への回収比率、およびルート系の分割構造）
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $P_2$ and discrete interference/cancellation patterns under $C_n$ sampling.
  （**直交アポトーシスと位相相殺：** 余剰自由度の $P_2$ への排出条件、および $C_n$ サンプリング下における離散干渉・相殺パターン）
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.
  （**階層間同型性：** 次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）

# 4d-quaternion-spatial-modulation
# Beyond 2D Plane Subdivision: A Self-Synchronizing 4D Spatial Modulation Architecture Based on Quaternion Orthogonal Projection ($P_1 + P_2 = 1$) and Single-Clock Division

> **Scope & Purpose of Publication**
> This document presents a conceptual system architecture for next-generation (6G and beyond) multidimensional wireless modulation, integrating RF/microwave circuit design perspectives with Hurwitz quaternion algebra (orthogonal projection decomposition and discrete frame-rate modeling).
> The mathematical formulation and editorial structure were developed through collaborative verification with generative AI (Gemini). This proposal is released into the public domain as open prior art to encourage independent experimentation, simulation, and mathematical extension by researchers and engineers worldwide. (The author does not provide individual technical support; please use the discussion/comment section as an open forum among researchers and practitioners.)

---

## 1. Background: Physical Limits of 2D Plane Subdivision (The 4096-QAM Bottleneck)

Modern wireless communication standards (5G / Wi-Fi 7) have primarily pursued higher **spectral efficiency (bps/Hz)** through two conventional approaches:

1. **Moving to Higher Carrier Frequencies (mmWave / Sub-THz)**: Suffers from severe free-space path loss and blockage attenuation, limiting practical **link budgets** and coverage.
2. **Increasing Modulation Order (1024-QAM / 4096-QAM)**: Subdividing the conventional 2D $I$-$Q$ plane into ever-finer grids without changing the underlying 2D framework.

However, extreme grid subdivision on a 2D plane hits severe hardware bottlenecks:

* **Reduced Minimum Euclidean Distance & EVM Degradation**: Tightly packed constellation points become highly vulnerable to local oscillator (LO) **phase noise** and thermal noise, rapidly degrading **Error Vector Magnitude (EVM)** and forcing fallback to lower-order modulation (QPSK/16-QAM) in real-world channels.
* **High PAPR & Power Amplifier (PA) Backoff**: Large amplitude fluctuations result in a high **Peak-to-Average Power Ratio (PAPR)**, requiring substantial **PA backoff** that degrades power efficiency and increases thermal dissipation.

Breaking through this impasse requires shifting the modulation architecture from subdividing a flat 2D plane to exploiting the intrinsic symmetries of the **4D hypersphere ($S^3$)** formed by combining polarization, spatial axes, and phase structure.

---

## 2. Core Architecture: Orthogonal Projection Decomposition ($P_1 + P_2 = 1$)

This architecture adopts the **24-cell** (the 24 Hurwitz units forming the binary tetrahedral group $2T$) as the 4D constellation across $(1, i, j, k)$—mapped, for instance, onto dual-polarized orthogonal channels $(I_V, Q_V, I_H, Q_H)$.

Previous studies on 4D 24-cell constellations treated all 24 vertices symmetrically as data symbols, encountering bit-mapping inefficiencies because $24$ is not a power of $2$. In contrast, this architecture partitions the 24 vertices via **orthogonal projection operators $P_1$ and $P_2$** ($P_1 + P_2 = 1,\; P_1 P_2 = 0$):

| Layer | Geometric Substructure | Coordinate Grid ($1, i, j, k$) | Role in Communication System |
| :--- | :--- | :--- | :--- |
| **$P_1$ Layer**<br>(Reference Anchor) | **16-cell** (8 vertices) | All permutations of $(\pm 1, 0, 0, 0)$ | **Carrier phase locking (PLL anchor), cross-polarization interference (XPD/XPI) tracking, and channel skew calibration** |
| **$P_2$ Layer**<br>(Phase Data Channel) | **8-cell / Tesseract** (16 vertices) | All sign combinations of $\frac{1}{2}(\pm 1, \pm 1, \pm 1, \pm 1)$ | **Payload data transmission (exact match for $16 = 2^4 = 4\text{ bits/symbol}$)** |

### Key System Advantages
1. **Increased Spectral Efficiency & Link Budget Within Existing Bandwidth**: By expanding dimensionality via polarization orthogonality within a single frequency channel, the **occupied bandwidth** remains unchanged while 4D sphere packing maximizes Euclidean distance.
2. **4D Constant Envelope ($0\text{ dB}$ Total PAPR) & Spectral Mask Compliance**: Because all 24 points lie on the unit hypersphere $S^3$ ($I_V^2 + Q_V^2 + I_H^2 + Q_H^2 = 1$), instantaneous total transmitted power across the 4D vector is strictly constant. This suppresses nonlinear **spectral regrowth**, making it easier to meet strict **Adjacent Channel Leakage Ratio (ACLR / spectral mask)** regulations while minimizing PA backoff.
3. **Native $2^4$ Binary Mapping**: The $P_2$ data layer provides exactly 16 states, allowing direct 4-bit binary mapping without complex multidimensional block shaping.
4. **Reduced Pilot Overhead & Real-Time XPI Compensation**: Rather than sacrificing throughput to insert dedicated time/frequency pilot symbols (**pilot overhead**), the 8 pure-axis vertices of $P_1$ act as embedded structural anchors to continuously invert polarization rotation (**Jones matrix** variations) and compensate inter-channel timing **skew**.

---

## 3. Simplified Clock Synchronization via Single Master Clock $C_{12}$

Phase transitions within the 24-cell combine orthogonal $90^\circ$ rotations ($C_4$ symmetry) and diagonal $60^\circ$ rotations ($C_6$ symmetry). Generating these via separate local oscillators would complicate phase synchronization and phase-noise management.

Instead, both sub-clocks are derived by simple integer division from a **single discrete master clock $C_{12}$ ($30^\circ$ step resolution)**:

* **Master Clock $C_{12}$ ($30^\circ$ ticks)**: System-wide reference frame rate
* **$C_4$ Sub-clock ($90^\circ$ ticks)**: Master clock divided by **3** (drives the $P_1$ reference anchor layer)
* **$C_6$ Sub-clock ($60^\circ$ ticks)**: Master clock divided by **2** (drives the $P_2$ data phase layer)

Because all phase angles are generated synchronously from a single digital divider chain, relative frequency drift between local oscillators is structurally eliminated.

---

## 4. Non-Commutative Mixing & Future Extensions

Quaternion rotation ($x \mapsto u_L x u_R^{-1}$) is structurally isomorphic to RF frequency mixing, where multiplying a carrier by a local oscillator inherently produces upper and lower sidebands (USB/LSB).

* **High-Density Extension (600-Cell / 120-Vertex Constellation)**: By introducing the golden ratio $\phi = \frac{1+\sqrt{5}}{2}$ and scaling the master clock to $C_{60}$ ($6^\circ$ ticks), the constellation seamlessly scales to the **600-cell** ($8 + 16 + 96 = 120$ vertices), representing five golden-angle interleaved 24-cells for ultra-isotropic spherical packing.
* **Physical-Layer Security via Non-Commutative Paths**: Because quaternion multiplication is non-commutative ($AB \neq BA$), information can be encoded not only in the target constellation vertex, but also in the **chiral sequence (order of phase transitions)**, opening avenues for physical-layer cryptographic modulation.

---

## 5. Minimum Experimental Testbed

This architecture requires no custom ASIC fabrication for initial validation. It can be implemented and evaluated for **BER (Bit Error Rate)** and **EVM** performance using commercially available 2-channel phase-coherent SDR platforms (e.g., USRP X310 or Xilinx Zynq RFSoC boards) paired with dual-polarized (V/H) antennas and baseband DSP.

## Appendix: Physical-Layer Applications & Cross-Domain Extensions
## 付録：物理層への応用と他領域への展開

While the core architecture of this whitepaper is formulated as a pure, scale-free algebraic framework—using single-clock cyclic division ($C_n$) and quaternion orthogonal projection ($P_1 + P_2 = 1$) without relying on physical units—its underlying Hopf fibration geometry ($S^1 \hookrightarrow S^3 \to S^2$) directly maps onto several high-degree-of-freedom physical and engineering systems.

本白書のコア・アーキテクチャは、物理単位に依存しない純粋でスケールフリーな代数的枠組み（単一クロックの巡回分割  $C_n$  と四元数直交射影  $P_1 + P_2 = 1$ ）として定式化されていますが、その基盤となるホップ束幾何学（ $S^1 \hookrightarrow S^3 \to S^2$ ）は、以下のような多自由度システムの同期・通信領域へ直接的に写像・展開することが可能です。

### 1. Cross-Domain Mapping Table / 応用領域の対応表

| Application Domain / 応用分野 | Algebraic & Geometric Mapping / 代数・幾何学的マッピング | Structural Advantage over Conventional Methods / 従来方式に対する構造的優位性 |
| :--- | :--- | :--- |
| **Optical Mode Multiplexing** <br>光通信のモード多重化<br>*(Polarization × OAM)* | Couples optical polarization states (Poincaré sphere $S^2$) with spatial orbital angular momentum phase ( $S^1$ ) into a unified $S^3$ Hopf texture.<br>光の偏光状態（ポアンカレ球  $S^2$ ）と軌道角運動量（OAM）の空間位相（ $S^1$ ）を結合し、 $S^3$  上のホップ構造として変調する。 | **Topological Robustness:** Even under local birefringence or rotational perturbations in fiber/free space, the global linking number of Clifford parallels is preserved, suppressing crosstalk.<br>**トポロジカルな堅牢性：** ファイバーや空間伝搬中の局所的な複屈折・回転外乱を受けても、クリフォード平行線の大域的な絡み合い（リンク数）が保存され、クロストークを抑制できる。 |
| **Multi-Agent & Distributed Synchronization**<br>分散システム・マルチエージェント同期 | Couples oscillator phases or rigid-body attitudes along $S^3$ Hopf fibers (a quaternionic extension of the Kuramoto model).<br>分散発振器ネットワークやドローン群の位相・姿勢を、 $S^3$  上のホップ・ファイバーに沿って結合する（蔵本モデルの四元数拡張）。 | **Singularity-Free Global Lock:** Eliminates gimbal lock and antipodal stagnation inherent in 3D $SO(3)$ control, achieving global synchronization via a single cyclic clock division ( $C_n$ ).<br>**特異点のない大域同期：** 3次元 $SO(3)$ 制御特有のジンバルロックや対蹠点での停滞を排除し、単一クロック分周（ $C_n$ ）の位相伝播のみで系全体が大域的に同期する。 |
| **Physical-Layer Security & Covert Modulation**<br>物理層セキュリティ・耐妨害変調 | Holds the base-space observable ($S^2$: apparent power/polarization) constant while encoding symbols exclusively into the fiber twist ($C_n$).<br>底空間 $S^2$ の観測量（見かけの電力・偏波方向）を一定に保ったまま、ファイバー $C_n$ のねじれ周期のみに情報を符号化する。 | **Projection-Dependent Demodulation:** Appears as an unmodulated continuous wave to conventional 2D spectrum analyzers; undecodable without the exact orthogonal projectors ($P_1, P_2$).<br>**射影構造に依存する復調：** 従来の2Dスペクトラムアナライザや単純な振幅・位相検波器には「無変調の定常波」に見え、直交射影（ $P_1, P_2$ ）を持たない受信機では復調不能となる。 |
| **Multiplexed Radar & Attitude Sensing**<br>多重化レーダー・姿勢センシング | Transmits orthogonal, mutually linked $S^3$ fiber trajectories across polarization and phase pairs simultaneously.<br>偏波と位相のペアを $S^3$ 上の互いに絡み合う複数のファイバー軌道に割り当てて同時照射する。 | **Single-Shot State Separation:** Separates target rotational attitude ( $S^2$ ) and phase/range shift ( $C_n$ ) in a single observation via $P_1 / P_2$ decomposition.<br>**単一観測での状態分離：** 散乱体で反射波が回転・遅延を受けても、 $P_1 / P_2$  分解によってターゲットの回転姿勢（ $S^2$ ）と位相・距離変化（ $C_n$ ）を1回の観測で分離できる。 |

### 2. Position of This Whitepaper / 本白書の位置づけ

In all the domains listed above, conventional engineering relies on continuous partial differential equations or high-dimensional matrix inversions to compensate for phase drift and channel coupling. The **Single-Clock $C_n$ + Quaternion Orthogonal Projection ($P_1 + P_2 = 1$)** architecture defined in this repository serves as a unified, hardware-friendly **discrete algebraic core** that replaces complex carrier-recovery loops with deterministic projection geometry.

上記のいずれの領域においても、従来の工学アプローチでは位相ドリフトやチャネル間結合を補償するために連続的な偏微分方程式や高次元行列演算を必要としていました。本リポジトリで定義した **「単一クロック分周  $C_n$  ＋ 四元数直交射影（ $P_1 + P_2 = 1$ ）」** は、複雑なキャリア再生ループを決定論的な射影幾何学へと置き換える、ハードウェア実装に親和性の高い **共通の離散代数エンジン** として機能します。
