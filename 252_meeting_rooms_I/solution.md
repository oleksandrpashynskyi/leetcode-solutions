
# LeetCode 252 – Meeting Rooms 🏢

## 🔗 Problem Link
[LeetCode 252 - Meeting Rooms](https://leetcode.com/problems/meeting-rooms/)

## 📘 Problem Description

You are given an array of meeting time intervals where `intervals[i] = [start_i, end_i]`.

Determine if a person can attend **all meetings**.

Only one meeting can be attended at a time — if two meetings overlap, the answer is `false`.

---

### 🧪 Example

```java
Input: [[0, 30], [5, 10], [15, 20]]
Output: false

Input: [[7, 10], [2, 4]]
Output: true
```

---

## 🎯 Objective

Check if any two meetings overlap. If they do, return `false`.  
If all meetings are non-overlapping, return `true`.

---

## 🧠 Approach

1. **Sort the meetings by start time** so they are in chronological order.
2. **Loop through the meetings** and compare the `start` time of each meeting with the `end` time of the previous one.
3. If `start < previous end`, that means there is an overlap → return `false`.
4. If no overlaps are found, return `true`.

---

## 📦 Tools and Concepts Used

- Java 2D arrays: `int[][]`
- Sorting with `Arrays.sort()` and a lambda expression
- Looping with `for` and tracking previous meeting end times
- Time complexity: `O(n log n)` (because of sorting)
- Space complexity: `O(1)`

---

## 🧰 Full Java Implementation (Embedded)

### ✅ `Main.java`
```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[][] intervals = {
            {0, 30},
            {5, 10},
            {15, 20}
        };

        Solution sol = new Solution();
        System.out.println(sol.canAttendMeetings(intervals)); // Output: false
    }
}
```

---

### ✅ `Solution.java`
```java
import java.util.Arrays;

public class Solution {
    public boolean canAttendMeetings(int[][] intervals) {
        // Edge case: 0 or 1 meeting → always true
        if (intervals.length <= 1) return true;

        // Step 1: Sort by start time
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        // Step 2: Compare each meeting with the previous one
        for (int i = 1; i < intervals.length; i++) {
            // If this meeting starts before the previous one ends → overlap
            if (intervals[i][0] < intervals[i - 1][1]) {
                return false;
            }
        }

        return true; // No overlaps
    }
}
```

---

## ✅ Output for Example
```bash
false
```

---

## 🔍 Explanation (Line-by-Line Summary)

### Sorting
```java
Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
```
- Sorts meetings by start time using a lambda function
- `a` and `b` are two meetings like `[0, 30]` and `[5, 10]`
- `a[0]` = start time of meeting `a`

### Loop Comparison
```java
if (intervals[i][0] < intervals[i - 1][1])
```
- Checks if the **current meeting starts before** the **previous one ends**
- If true → they overlap → return `false`

---

## 💡 Key Takeaways

- Sorting by start time lets us easily compare back-to-back meetings
- Only the previous meeting’s end time matters for checking overlap
- Time complexity is efficient: `O(n log n)` for sorting, `O(n)` for checking

---

Happy coding! 🥳
