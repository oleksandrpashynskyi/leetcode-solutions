# LeetCode 347 – Top K Frequent Elements 🧮🔝

## 🔗 Problem Link
[LeetCode 347 – Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)

---

## 📘 Problem Description

Given an integer array `nums` and an integer `k`, return the **k most frequent elements**.

---

### 🧪 Example

```java
Input: nums = [1,1,1,2,2,3], k = 2  
Output: [1, 2]  // or [2, 1]
```

---

## 🎯 Objective

Determine which `k` elements appear most frequently in the input array.

---

## 🧠 Strategy: Bucket Sort

### Steps:
1. Build a **frequency map** using a `HashMap`
2. Create an array of buckets (`List<Integer>[]`) where:
   - Index = frequency
   - Value = list of numbers that occurred with that frequency
3. Iterate the buckets **from highest frequency down**
4. Collect numbers into the result until we have `k` of them
5. Return the result as an `int[]`

---

## 👁️ Eye-of-the-Computer Walkthrough

Given input:
```java
nums = [1,1,1,2,2,3], k = 2
```

1. Build frequency map:
   ```java
   {1: 3, 2: 2, 3: 1}
   ```
2. Create buckets:
   ```java
   bucket[1] = [3]
   bucket[2] = [2]
   bucket[3] = [1]
   ```
3. Walk from `bucket[3]` down:
   - Add 1 → add 2 → done (`k=2`)
4. Return `[1, 2]`

---

## 💻 Java Code

### ✅ `Solution.java`
```java
import java.util.*;

public class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freqMap = new HashMap<>();

        if (nums.length == 0 || k <= 0)
            return new int[0];

        // Step 1: Build frequency map
        for (int num : nums) {
            freqMap.put(num, freqMap.getOrDefault(num, 0) + 1);
        }

        // Step 2: Create buckets (index = frequency)
        List<Integer>[] bucket = new ArrayList[nums.length + 1];

        // Step 3: Fill the buckets
        for (Map.Entry<Integer, Integer> entry : freqMap.entrySet()) {
            int num = entry.getKey();
            int freq = entry.getValue();

            if (bucket[freq] == null) {
                bucket[freq] = new ArrayList<>();
            }
            bucket[freq].add(num);
        }

        // Step 4: Collect top K frequent elements
        List<Integer> resultList = new ArrayList<>();
        for (int i = bucket.length - 1; i >= 0 && resultList.size() < k; i--) {
            if (bucket[i] != null) {
                for (int num : bucket[i]) {
                    resultList.add(num);
                    if (resultList.size() == k) break;
                }
            }
        }

        // Step 5: Convert result list to array
        int[] result = new int[resultList.size()];
        for (int i = 0; i < resultList.size(); i++) {
            result[i] = resultList.get(i);
        }

        return result;
    }
}
```

---

### ✅ `Main.java`
```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        Solution sol = new Solution();

        int[] nums = {1, 1, 1, 2, 2, 3};
        int k = 2;

        int[] result = sol.topKFrequent(nums, k);

        System.out.println(Arrays.toString(result));  // Output: [1, 2]
    }
}
```

---

## ✅ Output

```bash
[1, 2]
```

---

## 🧠 Key Concepts

- `HashMap` for counting frequencies
- `List<Integer>[]` as buckets (array of lists)
- Traversing from high to low to grab most frequent elements
- Converting `List<Integer>` to `int[]`

---

## ⚙️ Time & Space Complexity

| Step | Time Complexity |
|------|------------------|
| Build frequency map | O(n) |
| Fill buckets | O(n) |
| Scan from top → k | O(n) |
| **Total** | O(n) |

Space: O(n) for map + buckets

---

✅ Elegant, fast, and avoids heap overhead!  

Happy coding!🥳
