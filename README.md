# Erdős Problem #145: squarefree gap moments from the openai/math joint radical bound

Lean-checked proof of Erdős Problem #145 (formal-conjectures `Erdos145.erdos_145`) for every real α ≥ 0, with no hypothesis, published 12 Dec 2026. The arithmetic input is OpenAI's: openai/math (commit `0a7d702`, family 383, `lean/OAI/NumberTheory/Vojta/Unbounded/LinearForms/`) proves `OAI.NumberTheory.Vojta.Unbounded.LinearForms.jointRadicalBound`. The argument from that bound to the moments follows Granville (1998).

**Statement.** Let s₁ < s₂ < … be the squarefree numbers. For every real α ≥ 0, (1/x) Σ_{s_n ≤ x} (s_{n+1} − s_n)^α has a limit as x → ∞. `Challenge.lean` copies the statement and the definitions `s` and `A` verbatim from formal-conjectures (commit `599cfdf`, `ErdosProblems/145.lean`), without its attributes, and `Nat.squarefree_infinite` from `FormalConjecturesForMathlib/Data/Nat/Squarefree.lean`. Both files are unchanged at commit `80b5e12`.

**Proof** (`Solution.lean`).
1. `Erdos145.granville_short_intervals` (`Moments.lean`): by the joint radical bound, every interval (y, y + y^δ] contains a squarefree number for all large y (Granville, Theorem 3).
2. `Erdos145.fixed_gap_densities` (`Densities.lean`, `GapLimits.lean`): for each t, the frequency of the gap t converges. Squares d² with d ≤ D give a periodic pattern; the larger squares change few starts.
3. `Erdos145.sieve_count`, `Erdos145.local_of_count` (`GapFilter.lean`, `Sieve.lean`, `Local.lean`): for every B ≥ 2, the frequency of a gap t ≤ x^δ is at most C/t^B, by a sieve over prime squares and the Chinese remainder theorem (Granville, Section 6).
4. `Erdos145.moments_of_local_sieve` (`GapLimits.lean`): with B = α + 2, Tannery's theorem gives the limit for every α ≥ 0.

**Axioms.** `Erdos145.erdos_145` depends on propext, Classical.choice and Quot.sound.

**Credit.** Erdős (1951) proved the limit exists for 0 ≤ α ≤ 2; Hooley and later authors extended the range to α < 11/3. Granville (1998, Theorem 4) proved it for every α under the abc conjecture; the route here is his. The joint radical bound is OpenAI's openai/math result. The Lean here connects it to the formal-conjectures statement. An earlier written proof, public before this Lean proof: peilinliu66-dev, *Joint moments of squarefree gaps in short intervals* ([number-theory-notes `061b9de`](https://github.com/peilinliu66-dev/number-theory-notes/blob/061b9de394ecaa1720b819c1e736705a63142a00/JSP-000146.md), 12 December 2026); not used here.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`. The 646 files under `OAI/` are the import closure of the six `OAI` modules that `Moments.lean` imports, from openai/math. `OAI/PATCHES.md` lists four proof-only changes for Mathlib renames; `OAI/SHA256SUMS` lists the SHA-256 of each of the 646 files as shipped.

**License.** Apache-2.0. The files under `OAI/` are from openai/math, Apache-2.0 (`OAI/LICENSE`). The statement and definitions in `Challenge.lean`, and the `Erdos145` definitions in `Moments.lean`, are from formal-conjectures, Apache-2.0.

AI systems (Codex, OpenAI; Claude, Anthropic) wrote the Lean argument in a research process run by CRX. No human mathematician has yet checked the proofs. Max Guillabert (CRX), 12 December 2026.
