# 1979. Find Greatest Common Divisor of Array

**Difficulty:** Easy

## Problem Statement

Given an integer array `nums`, return the greatest common divisor of the smallest number and largest number in `nums`.

The greatest common divisor of two numbers is the largest positive integer that evenly divides both numbers.

## Examples

### Example 1

```
Input:  nums = [2,5,6,9,10]
Output: 2
```

**Explanation:** The smallest number in `nums` is 2. The largest number in `nums` is 10. The greatest common divisor of 2 and 10 is 2.

### Example 2

```
Input:  nums = [7,5,6,8,3]
Output: 1
```

**Explanation:** The smallest number in `nums` is 3. The largest number in `nums` is 8. The greatest common divisor of 3 and 8 is 1.

### Example 3

```
Input:  nums = [3,3]
Output: 3
```

**Explanation:** The smallest number in `nums` is 3. The largest number in `nums` is 3. The greatest common divisor of 3 and 3 is 3.

## Constraints

```
2 <= nums.length <= 1000
1 <= nums[i] <= 1000
```

## Function Signature

```python
class Solution(object):
    def findGCD(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        pass
```

---

## Approach

The array's contents in between don't matter — only the smallest and largest values do. So the problem reduces to:
1. Find `min(nums)` and `max(nums)`.
2. Return their GCD, using the Euclidean algorithm: repeatedly replace `(a, b)` with `(b, a % b)` until `b` is `0`; at that point `a` is the GCD. This works because `gcd(a, b) == gcd(b, a % b)`.

The manual Euclidean implementation is used below instead of `math.gcd` so the code works on both Python 2 and Python 3 judges (`math.gcd` doesn't exist in Python 2 — it was added in Python 3.5).

## Solution (Python)

```python
class Solution(object):
    def findGCD(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        a, b = min(nums), max(nums)
        while b:
            a, b = b, a % b
        return a
```

If you know the judge runs Python 3.5+, you can use the shorter built-in version instead:

```python
import math

class Solution(object):
    def findGCD(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        return math.gcd(min(nums), max(nums))
```

## Complexity

- **Time:** `O(n)` to scan for min/max, plus `O(log(min(a,b)))` for the Euclidean GCD — the scan dominates.
- **Space:** `O(1)`

## Tests

```python
import unittest


class TestFindGCD(unittest.TestCase):
    def setUp(self):
        self.sol = Solution()

    def test_example_1(self):
        self.assertEqual(self.sol.findGCD([2, 5, 6, 9, 10]), 2)

    def test_example_2(self):
        self.assertEqual(self.sol.findGCD([7, 5, 6, 8, 3]), 1)

    def test_example_3(self):
        self.assertEqual(self.sol.findGCD([3, 3]), 3)

    def test_two_elements(self):
        self.assertEqual(self.sol.findGCD([4, 8]), 4)

    def test_coprime_min_max(self):
        self.assertEqual(self.sol.findGCD([1, 1000]), 1)

    def test_all_same_value(self):
        self.assertEqual(self.sol.findGCD([7, 7, 7, 7]), 7)

    def test_unordered_input(self):
        self.assertEqual(self.sol.findGCD([9, 2, 6, 10, 5]), 2)

    def test_min_max_at_bounds(self):
        self.assertEqual(self.sol.findGCD([1000, 1, 500, 250]), 1)


if __name__ == "__main__":
    unittest.main()
```
