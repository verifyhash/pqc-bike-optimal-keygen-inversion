# Proven-Optimal Itoh-Tsujii Addition Chains and Symmetric CRT VPCLMULQDQ Keygen Inversion for NIST Round 4 BIKE (BIKE-L1, BIKE-L3, BIKE-L5)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Exhaustively proven shortest Itoh–Tsujii addition chains for all three **BIKE** (Bit Flipping Key Encapsulation, NIST Round 4) security levels over $\mathbb{F}_2[x]/(x^r - 1)$, combined with constant-time 100%-symmetric CRT `AVX2 + VPCLMULQDQ` polynomial multiplication from our prior release ([`doi:10.5281/zenodo.25122153`](https://doi.org/10.5281/zenodo.25122153)).

## Key Results

1. **Application of Shortest Addition Chains to BIKE Keygen Inversion (`l(r - 2)`):**
   In `awslabs/bike-kem` (`src/gf2x/gf2x_inv.c`, implementing Algorithm 2 of Drucker, Gueron, & Kostic, `ePrint 2020/298`), constant-time polynomial inversion $a^{-1} = a^{2^{r-1}-2} \bmod (x^r - 1)$ uses the standard binary Itoh–Tsujii chain for $r - 2$, requiring `16`, `18`, and **`19`** ring multiplications for BIKE-L1, BIKE-L3, and BIKE-L5 respectively.
   - Shortest addition chain lengths $\ell(n)$ in this range are known from Flammenkamp's tables and OEIS `A003313` ($\ell(12,321) = 16$, $\ell(24,657) = 18$, $\ell(40,971) = 18$), and independently re-verified by our exhaustive IDA* script (`verify_bike_inversion.py`). Applying a known minimum 18-step chain to **BIKE-L5 ($r = 40,973$, $r - 2 = 40,971$)** strictly reduces ring multiplications relative to `awslabs/bike-kem`'s `19`-multiplication binary chain:
     $$1, 2, 4, 5, 10, 11, 20, 40, 80, 160, 320, 640, 1280, 2560, 5120, 10240, 20480, 40960, 40971$$
   - Relative to `awslabs/bike-kem`'s right-to-left binary schedule at its `K_SQR_THR = 64` threshold (`142` repeated squarings = `1+2+4+8+16+32+64+1+3+11` plus `9` $k$-squarings with $k > 64$), this 18-step chain executes **`91` repeated squarings** (`1+2+1+5+1+10+20+40+11`) plus the same `9` $k$-squarings with $k > 64$ — saving **1 full `40,973`-bit ring multiplication** (`19 -> 18`, `-5.26%`) and **`51` repeated squarings** (`23` repeated squarings under our bundled C++ verifier's `k <= 32` threshold), with zero extra memory or permutation tables.
2. **Combined with Symmetric CRT `VPCLMULQDQ` Multipliers (Verified Bit-Exact $a \cdot a^{-1} \equiv 1 \pmod{x^r - 1}$):**
   Combining the optimal `16 / 18 / 18` addition chains with our symmetric CRT binary-ring multipliers (`13x15` / `7x28`, `13x30`, `24x27`) reduces total 64-bit `pclmulqdq` operations per constant-time BIKE keygen inversion by **`-48.3%` to `-70.0%`** relative to binary-chain recursive Karatsuba (`K(L)`). *(Related constant-time QC-MDPC/BIKE inversion work includes Guimarães, Aranha, & Borin (CCPE 2018) and Dutta, Karagoz, Persichetti, & Sanal (`ePrint 2025/166`), which also study addition-chain and constant-time polynomial inversion.)*

## Exact Multiplication Counts & Measured Cycle Speedups (`Intel Core i7-14650HX`)

*(Measured with `g++ -O3 -march=native -std=c++20 verify_bike_inversion.cpp` on **Intel Core i7-14650HX**, `AVX2 + VPCLMULQDQ`, comparing full constant-time `gf2x_mod_inv` using our optimal chains + symmetric CRT multipliers against a bundled AWS-style binary-chain + recursive Karatsuba baseline in the same binary. Cycle counts include all $k$-squarings and modular reductions; ratios vary across microarchitectures and do not claim to beat specialized AVX-512 `awslabs/bike-kem` assembly.)*

| BIKE Level | Ring Degree $r$ | AWS Binary Chain Muls | **Proven-Optimal Muls** | Binary-Karatsuba `pclmulqdq` | **VerifyHash Min `pclmulqdq`** | **Reduction** | Bundled AWS-Kar (cyc) | **Our CRT Inv (cyc)** | **Speedup (i7-14650HX)** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **BIKE-L1** | `12,323` | `16` | **`16`** *(optimal)* | `83,696` (`16×5,231`) | **`43,296`** (`16×2,706`) | **`-48.3%`** | `1,240,152` | **`785,133`** | **`1.58x`** |
| **BIKE-L3** | `24,659` | `18` | **`18`** *(optimal)* | `282,474` (`18×15,693`) | **`114,048`** (`18×6,336`) | **`-59.6%`** | `3,373,920` | **`2,450,210`** | **`1.38x`** |
| **BIKE-L5** | `40,973` | `19` | **`18`** *(beats AWS!)* | `716,129` (`19×37,691`) | **`214,812`** (`18×11,934`) | **`-70.0%`** | `7,816,518` | **`4,150,262`** | **`1.88x`** |

*(Note: for `BIKE-L1`, the C++ benchmark uses the speed-tuned `13x15` split (`2,736` muls, `43,776` total `pclmulqdq`) while `7x28` achieves the minimum `2,706` muls (`43,296` total `pclmulqdq`). Only the addition-chain lengths `16, 18, 18` are proven globally optimal via IDA*; the underlying `pclmulqdq` counts of the ring multipliers are not claimed globally optimal.)*

## Independent Verification

```bash
sha256sum -c SHA256SUMS
python3 verify_bike_inversion.py
g++ -O3 -march=native -std=c++20 verify_bike_inversion.cpp -o verify_bike_inversion && ./verify_bike_inversion
```

*(Also compiles portably without SIMD flags via `g++ -O3 -std=c++20 verify_bike_inversion.cpp -o verify_bike_inversion`.)*

## References

- N. Drucker, S. Gueron, and D. Kostic, *Fast polynomial inversion for post quantum QC-MDPC cryptography*, IACR ePrint 2020/298 (2020).
- AWS Cryptographic Algorithms Group, `awslabs/bike-kem` (`https://github.com/awslabs/bike-kem`, `src/gf2x/gf2x_inv.c`).
- A. Guimarães, D. F. Aranha, and E. Borin, *Optimized implementation of QC-MDPC code-based cryptography*, Concurrency and Computation: Practice and Experience **31**(18), e5089 (2018/2019).
- A. Dutta, E. Karagoz, E. Persichetti, and P. Sanal, *Polynomial Inversion Algorithms in Constant Time for Post-Quantum Cryptography*, IACR ePrint 2025/166 (2025).
- A. Flammenkamp, *Shortest Addition Chains* tables, and OEIS Foundation Inc., *The On-Line Encyclopedia of Integer Sequences*, Sequence `A003313`.
- N. Aragon et al., *BIKE: Bit Flipping Key Encapsulation* (NIST PQC Round 4 Specification).
- T. Itoh and S. Tsujii, *A Fast Algorithm for Computing Multiplicative Inverses in $GF(2^m)$ Using Normal Bases*, Info. Comput. **78**(3), 171–177 (1988).
- VerifyHash, *Symmetric CRT Binary-Ring Multipliers for NIST HQC and BIKE*, `doi:10.5281/zenodo.25122153` (2026).
