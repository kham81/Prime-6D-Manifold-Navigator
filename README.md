# prime-6d-manifold-navigator
6D manifold & exact wheel-locked prime navigator (W ↔ N coupling) with Windows GUI, Mersenne (2^q - 1) & incremental-product wheel candidate search, resumable subprocess MR/Lucas–Lehmer verification, and Prime95/OpenPFGW export.

# 6D Manifold & Exact Wheel-Locked Prime Navigator (`W ↔ N` Coupling)

A Windows GUI prime candidate navigator combining **6D harmonic manifold projections**, **exact coprime prime-wheel coupling (`W` ↔ `φ(W)` ↔ `N`)**, **low-factor Mersenne pre-filtering**, **incremental-product wheel chains**, and **isolated subprocess verification (Miller–Rabin / Lucas–Lehmer)** with checkpoint/resume support and **Prime95 / OpenPFGW** export.

---

## Key Features

- **Exact Mathematical Coupling (`W` ↔ `N`):**
  - Couples prime-wheel cycle span `W` and Euler totient `φ(W)` with the number of 6D Riemann-zeta harmonics `N` (`1..64`) across scales (`6`, `30`, `210`, `2310`, and multiples).
  - Supports **Auto-Lock All (Master)** as well as individual `Auto` toggles or manual overrides for CPU threads, `N`, and `W`.
- **Fast Candidate Search (No Lucas–Lehmer During Search):**
  - **Single-Next-Candidate Step Mode:** Finds the next candidate per step (`▶ Run 6D + Wheel Scan`, `⏭ Next Step`.
  - **Mersenne Exponent Mode (`2^q - 1`):** Screens prime exponents `q`, filters small Mersenne factors (`r = 2kq + 1`, `r ≡ 1, 7 (mod 8)`), and ranks candidates via the 6D harmonic field.
- **GIL-Free Subprocess Verification + Resumable Checkpoints:**
  - Runs **Miller–Rabin** and **Lucas–Lehmer** checks inside an isolated `multiprocessing` subprocess so the Tkinter GUI stays responsive even on multi-million-bit exponents (such as `M136279841` and above).
  - Optionally accelerates Lucas–Lehmer arithmetic when `gmpy2` is installed.
  - Periodically persists verification state to `verify_checkpoint.json` and supports **Resume Verify** (`↻ Resume Verify`) alongside search checkpoints (`prime_search_checkpoint.json`).
- **External Solver & Multi-Format Export:**
  - Auto-generates session outputs (`worktodo_<n>.txt`, `worktodo_mersenne_<n>.txt`, `openpfgw_candidates_<n>.pfgw`, `found_primes_results_<n>.txt`) for **Prime95** and **OpenPFGW**, plus manual export to `.csv`, `.json`, `.pfgw`, and `worktodo` `.txt`.
- **Bilingual UI:** Switch between **English** and **Tiếng Việt** directly in the top bar.

---

## Requirements & Usage

- **OS / Runtime:** Windows, Python 3.10+ with `tkinter` (`multiprocessing` standard library).
- **Optional Acceleration:** Install `gmpy2` if you want C/GMP-backed arithmetic during Lucas–Lehmer verification.

```bash
python prime_navigator_gui.py
```

### Typical Workflow with Prime95 / OpenPFGW

1. Set the **Anchor / Exponent `p`** (e.g., `13`, `136279841`, `2^136279841-1`, an arithmetic expression, or a text file path).
2. Enable **Mersenne prime exponents (`2^q - 1`)** or **Consecutive primes from 2** as needed, and choose your **Save Dir**.
3. Click **▶ Run 6D + Wheel Scan** (and **⏭ Next Step** or **Auto-advance past anchor** to step through candidates).
4. Use generated `worktodo_*.txt` / `openpfgw_candidates_*.pfgw` files in **Prime95** or **OpenPFGW**, or run **🧪 Verify (MR / Lucas–Lehmer)** and **↻ Resume Verify** directly in the app.

---

## Notes & Disclaimer

- Candidate generation uses 6D harmonic scoring, wheel coprime residue filtering, and small-factor checks—it does **not** prove primality on its own.
- Always verify candidates with **Verify (MR / Lucas–Lehmer)**, **Prime95**, or **OpenPFGW**.
