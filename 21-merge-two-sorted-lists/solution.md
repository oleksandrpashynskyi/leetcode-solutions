# LeetCode 21 – Merge Two Sorted Lists 🧵🧮

## 🔗 Problem Link
[LeetCode 21 – Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)

---

## 📘 Problem Description

You are given the heads of two **sorted** linked lists `list1` and `list2`.

> Merge the two lists into one **sorted** linked list and return its head.

---

## 🧪 Examples

```python
Input:  list1 = [1,2,4], list2 = [1,3,4]  
Output: [1,1,2,3,4,4]

Input:  list1 = [], list2 = []  
Output: []

Input:  list1 = [], list2 = [0]  
Output: [0]
```

---

## 🎯 Objective

Return a **new linked list** that contains all elements of `list1` and `list2`, merged and sorted.

---

## 🧠 Strategy: Dummy Node + Pointers

### Steps:
1. Create a **dummy node** to serve as the starting point.
2. Use a **`cur` pointer** to build the merged list.
3. Compare values from both lists:
   - Add the smaller node to the merged list.
   - Move the pointer forward in that list.
4. Once one list ends, attach the rest of the other list.
5. Return `dummy.next` which points to the real head of the new list.

---

## 💻 Python Code

```python
class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode()
        cur = dummy

        while list1 and list2:
            if list1.val < list2.val:
                cur.next = list1
                list1 = list1.next
            else:
                cur.next = list2
                list2 = list2.next
            cur = cur.next

        cur.next = list1 if list1 else list2
        return dummy.next
```

---

## ✅ Output

```python
Input:  list1 = [1, 2, 4], list2 = [1, 3, 4]  
Output: [1, 1, 2, 3, 4, 4]
```

---

## 🧠 Key Concepts

- **Dummy node**: Prevents edge case headaches with empty lists or the first node.
- **Pointer manipulation**: Seamlessly links existing nodes — no need to create new ones.
- **Sorted property**: Allows linear-time merge, similar to merge sort.

---

## ⏱️ Time & Space Complexity

| Metric            | Value  |
|-------------------|--------|
| Time Complexity   | O(n + m) — where n and m are lengths of list1 and list2 |
| Space Complexity  | O(1) — no extra memory (modifies pointers) |

---

✅ Clean, elegant, and industry-standard approach for merging sorted linked lists.
