# 97. Count Primes / Segmented Sieve

**Difficulty:** Medium | **Pattern:** Sieve of Eratosthenes | **One-line idea:** Cross out multiples of each prime; for a range, cross out multiples of small primes only inside that range.

## 1. Problem (simple words)

Two related questions:

1. **Count Primes:** Given an integer `n`, count how many prime numbers are strictly less than `n`. A prime has exactly two divisors: 1 and itself.
2. **Segmented Sieve:** Count primes in a range `[L, R)` when `R` may be large but the width `R - L` is small.

Input: one integer `n` (or two integers `L` and `R`).
Output: the count of primes.
Constraints: `n` up to `10^5` here (the same code works to `10^7`); range width up to `10^6`.

## 2. Sample Input / Output

Example 1
```
Input: n = 10
Output: 4
Explanation: Primes below 10 are 2, 3, 5, 7.
```

Example 2
```
Input: n = 2
Output: 0
Explanation: No prime is strictly less than 2.
```

Example 3
```
Input: n = 100
Output: 25
Explanation: There are 25 primes from 2 up to 97.
```

Example 4 (segmented)
```
Input: L = 10, R = 20
Output: 4
Explanation: In [10, 20) the primes are 11, 13, 17, 19. R is not included.
```

## 3. Brute Force Idea

For every number `x < n`, test divisibility by every number from 2 to `x - 1`.
That is O(n^2) divisions. Even testing only up to `sqrt(x)` gives O(n sqrt n),
too slow for `n = 10^5` with many queries. A sieve marks composites in bulk instead.

## 4. Optimal Approach (step by step)

Pattern: **Sieve of Eratosthenes**, and its memory-saving cousin **segmented sieve**.

**Why it works:** If `p` is prime, every multiple `2p, 3p, 4p` and so on is composite.
We start marking at `p * p` because smaller multiples were already crossed out by smaller primes.
After all primes up to `sqrt(n)` are processed, everything still unmarked is prime.

**Simple sieve steps:**
1. Make a list `is_prime` of `n` cells, all `true`; set cells 0 and 1 to `false`.
2. For `p = 2` while `p * p < n`: if `is_prime[p]` is true, mark `p*p, p*p+p, p*p+2p` and so on as `false`.
3. Count the `true` cells.

Dry run for `n = 10`:
- Start: `T T F F T T T T T T` for numbers 0 to 9 (0 and 1 already false).
- `p = 2`: mark 4, 6, 8.
- `p = 3`: `3*3 = 9 < 10`, mark 9.
- `p = 4`: `4*4 = 16 >= 10`, stop.
- Left true: 2, 3, 5, 7, so answer 4.

**Segmented sieve steps:**
1. Generate base primes up to `sqrt(R - 1)` with the simple sieve. This needs little memory.
2. Make a small array for `[L, R)`: `is_prime[i]` stands for number `L + i`.
3. For each base prime `p`, mark its multiples inside the window. The first multiple to mark is
   `start = max(p*p, smallest multiple of p that is >= L)`.
4. Count the unmarked cells. We do not store numbers below `L`.

Pseudo-code:
```text
simple: is_prime[0..n-1] = true; clear 0,1
        for p with p*p < n: if prime, clear p*p, p*p+p, p*p+2p and so on
segment: base = simple_sieve(isqrt(R-1))
         for p in base: clear multiples of p from max(p*p, ceil(L/p)*p) up to R
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> simpleSieve(int limit) {
        if (limit < 2) return {};
        vector<bool> isPrime(limit + 1, true);
        isPrime[0] = isPrime[1] = false;
        for (int p = 2; (long long)p * p <= limit; ++p) {
            if (isPrime[p]) {
                for (long long m = 1LL * p * p; m <= limit; m += p) isPrime[(int)m] = false;
            }
        }
        vector<int> primes;
        for (int i = 2; i <= limit; ++i) if (isPrime[i]) primes.push_back(i);
        return primes;
    }

    int countPrimes(int n) {
        if (n <= 2) return 0;
        vector<bool> isPrime(n, true);
        isPrime[0] = isPrime[1] = false;
        for (int p = 2; (long long)p * p < n; ++p) {
            if (isPrime[p]) {
                for (long long m = 1LL * p * p; m < n; m += p) isPrime[(int)m] = false;
            }
        }
        return (int)count(isPrime.begin(), isPrime.end(), true);
    }

    int countPrimesInRange(long long L, long long R) {
        if (R <= 2 || L >= R) return 0;
        L = max(L, 2LL);
        int width = (int)(R - L);
        vector<char> isPrime(width, 1);

        int limit = (int)floor(sqrt((long double)(R - 1)));
        vector<int> basePrimes = simpleSieve(limit);

        for (int p : basePrimes) {
            long long first = ((L + p - 1) / p) * 1LL * p;
            long long start = max(1LL * p * p, first);
            for (long long m = start; m < R; m += p) {
                isPrime[(int)(m - L)] = 0;
            }
        }

        return (int)count(isPrime.begin(), isPrime.end(), (char)1);
    }

    int countPrimesSegmented(int n) { return countPrimesInRange(2, n); }
};

int main() {
    Solution sol;
    cout << sol.countPrimes(10) << "\n";               // 4
    cout << sol.countPrimes(2) << "\n";                // 0
    cout << sol.countPrimes(100) << "\n";              // 25
    cout << sol.countPrimesInRange(10, 20) << "\n";    // 4
    cout << sol.countPrimesSegmented(10) << "\n";      // 4
    return 0;
}
```

## 6. Complexity

| Version | Time | Space | Reason |
|---------|------|-------|--------|
| Simple sieve | O(n log log n) | O(n) | One boolean per number; each prime crosses out a shrinking fraction. |
| Segmented sieve | O((R-L) log log R + sqrt(R) log log sqrt(R)) | O(R-L + sqrt(R)) | Only the window and the small base primes are stored. |

## 7. Edge Cases & Common Mistakes

- `n <= 2`: answer is 0; do not index cell 1 of a list of length 1.
- Start marking at `p*p`, not `2*p`, or work is duplicated.
- Use `p*p < n` for `[0, n)` but `p*p <= limit` for an inclusive list.
- In a segment, `first = ceil(L/p)*p` can be below `p*p`; `max` fixes this.
- `R` is exclusive: `[10, 20)` does not include 20.
- Negative or zero `L` is clamped to 2; 0 and 1 are never prime.
- Very wide segments can exhaust memory; split a huge range into blocks.
- Use 64-bit for `p*p` and range arithmetic in C++.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **List all primes up to n** - same sieve, collect the indices still `true` instead of counting them.
- **Primes in [L, R] with R up to 10^9** - segmented sieve; width small, base primes only up to `sqrt(R)`.
- **Reverse the problem: find the kth prime** - sieve up to an estimate `k(log k + log log k)`, then pick the kth survivor.
- **Linear (Euler) sieve** - mark each composite once with its smallest prime; O(n) time.
- **Smallest prime factor table** - fill `spf[x]` during the sieve; then factor any number in O(log x) steps.
- **Many range queries** - build a prefix count `pi[x]`, answer each query as `pi[R-1] - pi[L-1]`.
- **Constraint change: count primes below 10^12** - full sieve impossible; use segmented blocks plus a prime-count approximation as a bound.
- **Count non-primes (composites) below n** - answer is `(n - 2) - count_primes(n)`, since only 0 and 1 are neither.
- **Largest prime below n** - sieve a block ending at `n` and scan backwards for the first survivor.
- **Super primes** - sieve once, then keep primes whose own position in the prime list is also prime.

## 9. Quick Revision Notes

- Prime check up to `sqrt(x)` is O(sqrt(x)); many checks call for a sieve.
- Simple sieve: clear from `p*p`, loop while `p*p < n` for numbers below `n`.
- Segmented sieve: base primes to `sqrt(R-1)`, window `[L, R)`, `start = max(p*p, ceil(L/p)*p)`.
- Segment index of number `m` is `m - L`.
- For range queries, prefix sums of a sieve are the cheapest answer.

## 10. Interview Tips

- Say the invariant: after prime `p`, no composite below `p*p` remains unmarked.
- Show you know why `p*p` is the safe starting point; interviewers test this often.
- Mention memory explicitly: simple sieve is O(n), segmented sieve is O(width + sqrt(R)).
- Time budget: about 15 minutes; write the simple sieve first, then adapt it to a window.
