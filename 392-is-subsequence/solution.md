# LeetCode 392 – Is Subsequence 🔤➡️📃

## 🔗 Problem Link
[LeetCode 392 – Is Subsequence](https://leetcode.com/problems/is-subsequence/)

---

## 📘 Problem Description

> Given two strings `s` and `t`, return `True` if `s` is a **subsequence** of `t`, or `False` otherwise.

A subsequence of a string is a new string formed from the original by **deleting some (or no) characters** without changing the relative order of the remaining characters.

---

## 🧪 Examples

```python
Input:  s = "abc", t = "ahbgdc"  
Output: True

Input:  s = "axc", t = "ahbgdc"  
Output: False
```

---

## 🎯 Objective

Check whether `s` can be formed by deleting characters from `t` **in order**.

---

## 🧠 Strategy: Two-Pointer Approach

### Steps:
1. Handle edge cases:
   - If `s` is empty → return `True`.
   - If `s` is longer than `t` → return `False`.
2. Use pointer `j` for string `s`, and loop `i` through string `t`.
3. If characters match, move the pointer `j` forward.
4. If `j` reaches the end of `s`, return `True`.
5. If the loop finishes and `j` didn’t reach the end, return `False`.

---

## 💻 Python Code

```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        S = len(s)
        T = len(t)

        if s == "":
            return True
        if S > T:
            return False

        j = 0
        for i in range(T):
            if t[i] == s[j]:
                if j == S - 1:
                    return True
                j += 1

        return False
```

---

## ✅ Output

```python
Input:  s = "abc", t = "ahbgdc"  
Output: True

Input:  s = "axc", t = "ahbgdc"  
Output: False
```

---

## 🧠 Key Concepts

- **Subsequence vs substring**: Subsequence allows gaps, substring doesn't.
- **Two-pointer technique**: Efficient way to track progress in both strings.
- **Early exit optimization**: Immediately return `True` when `j` reaches the end.

---

## ⏱️ Time & Space Complexity

| Metric            | Value     |
|-------------------|-----------|
| Time Complexity   | O(n) where n = len(t) |
| Space Complexity  | O(1)      |

---

✅ Concise, efficient, and commonly asked in interviews.
