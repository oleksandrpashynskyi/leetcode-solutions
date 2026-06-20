# LeetCode 1 – Two Sum 🧮🎯

## 🔗 Problem Link
[LeetCode 1 – Two Sum](https://leetcode.com/problems/two-sum/)

---

## 📘 Problem Description

Given an array of integers `nums` and an integer `target`, return the indices of the two numbers such that they add up to `target`.

You may assume that each input would have **exactly one solution**, and you may not use the same element twice.  
You can return the answer in any order.

---

## 🧪 Example

```python
Input: nums = [2, 7, 11, 15], target = 9  
Output: [0, 1]
```

Why? Because `nums[0] + nums[1] = 2 + 7 = 9`.

---

## 🎯 Objective

Return indices of the two numbers whose sum equals the target — efficiently (better than `O(n²)` brute force).

---

## 🧠 Strategy: Hash Map

### Steps:
1. Create an empty hash map (dictionary) to store seen numbers and their indices.
2. For each number in the list:
   - Calculate the **complement**: `target - current_number`
   - If the complement is already in the hash map → return `[index_of_complement, current_index]`
   - Else, store the current number and its index in the hash map.

This solution runs in **O(n)** time using **constant space** for the hash map.

---

## 💻 Python Code

```python
def twoSum(nums, target):
    hashmap = {}
    for i in range(len(nums)):
        complement = target - nums[i]
        if complement in hashmap:
            return [hashmap[complement], i]
        hashmap[nums[i]] = i

```

## ✅ Output

```python
Input:  nums = [2, 7, 11, 15], target = 9  
Output: [0, 1]
```

---

## 🧠 Key Concepts

- **Hash Map Lookup**: Enables `O(1)` search for complements.
- **Greedy Search**: We check each number as we go, storing what we've seen so far.
- **No Duplicate Use**: Since we check `complement in hashmap` before adding the current number, we avoid reusing an index.

---

## ⏱️ Time & Space Complexity

| Metric            | Value     |
|-------------------|-----------|
| Time Complexity   | O(n)      |
| Space Complexity  | O(n)      |

---

✅ Clean, elegant, and interview-friendly solution.  
Happy coding!🥳🐍🔥
