# 97. Count Primes / Segmented Sieve

## 1. Problem (simple words)

We have two related tasks:

1. **Count Primes:** Given `n`, count how many prime numbers are strictly less than `n`. A prime number is a number greater than 1 that can be divided only by 1 and itself.
2. **Segmented Sieve:** Count primes in a range `[L, R)` when `R` can be big but the range width is manageable.

- **Real-life example:** Imagine you have a row of numbered lockers from 0 to n-1. You want to mark lockers whose numbers are "special" (prime). Instead of checking each locker against every possible divider, you cross out all lockers that are multiples of 2, then multiples of 3, etc.
- **What we need to return:** The count of primes.
- **Input/constraints in plain words:**
  - For count primes: integer `n`.
  - For segmented sieve: integers `L` and `R`, range is `[L, R)` (includes L, excludes R).
  - We want an efficient way, not checking each number one by one slowly.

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
Explanation: Primes in [10, 20) are 11, 13, 17, 19.
```

## 3. Brute Force Idea

For each number, test if it is prime by checking divisibility from 2 to `sqrt(x)`. Doing this for all numbers up to `n` works, but it repeats work. A sieve (a crossing-out method) is faster because it marks many non-primes at once.

## 4. Optimal Approach (step by step)

### The simple idea

Use the Sieve of Eratosthenes (a famous crossing-out method). Start assuming all numbers are prime. Then for each prime `p`, cross out its multiples: `p*p, p*p+p, ...` because they cannot be prime. What remains un-crossed are primes.

For a large range, do not make a huge array. First find small primes up to `sqrt(R)`, then use them to cross out non-primes only inside the `[L, R)` window.

### Real-life analogy

Imagine a list of students numbered 2 to 100. You ask student 2 to tap every 2nd student (4,6,8...) as "not prime captain". Then student 3 taps 9,12,15... Students already tapped are skipped. The untouched ones are prime captains.

### Step-by-step procedure

#### Simple sieve (count primes below n)

1. **Create a boolean list.** Make `isPrime[0..n-1]` all true, then set 0 and 1 to false.
2. **Start from p = 2.** While `p*p < n`, if `p` is still prime, cross out multiples starting at `p*p`.
3. **Why start at p*p?** Smaller multiples like `2*p` were already crossed out by smaller primes.
4. **Count true values.** Remaining true entries are primes.

#### Segmented sieve (primes in [L, R))

1. **Find base primes.** Get all primes up to `sqrt(R-1)` using simple sieve.
2. **Make a small window array.** Create `isPrime[0..R-L-1]` for numbers `L` to `R-1`, all true.
3. **Cross out in window.** For each base prime `p`, find first multiple of `p` in the range: `start = max(p*p, ceil(L/p)*p)`. Mark multiples as false.
4. **Count remaining.** Count true entries in window. Ignore 0 and 1 if they appear.

### Small example: see data change

Simple sieve for `n = 10`:

| Step | p | Action | Numbers still marked prime |
|------|---|--------|----------------------------|
| 1 | - | Start, mark 0,1 as not prime | 2,3,4,5,6,7,8,9 |
| 2 | 2 | Cross out 4,6,8 | 2,3,5,7,9 |
| 3 | 3 | Cross out 9 (3*3) | 2,3,5,7 |
| 4 | 4 | 4*4 >= 10, stop | 2,3,5,7 |

Count = 4.

### Pseudo-code

```text
simple sieve up to n:
    isPrime[0..n-1] = true
    isPrime[0] = isPrime[1] = false
    for p from 2 while p*p < n:
        if isPrime[p]:
            mark p*p, p*p+p, ... as false
    return count of true

segmented sieve [L, R):
    basePrimes = simple sieve up to sqrt(R-1)
    window[0..R-L-1] = true
    for each p in basePrimes:
        start = max(p*p, first multiple of p >= L)
        mark start, start+p, ... in window as false
    return count of true in window (excluding 0,1)
```

### Why this is easy to remember

- **Cross out multiples:** primes survive, multiples do not.
- **Start at p*p:** earlier multiples already handled.
- **Segmented = small window:** use small primes to filter a big range.
- **`max(p*p, ceil(L/p)*p)`:** start at the right place inside the range.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Simple sieve time | O(n log log n) | Each prime crosses out multiples; total work is small. |
| Simple sieve space | O(n) | One boolean per number. |
| Segmented sieve time | O((R-L) log log R + sqrt(R)) | Only the window and base primes are processed. |
| Segmented sieve space | O(R-L + sqrt(R)) | Small window plus base prime list. |

## 7. Edge Cases & Common Mistakes

- **n <= 2:** Answer is 0.
- **Start at p*p:** Starting at 2*p wastes time.
- **Range boundaries:** `[L, R)` means R is not included.
- **0 and 1 are not prime:** Handle them carefully in segmented ranges.
- **Integer overflow:** Use 64-bit for `p*p` and range calculations.
- **Segmented start:** Use `max(p*p, first multiple >= L)`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **List all primes up to n** - same sieve, collect indices still true instead of counting.
- **Primes in [L, R] with large R** - segmented sieve; base primes only up to `sqrt(R)`.
- **Find the kth prime** - sieve up to an estimate, then pick the kth survivor.
- **Linear (Euler) sieve** - marks each composite once; O(n) time.
- **Smallest prime factor table** - fill `spf[x]` during sieve; factor numbers quickly.
- **Many range queries** - build prefix count array and answer by subtraction.
- **Count non-primes below n** - `(n - 2) - count_primes(n)`, excluding 0 and 1.
- **Largest prime below n** - scan backwards in sieve result.
- **Super primes** - primes whose index in the prime list is also prime.

## 9. Quick Revision Notes

- Sieve = cross out multiples of each prime.
- Start crossing out at `p*p`.
- Simple sieve needs O(n) memory; segmented sieve needs O(range width).
- Segmented start: `max(p*p, ceil(L/p)*p)`.
- 0 and 1 are never prime.

## 10. Interview Tips

- Explain why starting at `p*p` is safe.
- Mention the memory benefit of segmented sieve for large ranges.
- Be careful with `L`, `R` inclusive/exclusive meaning.
- Test with `n=2`, small range, and a range not starting at 0.
