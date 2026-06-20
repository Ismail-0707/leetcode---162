# LeetCode 162 - Find Peak Element

## Optimal Approach (Binary Search)

Since the array always has at least one peak, we can use Binary Search.

### Key Observation

- If `nums[mid] > nums[mid + 1]`, then a peak exists on the left side (including `mid`).
- If `nums[mid] < nums[mid + 1]`, then a peak exists on the right side.

By eliminating half of the search space in each step, we achieve **O(log n)** time complexity.

---

## Java Solution

```java
class Solution {
    public int findPeakElement(int[] nums) {
        int left = 0;
        int right = nums.length - 1;

        while (left < right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] > nums[mid + 1]) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }

        return left;
    }
}
```

---

## Dry Run

Input:

nums = [1,2,3,1]

### Iteration 1

left = 0

right = 3

mid = 1

nums[mid] = 2

nums[mid + 1] = 3

2 < 3

Peak lies on the right side.

left = mid + 1 = 2

---

### Iteration 2

left = 2

right = 3

mid = 2

nums[mid] = 3

nums[mid + 1] = 1

3 > 1

Peak lies on the left side (including mid).

right = mid = 2

---

Now:

left = right = 2

Return:

2

---

## Complexity Analysis

### Time Complexity

- O(log n)

Binary Search halves the search space in every iteration.

### Space Complexity

- O(1)

Only a few variables are used.

---

## Key Insight

If the sequence is increasing at `mid`, a peak must exist on the right side. If the sequence is decreasing at `mid`, a peak must exist on the left side. This property allows Binary Search to efficiently locate a peak element without checking every element.
