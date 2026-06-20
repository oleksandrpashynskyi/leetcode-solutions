# LeetCode 13 – Roman to Integer 🏛️➡️🔢

## 🔗 Problem Link
[LeetCode 13 – Roman to Integer](https://leetcode.com/problems/roman-to-integer/)

---

## 📘 Problem Description

Roman numerals are represented by seven symbols:  
`I`, `V`, `X`, `L`, `C`, `D`, and `M`.

> Given a Roman numeral string `s`, convert it to an integer.

---

## 🔤 Roman Symbols & Their Values

| Symbol | Value |
|--------|-------|
| I      | 1     |
| V      | 5     |
| X      | 10    |
| L      | 50    |
| C      | 100   |
| D      | 500   |
| M      | 1000  |

**Subtractive notation**:
- `IV = 4` (not 6)
- `IX = 9`
- `XL = 40`, `XC = 90`
- `CD = 400`, `CM = 900`

---

## 🧪 Examples

```python
Input: s = "III"  
Output: 3

Input: s = "LVIII"  
Output: 58

Input: s = "MCMXCIV"  
Output: 1994
```

---

## 🎯 Objective

Return the integer value of the Roman numeral string.

---

## 🧠 Strategy: Greedy Scan with Lookahead

### Steps:
1. Create a hash map that stores Roman symbol values.
2. Loop through the string:
   - If a smaller numeral comes **before** a larger one (e.g., "IV"), **subtract** the smaller from the larger and skip two characters.
   - Otherwise, just **add** the current symbol’s value.
3. Return the total.

---

## 💻 Python Code

```python
class Solution:
    def romanToInt(self, s: str) -> int:
        d = {'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000}
        
        sum = 0
        n = len(s)
        i = 0

        while i < n:
            if i < n - 1 and d[s[i]] < d[s[i + 1]]:
                sum += d[s[i + 1]] - d[s[i]]
                i += 2
            else:
                sum += d[s[i]]
                i += 1

        return sum
```

---

## ✅ Output

```python
Input:  "MCMXCIV"  
Output: 1994
```

---

## 🧠 Key Concepts

- **Greedy approach**: Handle subtractive cases when necessary.
- **Character map**: Simple dictionary lookup for each symbol.
- **Index control**: Increment by 2 for subtractive pairs like `IV`, otherwise by 1.

---

## ⏱️ Time & Space Complexity

| Metric            | Value |
|-------------------|--------|
| Time Complexity   | O(n)   |
| Space Complexity  | O(1)   |

---

✅ Simple, elegant, and classic string-parsing problem!
