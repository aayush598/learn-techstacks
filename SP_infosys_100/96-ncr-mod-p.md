# 96. nCr mod p (modular inverse)

## 1. Problem (simple words)

You are given `n`, `r`, and a prime number `p`. `nCr` means: how many ways can you choose `r` items from `n` items when order does not matter. The formula is `nCr = n! / (r! * (n-r)!)`.

Because `nCr` can become very huge, we return the answer modulo `p` (the remainder after dividing by `p`).

- **Real-life example:** You have 5 different fruits and want to choose 2 for a snack. The number of choices is 5C2 = 10. If numbers were huge, we would report only the remainder after dividing by `p`.
- **What we need to return:** `nCr mod p`.
- **Input/constraints in plain words:**
  - `0 <= r <= n`.
  - `p` is a prime number (like 10^9+7).
  - Normal division does not work directly with modulo, so we need a special trick.

## 2. Sample Input / Output

### Example 1
```text
Input: n = 5, r = 2, p = 1000000007
Output: 10
```
Explanation: `5C2 = 10`, and `10 mod (10^9+7) = 10`.

### Example 2
```text
Input: n = 10, r = 3, p = 13
Output: 3
```
Explanation: `10C3 = 120`. `120 mod 13 = 3`.

### Example 3
```text
Input: n = 1000, r = 500, p = 1000000007
Output: 159835829
```
Explanation: The real `nCr` is huge, but modulo `p` keeps the answer in integer range.

## 3. Brute Force Idea

Compute factorials and divide: `n! / (r! * (n-r)!)`. But factorials grow extremely fast and do not fit in normal integer types. Also, after taking modulo, you cannot do normal division. So direct brute force is not practical.

## 4. Optimal Approach (step by step)

### The simple idea

In normal math, dividing by `x` is same as multiplying by `1/x`. In modulo math, we multiply by a special number called the modular inverse (a number that acts like "1/x" under modulo). When `p` is prime, Fermat's Little Theorem gives us that inverse.

### Real-life analogy

Imagine you are in a clock arithmetic world (like hours on a clock). Division is not obvious there. But if you can find a "reverse multiplier" that undoes multiplication, you can divide by multiplying with that reverse number.

### Step-by-step procedure

1. **Understand modular inverse.** The inverse of `x` mod `p` is a number `inv(x)` such that `x * inv(x) % p == 1`.
2. **Use Fermat's Little Theorem.** If `p` is prime and `x` is not divisible by `p`, then `x^(p-2) % p` is the inverse of `x`.
3. **Precompute factorials.** Build `fact[i] = i! % p` for all `i` from 0 to `n`.
4. **Precompute inverse factorials.** Compute inverse of `fact[n]` using power `p-2`. Then fill backwards: `invFact[i-1] = invFact[i] * i % p`.
5. **Answer query.** `nCr % p = fact[n] * invFact[r] % p * invFact[n-r] % p`.

### Small example: see data change

Example: `n = 5, r = 2, p = 13` (small prime for clarity)

| Step | Value | What happened |
|------|-------|---------------|
| 1 | `fact[5] = 120 % 13 = 3` | 5! mod 13 |
| 2 | `fact[2] = 2 % 13 = 2` | 2! mod 13 |
| 3 | `fact[3] = 6 % 13 = 6` | 3! mod 13 |
| 4 | `inv(fact[2]) = inv(2) mod 13 = 7` | because 2*7=14, 14%13=1 |
| 5 | `inv(fact[3]) = inv(6) mod 13 = 11` | because 6*11=66, 66%13=1 |
| 6 | `ans = 3 * 7 % 13 * 11 % 13 = 3` | same as 120%13 = 3 |

### Pseudo-code

```text
function modPow(base, exp, mod):
    result = 1
    while exp > 0:
        if exp is odd: result = result * base % mod
        base = base * base % mod
        exp = exp / 2
    return result

build fact array where fact[i] = i! % p
invFact[n] = modPow(fact[n], p-2, p)
for i from n down to 1:
    invFact[i-1] = invFact[i] * i % p

nCr = fact[n] * invFact[r] % p * invFact[n-r] % p
```

### Why this is easy to remember

- **No normal division in modulo:** divide by multiplying with inverse.
- **Prime trick:** inverse of `x` is `x^(p-2) mod p` when `p` is prime.
- **Factorials once:** precompute `fact` and `invFact` arrays.
- **Query is just multiplication:** three array values and two mods.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    long long modPow(long long base, long long exp, long long mod) {
        long long result = 1 % mod;
        base %= mod;
        while (exp > 0) {
            if (exp & 1LL) result = (__int128)result * base % mod;
            base = (__int128)base * base % mod;
            exp >>= 1LL;
        }
        return result;
    }

    pair<vector<long long>, vector<long long>> buildFactorials(int n, long long mod) {
        vector<long long> fact(n + 1, 1), invFact(n + 1, 1);
        for (int i = 1; i <= n; ++i) fact[i] = fact[i - 1] * i % mod;

        invFact[n] = modPow(fact[n], mod - 2, mod);
        for (int i = n; i >= 1; --i) invFact[i - 1] = invFact[i] * i % mod;
        return {fact, invFact};
    }

    long long nCrModP(int n, int r, long long p) {
        if (r < 0 || r > n) return 0;
        if (r == 0 || r == n) return 1 % p;
        auto [fact, invFact] = buildFactorials(n, p);
        return fact[n] * invFact[r] % p * invFact[n - r] % p;
    }

    long long nCrWithPrecomputed(int n, int r, const vector<long long>& fact,
                                 const vector<long long>& invFact, long long p) {
        if (r < 0 || r > n) return 0;
        return fact[n] * invFact[r] % p * invFact[n - r] % p;
    }
};

int main() {
    Solution sol;
    const long long MOD = 1000000007LL;

    cout << sol.nCrModP(5, 2, MOD) << "\n";    // 10
    cout << sol.nCrModP(10, 3, 13) << "\n";     // 3
    cout << sol.nCrModP(1000, 500, MOD) << "\n"; // 159835829

    auto [fact, invFact] = sol.buildFactorials(10, MOD);
    vector<pair<int, int>> queries = {{10, 3}, {10, 5}, {6, 2}, {0, 0}};
    for (auto [n, r] : queries) {
        cout << sol.nCrWithPrecomputed(n, r, fact, invFact, MOD) << "\n";
    }
    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Precomputation Time | O(n) | Build factorial and inverse factorial arrays once. |
| Query Time | O(1) | After precomputation, answer is just a few multiplications. |
| Space | O(n) | Two arrays of length n+1. |

## 7. Edge Cases & Common Mistakes

- **Using normal division:** `a / b % p` is wrong in modulo math. Use inverse.
- **p must be prime:** The `x^(p-2)` trick needs `p` to be prime.
- **r > n or r < 0:** Return 0.
- **r == 0 or r == n:** Return 1.
- **Overflow:** Use 64-bit multiplication when multiplying mod values.
- **Precompute range:** Arrays must cover the maximum `n` you need.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **nCr with repeated queries** - many `(n,r)` queries, same prime `p` - precompute factorials once, answer each in O(1).
- **nCr mod p when p is not prime** - Fermat may not apply - use extended GCD inverse when possible, or other methods.
- **Lucas Theorem (large n, small prime p)** - break n,r into base-p digits and combine small nCr values.
- **nCr mod prime power / general modulus** - denominator may share factors with modulus - use prime factorization methods.
- **Catalan number mod p** - `Catalan(n)=C(2n,n)/(n+1)` - compute with factorials and inverse of `n+1`.
- **nPr mod p** - order matters: `nPr=n!/(n-r)!` - use `fact[n] * invFact[n-r] mod p`.
- **Stars and Bars combinations** - count distributions as combinations - convert to `C(n+k-1,k-1)` then apply modular nCr.
- **Modular inverse of an array** - need inverses of many values - prefix/suffix product trick.
- **Pascal triangle mod 2 / parity of nCr** - check if `C(n,r)` is odd - odd when `(n & r) == r`.

## 9. Quick Revision Notes

- `nCr = n! / (r! * (n-r)!)`, but use modular inverse instead of division.
- If `p` is prime, `inv(x) = x^(p-2) mod p`.
- Precompute `fact` and `invFact` for fast queries.
- Query: `fact[n] * invFact[r] % p * invFact[n-r] % p`.
- Always mod after multiplications.

## 10. Interview Tips

- Clearly say "division becomes multiplication by modular inverse".
- State Fermat's Little Theorem and the prime condition.
- If there are many queries, mention factorial precomputation immediately.
- Check edge cases: `r==0`, `r==n`, `r>n`.
