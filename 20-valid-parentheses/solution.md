# LeetCode 20 – Valid Parentheses 🧩🔗

## 🔗 Problem Link
[LeetCode 20 – Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)

---

## 📘 Problem Description

Given a string `s` containing just the characters `'(', ')', '{', '}', '[' and ']'`, determine if the input string is **valid**.

A string is valid if:
- Open brackets are closed by the same type of brackets.
- Open brackets are closed in the correct order.

---

## 🧪 Examples

```python
Input: s = "()"  
Output: True

Input: s = "()[]{}"  
Output: True

Input: s = "(]"  
Output: False
```

---

## 🎯 Objective

Return `True` if the string contains valid and properly nested parentheses, or `False` otherwise.

---

## 🧠 Strategy: Stack + Hash Map

### Steps:
1. Use a `stack` to store opening brackets as they appear.
2. Use a `mapping` dictionary to relate closing brackets to their matching opening ones.
3. As you read each character:
   - If it's an **opening bracket**, push it to the stack.
   - If it's a **closing bracket**, pop from the stack and check if it matches the correct opening type using `mapping`.
4. At the end, the stack should be empty if everything matched correctly.

---

## 💻 Python Code

```python
class Solution:
    def isValid(self, s):
        stack = []
        mapping = {")": "(", "}": "{", "]": "["}

        for ch in s:
            if ch in mapping.values():  # Opening bracket
                stack.append(ch)
            else:  # Closing bracket
                if not stack or stack.pop() != mapping[ch]:
                    return False

        return not stack
```

---

## ✅ Output

```python
Input:  "()[]{}"  
Output: True

Input:  "(]"  
Output: False
```

---

## 🧠 Key Concepts

- **Stack**: Keeps track of unmatched opening brackets.
- **Hash Map (`mapping`)**: Associates closing brackets with their opening pair.
- **Early Exit**: Immediately returns `False` if mismatch or extra closing is detected.

---

## ⏱️ Time & Space Complexity

| Metric            | Value       |
|-------------------|-------------|
| Time Complexity   | O(n)        |
| Space Complexity  | O(n) (stack for worst-case all openings) |

---

✅ Elegant and fast — a textbook use of stacks and hash maps.

Happy coding!🥳🐍🔥
