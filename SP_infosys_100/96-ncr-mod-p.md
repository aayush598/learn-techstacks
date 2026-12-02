# 96. nCr mod p (modular inverse)

**Difficulty:** Medium | **Pattern:** Modular arithmetic / Fermat's Little Theorem / Factorial precomputation | **One-line idea:** Compute combinations modulo a prime by precomputing factorials and using modular inverses for division.

## 1. Problem (simple words)
You are given integers `n`, `r`, and a prime number `p`.
- `nCr` means the number of ways to choose `r` items from `n` items when order does not matter.
- Formula: `nCr = n! / (r! * (n-r)!)`.

The value can be very large, so return `nCr mod p`.

We need an efficient way because normal division does not work directly with modulo.

Constraints (typical):
- `0 <= r <= n <= 10^6` for precomputation solutions
- `p` is prime, often `10^9 + 7`
- Answer should be in range `[0, p-1]`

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
Compute `nCr` using the multiplicative formula:
- `C(n,r) = n*(n-1)*...*(n-r+1) / r!`

This avoids huge factorials a bit, but normal division is a problem when we want answer mod `p` after every step. If we compute exact big integers, numbers become very large. If we take mod during multiplication, we cannot divide by `r!` normally.

Time: `O(r)` for one query with exact big integer arithmetic cost. Space: `O(1)`.
It is not the clean modular method we want for large `n` and repeated queries.

## 4. Optimal Approach (step by step)
**Pattern:** Factorials + modular inverse. For prime `p`, use **Fermat's Little Theorem**.

### Key idea: modular division
In normal numbers, dividing by `x` means multiplying by `1/x`.
In modulo arithmetic, we multiply by the **modular inverse** of `x`.

The modular inverse of `x` mod `p` is a number `inv(x)` such that:
```text
x * inv(x) ≡ 1 (mod p)
```
Then:
```text
a / b mod p  =>  a * inv(b) mod p
```

### Fermat's Little Theorem
If `p` is prime and `x` is not divisible by `p`, then:
```text
x^(p-1) ≡ 1 (mod p)
```
Divide both sides by `x` (in modular sense):
```text
x^(p-2) ≡ x^(-1) (mod p)
```
So the modular inverse of `x` is:
```text
inv(x) = pow(x, p-2, p)
```

### Precompute factorial method
For many queries, or large `n`, precompute factorials up to `n`:
- `fact[i] = i! mod p`
- `invFact[n] = inverse(fact[n]) = (n!)^(p-2) mod p`
- fill `invFact[i-1] = invFact[i] * i mod p`

Then:
```text
nCr mod p = fact[n] * invFact[r] % p * invFact[n-r] % p
```

### Why invFact can be filled backward
We know:
```text
invFact[i] = inverse(i!)
invFact[i-1] = inverse((i-1)!) = inverse(i! / i) = inverse(i!) * i
```
So one inverse of `n!` gives all inverse factorials downward.

### Dry run (n = 5, r = 2, p = 1000000007)
- `fact = [1,1,2,6,24,120]`
- `invFact[5] = inverse(120)`
- backward fill gives `invFact[2]=inverse(2)`, `invFact[3]=inverse(6)`
- answer = `fact[5] * invFact[2] % p * invFact[3] % p = 120 * inv(2) * inv(6) mod p = 10`

### Pseudo-code
```text
build fact[0..n]
invFact[n] = modPow(fact[n], p-2, p)
for i from n down to 1:
    invFact[i-1] = invFact[i] * i mod p
return fact[n] * invFact[r] % p * invFact[n-r] % p
```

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

| Measure | Value | Reason |
|---|---:|---|
| Precomputation Time | `O(n)` | Build factorial array and inverse factorial array once up to `n`. |
| Query Time | `O(1)` | After precomputation, `nCr` is just a few multiplications and mods. |
| Space | `O(n)` | Two arrays: `fact` and `inv_fact`. |

## 7. Edge Cases & Common Mistakes
- **Using division directly:** `a / b % p` is wrong in modular arithmetic; use modular inverse.
- **Forgetting p must be prime for Fermat:** `x^(p-2)` inverse works when `p` is prime and `x % p != 0`.
- **r > n or r < 0:** should return 0 by definition.
- **r == 0 or r == n:** answer is 1.
- **Not taking mod at every multiplication:** values can overflow in C++; use `long long` and `__int128` for multiplication if needed.
- **Precomputation range too small:** factorial arrays must go up to maximum `n` needed.
- **When p is not prime:** Fermat's Little Theorem does not apply directly; use extended GCD inverse when gcd(x,p)=1, or Lucas theorem/general methods as needed.

## 8. Pattern Family / Variations (important - cover many similar questions)
- **nCr with repeated queries** - many `(n,r)` queries, same prime `p` - precompute factorials and inverse factorials once, answer each in `O(1)`.
- **nCr mod p when p is not prime but gcd(denom,p)=1** - inverse by Fermat not valid - use extended GCD to compute modular inverse.
- **Lucas Theorem (large n, small prime p)** - `n,r` can be very large, `p` is small prime - break digits in base `p`: `C(n,r) ≡ Π C(n_i,r_i) mod p`.
- **nCr mod prime power / general modulus** - denominator may share factors with modulus - use Legendre's formula / prime factorization of factorials.
- **Catalan number mod p** - `Catalan(n)=C(2n,n)/(n+1)` - compute with factorials and inverse; handle inverse of `n+1`.
- **Permutations nPr mod p** - order matters: `nPr=n!/(n-r)!` - use `fact[n] * invFact[n-r] mod p`.
- **Stars and Bars combinations** - count distributions as combinations - convert to `C(n+k-1,k-1)` then apply modular nCr.
- **Modular inverse of an array** - need inverses of many values - prefix/suffix product trick or factorial inverse method.
- **Pascal triangle mod 2 / parity of nCr** - check if `C(n,r)` is odd - use bit test: odd when `(n & r) == r`.
- **Probability/combinatorics DP with mod** - DP transitions need combinations - precompute factorials globally for fast queries.

## 9. Quick Revision Notes
- `nCr = n! / (r! * (n-r)!)`, but divide using modular inverse, not normal division.
- **Fermat's Little Theorem:** if `p` is prime, `x^(p-1) ≡ 1 mod p`, so `inv(x)=x^(p-2) mod p`.
- **Precompute factorials:** `fact[i]=i!*mod p`; `invFact[n]=pow(fact[n],p-2,p)`; fill downward by `invFact[i-1]=invFact[i]*i`.
- Query formula: `fact[n] * invFact[r] % p * invFact[n-r] % p`.
- For non-prime modulus, Fermat inverse is not the right tool.

## 10. Interview Tips
- Explain why normal division fails under modulo; this shows you understand modular arithmetic.
- Mention Fermat's Little Theorem clearly and state the prime condition.
- If interviewer asks about many queries, immediately switch to factorial precomputation.
- Time budget: 3 minutes for formula + Fermat, 5-7 minutes for code and edge cases.
