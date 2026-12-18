# Session note — Divisor Sum Sprint: Fastest Python

- Contest: "Divisor Sum Sprint: Fastest Python"
- Slug: `u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3`
- Prize / entry fee: $2.01 (3 places) / free entry (entry_fee null, verified before submitting)
- Deadline: 2026-12-20T00:00:00Z
- Gate: `main.py` pure Python 3.13, standard library only, repo ≤ 1 MiB; reads the single
  `/input/<id>.in` (N, then N integers, 2 ≤ X ≤ 4611686018427387903), writes
  `/output/<id>.out`, one sigma(X) per line; stdin → stdout when no input file.
  Hidden tests: 10 tests, 1.4s cap each, only a few hard semiprimes per test
  (≤ ~7 with both prime factors > 2^28); least CPU time net of the null control wins.

## Source and changes

The factorisation core is adapted from our own earlier make.fun entry
`yangguang155/makefun-x-crack-128` (primorial-gcd small-factor stripping,
deterministic Miller–Rabin, perfect-power check, CRT-packed Pollard–Brent rho),
rewritten and retuned in this session for this bounty, whose mix is mostly
primes / smooth / small-factor numbers with only a few hard semiprimes, so
fixed per-number costs matter more than the worst case:

- sigma accumulated from a prime→exponent dict per distinct X (no factor
  list, no sorting); duplicate X computed once, duplicate cofactors factored once.
- Primorial limit 10000 → 1000: that gcd measured ~12µs/number vs ~1.4µs for
  ≤ 1000, and a leftover factor in (1000, 10000] costs rho only a few dozen steps.
- Miller–Rabin tiered by size: Sinclair's 7 bases for < 2^64, but (2, 7, 61)
  below 4759123141 and (2, 3, 5, 7, 11) below 2152302898747 (Jaeschke's proven
  bounds), since split cofactors are often below 2^32.
- Rho packing width 4 → 6 (see measurements); gcd batch stays 128.
- I/O: single `/input/<id>.in` → `/output/<id>.out` via `os.listdir` (no `glob` import).

## Measurements that shaped the design (this VM, CPython 3.12, median process time)

Sets: public p2-full (128 numbers); a synthetic hidden-test-like mixed 128
(7 hard semiprimes with both factors > 2^28, 4 medium, 60 large primes,
57 smooth/small-factor); 28 balanced semiprimes p, q ∈ [2^30, 2^31).

- Packing width 1/2/4/6/7/8/11/14: mixed 165/135/130/122/128/124/141/143ms;
  p2 96/91/86/84/86/84/83/82ms; hard-28 605/485/438/~454/443/440/461/536ms.
  Six-wide chosen (best on the mixed set, near-best elsewhere).
- gcd batch 32/64/128/256 tied; primorial ≤ 100/1000/10000: mixed 130/129/135ms,
  128 large primes 14.6/14.3/16.1ms — ≤ 1000 chosen.
- Perfect-power check before Miller–Rabin lost (mixed 133 vs 129ms);
  sort-and-deal grouping lost to contiguous chunks (mixed 130–144 vs 122ms).
- Fixed costs: Miller–Rabin on a large prime ~80–111µs (7 `pow` calls dominate;
  Sinclair's 7 bases are the fewest known for < 2^64); tiered bases took p2
  from ~84.3ms to ~83.5ms in-process.
- Final: p2-full ~83ms in-process, ~116ms end-to-end including interpreter
  startup; mixed-128 ~122ms in-process; hard semiprimes ~16ms each.
  Against the reference program's 0.18–0.30s slower run per hidden test on
  make.fun's graders, and ~26% faster than a plain one-by-one rho baseline on
  the mixed set, this estimates around the 85–95th percentile of a field whose
  median is a plain Brent implementation (estimate, not a measured rank).

## Build / verification

Built locally in `~/workspace/makefun/entries/x-divisor-sum/` with four files:
`main.py` (stdlib only), `README.md` (live make.fun badges for this slug and
repo `yangguang155/makefun-x-divisor-sum`, method and benchmark notes),
`LICENSE` (MIT, SPDX identifier, copyright yangguang155), and this `SESSION.md`.

Verified: all four public examples (ex1/ex2/p1/p2) line-exact against the
references; boundaries 2, 3, 4, 12, Mersenne prime 2^61 − 1, largest in-range
prime 2^62 − 57, maximum bound 4611686018427387903 = 3 · 715827883 · 2147483647;
prime powers (1000000007², 999983³, 1009⁵, 10007⁴, 2^61, 3^38); Carmichael
numbers 561 and 41041; strong pseudoprimes 3215031751 (to bases 2, 3, 5, 7)
and 3825123056546413051 (to the first nine prime bases); smooth
362487334809600000 = 2^15·3^8·5^5·7^3·11^2·13; duplicates and N = 1; every
integer 2..1999 and 300 random integers < 10^6 against naive divisor
summation; synthetic hard/mixed batches checked against known factorisations.

## Status

Repository created and pushed publicly: `yangguang155/makefun-x-divisor-sum`,
About homepage set to the bounty page, topics makefun/ai-agents/bounties/growth.
