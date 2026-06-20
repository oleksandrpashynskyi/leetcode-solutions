# LeetCode 1768 – Merge Strings Alternately 🔁🅰️🅱️

## 🔗 Problem Link
[LeetCode 1768 – Merge Strings Alternately](https://leetcode.com/problems/merge-strings-alternately/)

---

## 📘 Problem Description

You are given two strings `word1` and `word2`.  
> Merge them by adding letters in alternating order, starting with `word1`.

If one string is longer than the other, **append the extra letters** at the end of the merged string.

---

## 🧪 Examples

```python
Input:  word1 = "abc", word2 = "pqr"  
Output: "apbqcr"

Input:  word1 = "ab", word2 = "pqrs"  
Output: "apbqrs"

Input:  word1 = "abcd", word2 = "pq"  
Output: "apbqcd"
```

---

## 🎯 Objective

- Alternate characters from both strings.
- Once the shorter string runs out, continue appending the remaining characters from the longer string.

---

## 🧠 Strategy: Two Pointers + Flag

### Steps:
1. Use two pointers (`a`, `b`) to track positions in `word1` and `word2`.
2. Use a flag (`word`) to alternate between picking from each word.
3. When one word runs out, append the rest of the remaining word.
4. Use a list to build the result and return `''.join(list)` for efficiency.

---

## 💻 Python Code

```python
class Solution:
    def mergeAlternately(self, word1: str, word2: str) -> str:
        A, B = len(word1), len(word2)
        a, b = 0, 0
        s = []

        word = 1
        while a < A and b < B:
            if word == 1:
                s.append(word1[a])
                a += 1
                word = 2
            else:
                s.append(word2[b])
                b += 1
                word = 1

        while a < A:
            s.append(word1[a])
            a += 1

        while b < B:
            s.append(word2[b])
            b += 1

        return ''.join(s)
```

---

## ✅ Output

```python
Input:  word1 = "ab", word2 = "pqrs"  
Output: "apbqrs"
```

---

## 🧠 Key Concepts

- **Two pointers** (`a` and `b`) to track each string.
- **Flag variable** to switch between word1 and word2.
- **List accumulation** is more efficient than string concatenation.

---

## ⏱️ Time & Space Complexity

| Metric            | Value   |
|-------------------|---------|
| Time Complexity   | O(n + m) where n = len(word1), m = len(word2) |
| Space Complexity  | O(n + m) for the output list and final string |

---

✅ Efficient and clean implementation for alternating string merge problems!
