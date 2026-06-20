# LeetCode 253 – Meeting Rooms II 🏢🔁

## 🔗 Problem Link
[LeetCode 253 - Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/)

---

## 📘 Problem Description

Given an array of meeting time intervals where `intervals[i] = [start_i, end_i]`, return the **minimum number of conference rooms required** to hold all meetings.

---

### 🧪 Example

```java
Input: [[0, 30], [5, 10], [15, 20]]
Output: 2
```

#### Why?
- Meeting [0,30] overlaps with [5,10] → need 2 rooms
- Meeting [15,20] can reuse the room that ended at 10

---

## 🎯 Objective

Find the **minimum number of meeting rooms** required so that no meetings overlap in the same room.

This is a real-world resource allocation problem — like scheduling meetings across multiple conference rooms in an office.

---

## 🧠 Strategy & Approach

1. **Sort the intervals by start time** to simulate chronological scheduling.
2. Use a **min-heap (priority queue)** to track end times of meetings that are currently in rooms.
3. For each meeting:
   - If the meeting starts **after or at** the end of the earliest-ending meeting, **reuse** the room.
   - Otherwise, **allocate a new room**.
4. The size of the heap at the end represents the **max number of rooms used at the same time**.

---

## 🧰 Concepts Used

- ✅ 2D arrays in Java (`int[][]`)
- ✅ `Arrays.sort()` with lambda comparator
- ✅ `PriorityQueue` (Java’s min-heap)
- ✅ Greedy algorithm to reuse rooms efficiently
- Time complexity: `O(n log n)` (due to sorting + heap operations)
- Space complexity: `O(n)` (heap size can grow to n in worst case)

---

## 💻 Java Code – Self-Contained

### ✅ `Main.java`
```java
import java.util.PriorityQueue;
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[][] intervals = {
            {0, 30},
            {5, 10},
            {15, 20}
        };

        Solution sol = new Solution();
        System.out.println(sol.minMeetingRooms(intervals)); // Output: 2
    }
}
```

---

### ✅ `Solution.java`
```java
import java.util.PriorityQueue;
import java.util.Arrays;

public class Solution {
    public int minMeetingRooms(int[][] intervals) {
        if (intervals.length == 0) return 0;
        if (intervals.length == 1) return 1;

        // Step 1: Sort by start time
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        // Step 2: Min-heap to track end times
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        for (int i = 0; i < intervals.length; i++) {
            int start = intervals[i][0];
            int end = intervals[i][1];

            // Step 3: Reuse a room if earliest meeting is done
            if (!minHeap.isEmpty() && start >= minHeap.peek()) {
                minHeap.poll(); // Free the room
            }

            // Step 4: Allocate room (new or reused)
            minHeap.add(end);
        }

        // Step 5: Heap size = number of rooms needed
        return minHeap.size();
    }
}
```

---

## ✅ Output for Example

```bash
2
```

---

## 🧠 Explanation Breakdown

### Why we sort by start time
We want to process meetings in the order they begin so we can decide if a room becomes free in time.

### Why we use a min-heap
We track the **soonest ending meeting** — so if a new meeting starts **after it ends**, we can **reuse the room**.

---

## 🔍 Visualization (Heap Simulation)

1. Add [0, 30] → Heap: [30]
2. Add [5, 10] → 5 < 30 → Need another room → Heap: [10, 30]
3. Add [15, 20] → 15 >= 10 → Reuse room ending at 10 → Heap: [20, 30]

Heap size = **2** → We need **2 rooms**

---

## 💡 Learning Points

- Always sort intervals when dealing with time-based problems
- A min-heap is great for tracking “what ends soonest”
- Reuse resources (rooms) greedily when possible
- Understand the difference between sorting and heap use: they solve different parts of the problem

---

✅ This solution is interview-tested, efficient, and scalable.

Happy coding!🥳
