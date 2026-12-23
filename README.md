# Erdős Problem #1200: exact values of μ(N) for 65 ≤ N ≤ 78

μ(N) is the least value of Σ_{p∈P} 1/p over sets P of primes p ≤ N that admit one residue class a_p (mod p) for each p ∈ P such that every integer 1 ≤ n ≤ N lies in at least one class (μ(N) = ∞ if no such P exists). The Erdős Problem a Day working report on #1200 shows that the problem is equivalent to lim sup μ(N) < ∞ and computes μ(N) for N ≤ 40; a verified submission of 22 December 2026 (F. Moreno Ruiz, github.com/f3rnandomoreno/erdos-1200-covering-values) extends the exact table to N ≤ 64.

**This repository extends the exact table to every N ≤ 78.** All 59 finite values for 3 ≤ N ≤ 64 are reproduced exactly (same fractions). The 14 new values:

| N | μ(N) | exact | maximal sets checked | primes ≤ N not used |
|---|---|---|---|---|
| 65 | 1.213857036709 | `71185663518687172418657/58644190679703485491635` | 3449 | 2 |
| 66 | 1.380523703376 | `53973130199091835555953/39096127119802323661090` | 2462 | 3 |
| 67 | 1.228782409844 | `4828083646431744037541654/3929160775540133527939545` | 6297 | 2 |
| 68 | 1.228782409844 | `4828083646431744037541654/3929160775540133527939545` | 6297 | 2 |
| 69 | 1.228782409844 | `4828083646431744037541654/3929160775540133527939545` | 6297 | 2 |
| 70 | 1.228782409844 | `4828083646431744037541654/3929160775540133527939545` | 6297 | 2 |
| 71 | 1.208384158265 | `11624256213353478436533656/9619669484943085533920955` | 12060 | 2, 29 |
| 72 | 1.218476672984 | `8290705931883761384560124/6804156464959743426431895` | 11892 | 2, 41 |
| 73 | 1.197742017611 | `1434813229929567936653695571/1197931782330853651488862455` | 23244 | 2, 17 |
| 74 | 1.197742017611 | `1434813229929567936653695571/1197931782330853651488862455` | 23244 | 2, 17 |
| 75 | 1.203933968076 | `1290416999534382689313355663/1071833699980237477647929565` | 23140 | 2, 19 |
| 76 | 1.213087286153 | `1074101254435626058866782879/885427839114109220665680945` | 22864 | 2, 23 |
| 77 | 1.213087286153 | `1074101254435626058866782879/885427839114109220665680945` | 22864 | 2, 23 |
| 78 | 1.224307482507 | `804284721254437308779751967/656930332245952002429376185` | 22656 | 2, 31 |

Observations (computational only): for every 65 ≤ N ≤ 78 the optimum omits the prime 2 (except N = 66, which omits 3). μ(N) stays below μ(58) = 1.446031682923…, the largest value for N ≤ 78; for 67 ≤ N ≤ 78 all values lie in [1.1977, 1.2290]. For 65 ≤ N ≤ 70 the optimum is "all primes ≤ N except one", for 71 ≤ N ≤ 78 it omits 2 and one further prime. The table does not decide the problem.

Optimal covers (primes and residues) and exact fractions for every N ≤ 78 are in `mu_table_3_78.json`. For each N the optimal prime set is unique, because distinct sets of primes have distinct sums of reciprocals.

## Method

Covering is upward closed in the set of primes. If some P covers [1, N] with cost c = Σ 1/p, then μ(N) = c if and only if no prime set that is *maximal below c* (cost < c, and adding any missing prime gives cost ≥ c) can cover [1, N]. Costs are compared exactly as integers (numerators over the product of all primes ≤ N).

1. `mu.cpp` (C++): finds a cover by trying "all primes ≤ N minus at most two primes", lowers it whenever a cheaper covering maximal set appears, and finally shows that no maximal set below the optimum covers. Coverability is decided by a complete search: branch on the least uncovered n (some unassigned prime p must take a_p = n mod p); after the branch for p is exhausted, the class n mod p is barred for p in the sibling branches; prune when the sum, over unassigned primes, of the best allowed class count on the uncovered integers is below the number of uncovered integers. Each final cover is re-checked directly.
2. Independent check (`indep.py` + `icover.c`): `indep.py` enumerates the maximal sets below the claimed value by a different method (it fixes the largest missing prime m, includes every prime above m, and enumerates subsets of the primes below m in the required cost window, all in exact Python integers), checks maximality of each set, checks the claimed cover with plain Python and computes the cost with `fractions.Fraction`. `icover.c` is a separately written covering test (plain C, char arrays, residues of the two smallest primes fixed by explicit loops, then the same type of search). The number of maximal sets found by the two enumerations agrees for every N, and `icover` reports NOCOVER for every one of them (positive controls: it reports COVER for the optimal sets). Output: `independent_check.txt`; the lists of maximal sets for 65 ≤ N ≤ 78 are in `maximal_sets/`.
3. A second, separate Claude session re-checked the published data on another machine: every optimal cover in
   `mu_table_3_78.json` covers [1, N] (plain Python) and its cost equals the stated fraction (`fractions.Fraction`), for
   all 76 rows; and the 62 values for 3 ≤ N ≤ 64 coincide exactly (same fractions) with `mu_table.json` of
   f3rnandomoreno/erdos-1200-covering-values. It also checked that every set listed in `maximal_sets/` (65 ≤ N ≤ 78) is maximal below μ(N) and that the
   counts match the table. It did not repeat the covering searches that exclude them.
4. A further check, a SAT encoding solved with CaDiCaL (PySAT), was used for N ≤ 34 only, since CDCL is slow on these instances.

## Reproduce

```sh
g++ -O3 -march=native -o mu mu.cpp
./mu 3 78 0            # one line per N; N = 78 takes ~10 min on one core
gcc -O2 -o icover icover.c
pip install python-sat  # only needed for the optional SAT mode of indep.py
./check.sh < mu_cpp_output.txt   # independent enumeration + independent cover test
```

## How this was produced

The code, the computation and this text were produced by an AI system (Claude Opus, Anthropic). The two solvers were written separately in different languages; the results agree with the published table for N ≤ 64. No human checked the computation by hand.

License: CC BY 4.0 (text), MIT (code).
