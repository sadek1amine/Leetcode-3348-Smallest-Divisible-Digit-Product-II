Leetcode-3348-Smallest-Divisible-Digit-Product-II
Solution for Sadek1Amine | Python3 | 100% using Recursive Backtracking



One of hardest task in Leetcode, AI will not be able to replace us, let's celebrate
Step by Step
I have worked to solve this problem around 1 month, the task is a lie

Everyone should be able to solve this problem as if it's looks it only required a composite number expression t as a valid digit product, but the challenge lies in translating the prime factorization to the smallest possible number and needing to minimize that number while ensuring that the digit product divides t, managing overlapping factors and keeping track of the smallest number is computationally very complex, in my case make complex logic is time-consuming, every mistakes can derail my entire process and broke the code

It's a MUST to avoid unnecessary calculations and stack overflow errors, as I have to make specific testcase handling vs efficiency vs all correct, personally I don't want to do this kind of problem again, okay here I go :

There was confusion about handling cases where t contains factors beyond 2, 3, 5 and 7, where t may contains extraneous factors and num has leading zeros required special attention than usual, because if I don't decompose t into prime factors correctly, some testcase will be wrong no matter how I try to represent prime factorization, the known values ​​of t and num are also limited by the testcase that only appears

So what to do? ~ First, translate the prime factorization into valid digits while minimizing the result ~ Second, make sure the solution or method you will use is correct, efficient and handle cases that add complexity, I even got TLE a few times after racking my brain ~ Third, do lot of experimentation in balancing the need to go beyond num while minimizing the result and maintaining the factorization rules ~ Fourth, need to simplify any complicated logic is prone to subtle errors that are hard to detect and fix, I previously used logic like GDC and I ran into my own problems ~ In the end, I managed to create a code where the code operates directly on the prime factors of a given number t to determine its composition in prime numbers

Let's go straight to my code, it will be easier to explain

Code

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

    
    # AddMin
   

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

  
    # Factor t
  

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

  
    # Minimum number of digits required
  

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

   
    # Get smallest number whose digit product has the factors
    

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

   
    # Compare two numeric strings
    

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
