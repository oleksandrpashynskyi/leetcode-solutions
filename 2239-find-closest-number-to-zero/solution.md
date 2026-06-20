# LeetCode 2239 – Find Closest Number to Zero 🧊➕➖

## 🔗 Problem Link
[LeetCode 2239 – Find Closest Number to Zero](https://leetcode.com/problems/find-closest-number-to-zero/)

---

## 📘 Problem Description

Given an integer array `nums`, return the number with the **value closest to 0**.

If there are multiple answers, return the number that is **closest to zero and positive**.

---

## 🧪 Examples

```python
Input: nums = [-4, -2, 1, 4, 8]  
Output: 1

Input: nums = [-1, 1]  
Output: 1

Input: nums = [-2, -1]  
Output: -1
```

---

## 🎯 Objective

- Traverse the array and find the number **with the smallest absolute value**.
- If two numbers are equally close to zero (like -1 and 1), return the **positive one**.

---

## 🧠 Strategy: Track Minimum Absolute Value with Preference

### Steps:
1. Start by setting `closest` to the first element.
2. Iterate through the array.
3. If the current number’s absolute value is **less** than the current `closest` → update it.
4. After the loop, check if the `closest` is negative **and** its positive equivalent exists in `nums`.
   - If yes, return the positive version.
   - Else, return `closest` as is.

---

## 💻 Python Code

```python
class Solution:
    def findClosestNumber(self, nums: List[int]) -> int:
        closest = nums[0]
        for x in nums:
            if abs(x) < abs(closest):
                closest = x

        if closest < 0 and abs(closest) in nums:
            return abs(closest)
        else:
            return closest
```

---

## ✅ Output

```python
Input:  nums = [-4, -2, 1, 4, 8]  
Output: 1

Input:  nums = [-1, 1]  
Output: 1

Input:  nums = [-2, -1]  
Output: -1
```

---

## 🧠 Key Concepts

- **`abs()`**: Measures distance from zero, regardless of sign.
- **Tie-breaker**: If two numbers are equally close, prefer the positive.
- **Linear scan**: Efficient solution with no sorting needed.

---

## ⏱️ Time & Space Complexity

| Metric            | Value |
|-------------------|--------|
| Time Complexity   | O(n)   |
| Space Complexity  | O(1)   |

---

✅ Efficient, clean, and great for edge-case handling.
