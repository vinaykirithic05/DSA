# Binary Subarrays With Sum

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

Given a binary array `nums` and an integer `goal`, return *the number of non-empty **subarrays** with a sum* `goal`.

A **subarray** is a contiguous part of the array.

 

Original
Java
 **Example 1:** 

```
Input: nums = [1,0,1,0,1], goal = 2
Output: 4
Explanation: The 4 subarrays are bolded and underlined below:
[1,0,1,0,1]
[1,0,1,0,1]
[1,0,1,0,1]
[1,0,1,0,1]

```

 **Example 2:** 

```
Input: nums = [0,0,0,0,0], goal = 0
Output: 15

```

 

 **Constraints:** 

- `1 <= nums.length <= 3 * 104`
- `nums[i]` is either `0` or `1`.
- `0 <= goal <= nums.length`

## Solution

**Language:** Java  
**Runtime:** 22 ms (beats 42.16%)  
**Memory:** 49.6 MB (beats 95.32%)  
**Submitted:** 2026-12-19T14:26:48.572Z  

```java
class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {
        HashMap <Integer,Integer> map = new HashMap<>();
        map.put(0,1);
        int prefixSum = 0 ;
        int count = 0 ;
        for(int num : nums){
            prefixSum += num;
            count += map.getOrDefault(prefixSum - goal , 0);
            map.put(
                prefixSum ,
                map.getOrDefault(prefixSum ,0) + 1  
            );
        }
        return count;
    }
}
```

---

[View on LeetCode](https://leetcode.com/problems/binary-subarrays-with-sum/)