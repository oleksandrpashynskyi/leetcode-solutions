# LeetCode 56 – Merge Intervals 🔁📅

## 🔗 Problem Link
[LeetCode 56 – Merge Intervals](https://leetcode.com/problems/merge-intervals/)

---

## 📘 Problem Description

Given an array of intervals where `intervals[i] = [start_i, end_i]`, merge **all overlapping intervals** and return an array of the non-overlapping intervals that cover all the intervals in the input.

---

### 🧪 Example

```java
Input:  [[1,3], [2,6], [8,10], [15,18]]
Output: [[1,6], [8,10], [15,18]]
```

---

## 🎯 Objective

Detect and merge all intervals that **overlap or touch** into a single interval.  
Return only the intervals that don’t overlap with each other.

---

## 🧠 Strategy Overview

1. **Sort** the intervals by their start time.
2. Use a `List<int[]>` called `merged` to store final results.
3. Traverse the sorted list:
   - If the current interval overlaps with the last one in `merged`, **merge** them.
   - Otherwise, **add** the current interval as a new one.
4. Convert `List<int[]>` into `int[][]` and return it.

---

## 👁️ Computer's Eye Walkthrough

Given input:
```java
[[1,3], [2,6], [8,10], [15,18]]
```

### Step-by-step:
1. Sort the intervals → `[[1,3], [2,6], [8,10], [15,18]]`
2. First interval → goes straight into `merged`
3. Second interval `[2,6]` overlaps with `[1,3]` → merge into `[1,6]`
4. `[8,10]` doesn’t overlap with `[1,6]` → add it
5. `[15,18]` doesn’t overlap with `[8,10]` → add it

✅ Final result:
```java
[[1,6], [8,10], [15,18]]
```

---

## 💻 Java Code

### ✅ `Main.java`
```java
public class Main {
    public static void main(String[] args) {
        int[][] intervals = {
            {1, 3},
            {2, 6},
            {8, 10},
            {15, 18}
        };

        Solution sol = new Solution();
        int[][] result = sol.merge(intervals);

        for (int[] interval : result) {
            System.out.println("[" + interval[0] + ", " + interval[1] + "]");
        }
    }
}
```

---

### ✅ `Solution.java`
```java
import java.util.*;

public class Solution {
    public int[][] merge(int[][] intervals) {
        if (intervals.length <= 1) {
            return intervals;
        }

        // Step 1: Sort intervals by start time
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        // Step 2: Use list to store merged intervals
        List<int[]> merged = new ArrayList<>();

        // Step 3: Traverse and merge
        for (int i = 0; i < intervals.length; i++) {
            int start = intervals[i][0];
            int end = intervals[i][1];

            if (merged.isEmpty()) {
                merged.add(intervals[i]);
            } else {
                int[] last = merged.get(merged.size() - 1);

                if (start <= last[1]) {
                    // Merge with last
                    last[1] = Math.max(last[1], end);
                } else {
                    // No overlap → add new interval
                    merged.add(new int[] {start, end});
                }
            }
        }

        // Step 4: Convert list to array and return
        return merged.toArray(new int[merged.size()][]);
    }
}
```

---

## 📌 Key Concepts

- ✅ Sorting ensures we always handle intervals in order
- ✅ Using a list allows dynamic merging
- ✅ `new int[] {start, end}` creates a new interval to store
- ✅ `merged.toArray(...)` converts a list of arrays into a 2D array

---

## 🧪 Sample Output

```bash
[1, 6]
[8, 10]
[15, 18]
```

---

## 🧠 Learning Points

- Arrays in Java are objects → `new int[] {a, b}` creates one
- `List<int[]>` is dynamic and mutable → perfect for merging tasks
- Sorting + one-pass merge = efficient solution
- Time Complexity: `O(n log n)` due to sorting
- Space Complexity: `O(n)` for output list

---

Happy coding, and keep merging that knowledge! 🧩⚡
