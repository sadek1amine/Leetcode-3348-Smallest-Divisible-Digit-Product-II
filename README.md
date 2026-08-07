# LeetCode 3348 — Smallest Divisible Digit Product II

**Solution for Sadek1Amine | Python 3 | 100% | Recursive Backtracking**

![LeetCode 3348 Solution](img/Screenshot%202026-08-07%20171755.png)

> One of the hardest tasks I've encountered on LeetCode. AI will not be able to replace us

 The task looks simple at first, but it is much more complicated than it appears.

The problem seems to only require understanding the prime factorization of `t` and finding digits whose product is divisible by `t`. However, the real challenge is:

* Translating the prime factorization into valid digits.
* Finding the **smallest possible number**.
* Making sure the result is `>= num`.
* Managing overlapping prime factors between digits.
* Handling zero-free numbers.
* Handling cases where `t` contains prime factors other than `2`, `3`, `5`, and `7`.
* Avoiding unnecessary calculations.
* Avoiding recursion-related performance problems.
* Handling difficult edge cases without making the implementation unnecessarily complicated.

In my case, creating the logic was very time-consuming. A single mistake could completely break the solution.

Personally, I don't want to solve this kind of problem again.

But here we go.

---

##  Main Idea

The key observation is that a zero-free digit can only contribute the prime factors:

```text
2, 3, 5, 7
```

The relevant digits are:

| Digit | Prime factors |
| ----- | ------------- |
| `1`   | none          |
| `2`   | `2`           |
| `3`   | `3`           |
| `4`   | `2²`          |
| `5`   | `5`           |
| `6`   | `2 × 3`       |
| `7`   | `7`           |
| `8`   | `2³`          |
| `9`   | `3²`          |

Therefore, if `t` contains any prime factor other than:

```text
2, 3, 5, 7
```

then there is no possible answer.

---

## Step 1 — Prime Factorization

First, factor `t` into:

```text
2^p2 × 3^p3 × 5^p5 × 7^p7
```

The remaining value `r` must be `1`.

For example:

```text
1968750
```

can be decomposed into:

```text
2 × 3² × 5⁶ × 7
```

Therefore:

```text
p2 = 1
p3 = 2
p5 = 6
p7 = 1
```

---

## Step 2 — Convert Factors into Digits

The next challenge is finding the smallest number whose digit product contains all required factors.

For example:

```text
2³ → 8
3² → 9
2 × 3 → 6
2² → 4
```

We combine factors whenever possible to minimize the number of digits.

The `GetMin()` function constructs the smallest possible number from the required factors.

For example:

```text
1968750 = 2 × 3² × 5⁶ × 7
```

requires:

```text
2
3
5
5
5
5
5
5
7
```

which gives:

```text
255555579
```

---

## Step 3 — Find the Minimum Required Length

Before attempting to construct a number, we calculate the minimum number of digits required.

This is important because it allows the recursive search to stop early when there aren't enough positions remaining.

The function:

```python
MinLength()
```

performs this calculation.

This avoids a lot of unnecessary recursive calls and was important for avoiding TLE.

---

## Step 4 — Recursive Backtracking

The most difficult part is finding the smallest number that is:

```text
>= num
```

while also satisfying the required prime factors.

`AddMin()` recursively tries possible digits.

At each position:

1. Take the current digit.
2. Try possible digits from the current digit to `9`.
3. Remove the prime factors contributed by that digit.
4. Recursively solve the remaining suffix.
5. If a valid suffix exists, keep that digit.
6. Otherwise, backtrack and try another digit.

This allows us to construct the smallest valid number without generating all possible numbers.

---

## Important Edge Cases

### Prime factor outside 2, 3, 5, 7

For example:

```text
t = 11
```

Since `11` cannot be produced by any digit product, the answer is:

```text
-1
```

---

### `num` contains zero

The answer must be **zero-free**, so when the recursion encounters a zero, the remaining positions are constructed using the smallest valid factor representation.

---

### A solution requires more digits than `num`

For example:

```text
num = "12"
t = 1968750
```

The smallest valid result cannot fit into two digits.

The minimum valid number is:

```text
255555579
```

Therefore the answer is:

```text
255555579
```

---

# Python 3 Solution

```python
class Solution:
    def smallestNumber(self, num: str, t: int) -> str:

        factors = self.GetFactors(t)

        p2, p3, p5, p7, r = factors

        min_num = self.GetMin(p2, p3, p5, p7)

        # If t contains a prime other than 2, 3, 5, 7
        if r != 1:
            return "-1"

        # Compare min with num after removing leading 0/1
        trimmed = num.lstrip("01")

        if self.Compare(min_num, trimmed) >= 0:

            if len(min_num) >= len(num):
                return min_num
            else:
                return "1" * (len(num) - len(min_num)) + min_num

        # Try to modify num while keeping the same length
        res = list(num)

        if self.AddMin(
            0,
            (p2, p3, p5, p7),
            res
        ):
            return ''.join(res)

        # Need a longer number
        prefix = "1" * (len(num) - len(min_num) + 1)

        return prefix + min_num


    # ------------------------------------------------------------
    # AddMin
    # ------------------------------------------------------------

    def AddMin(self, start, factors, num):

        p2, p3, p5, p7 = factors

        if start >= len(num):
            return (
                p2 == 0
                and p3 == 0
                and p5 == 0
                and p7 == 0
            )

        suffix = len(num) - start

        # Not enough positions remaining
        if self.MinLength(p2, p3, p5, p7) > suffix:
            num[start] = '1'
            return False

        current = int(num[start])

        # Current digit is zero
        if current == 0:

            min_num = self.GetMin(
                p2, p3, p5, p7
            )

            pos_min = len(min_num) - 1
            pos_num = len(num) - 1

            while pos_num >= start:

                if pos_min >= 0:
                    num[pos_num] = min_num[pos_min]
                    pos_min -= 1
                else:
                    num[pos_num] = '1'

                pos_num -= 1

            return True

        # Current digit is non-zero
        else:

            for cd in range(current, 10):

                nd = cd

                np2 = p2
                np3 = p3
                np5 = p5
                np7 = p7

                # Remove factor 2
                while np2 > 0 and nd % 2 == 0:
                    np2 -= 1
                    nd //= 2

                # Remove factor 3
                while np3 > 0 and nd % 3 == 0:
                    np3 -= 1
                    nd //= 3

                # Remove factor 5
                while np5 > 0 and nd % 5 == 0:
                    np5 -= 1
                    nd //= 5

                # Remove factor 7
                while np7 > 0 and nd % 7 == 0:
                    np7 -= 1
                    nd //= 7

                if self.AddMin(
                    start + 1,
                    (np2, np3, np5, np7),
                    num
                ):
                    num[start] = str(cd)
                    return True

            num[start] = '1'

            return False


    # ------------------------------------------------------------
    # Factor t
    # ------------------------------------------------------------

    def GetFactors(self, n):

        p2 = 0
        p3 = 0
        p5 = 0
        p7 = 0

        while n % 2 == 0:
            p2 += 1
            n //= 2

        while n % 3 == 0:
            p3 += 1
            n //= 3

        while n % 5 == 0:
            p5 += 1
            n //= 5

        while n % 7 == 0:
            p7 += 1
            n //= 7

        return p2, p3, p5, p7, n


    # ------------------------------------------------------------
    # Minimum number of digits required
    # ------------------------------------------------------------

    def MinLength(self, p2, p3, p5, p7):

        n9 = p3 // 2
        p3 %= 2

        n8 = p2 // 3
        p2 %= 3

        n7 = p7

        n6 = min(p2, p3)

        p2 -= n6
        p3 -= n6

        n5 = p5

        n4 = p2 // 2
        p2 %= 2

        n3 = p3
        n2 = p2

        return (
            n2
            + n3
            + n4
            + n5
            + n6
            + n7
            + n8
            + n9
        )


    # ------------------------------------------------------------
    # Get smallest number whose digit product has the factors
    # ------------------------------------------------------------

    def GetMin(self, p2, p3, p5, p7):

        n9 = p3 // 2
        p3 %= 2

        n8 = p2 // 3
        p2 %= 3

        n7 = p7

        n6 = min(p2, p3)

        p2 -= n6
        p3 -= n6

        n5 = p5

        n4 = p2 // 2
        p2 %= 2

        n3 = p3
        n2 = p2

        return (
            '2' * n2
            + '3' * n3
            + '4' * n4
            + '5' * n5
            + '6' * n6
            + '7' * n7
            + '8' * n8
            + '9' * n9
        )


    # ------------------------------------------------------------
    # Compare two numeric strings
    # ------------------------------------------------------------

    def Compare(self, a, b):

        if len(a) != len(b):
            if len(a) < len(b):
                return -1
            else:
                return 1

        if a < b:
            return -1
        elif a > b:
            return 1
        else:
            return 0
```

---

# Complexity

The algorithm works directly with the prime-factor representation of `t`.

The factorization is very small because only:

```text
2, 3, 5, 7
```

matter.

The recursive backtracking is heavily reduced by:

* `MinLength()`
* Direct factor consumption
* Constructing the minimum possible suffix
* Avoiding unnecessary branches
* Handling zero separately

This was especially important because `num` can contain up to:

```text
2 × 10⁵
```

digits.

---

# Final Thoughts

This problem taught me that a problem can look mathematically simple but become extremely difficult when you have to translate the mathematics into an efficient construction algorithm.

The hardest part wasn't understanding:

```text
t = 2^a × 3^b × 5^c × 7^d
```

The difficult part was turning those factors into the **smallest possible zero-free number greater than or equal to `num`** while keeping the implementation efficient enough for LeetCode's constraints.

I spent around **one month** working on this problem, experimenting with different approaches, encountering wrong answers and TLEs, and simplifying the logic until I reached this solution.

It was frustrating, but finally seeing the solution accepted was worth it.

**One of the hardest LeetCode problems I've worked on.**



**— Sadek1Amine**
