# Smallest Missing Integer Greater Than Sequential Prefix Sum

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

**Note:** The updated title is **"Smallest Missing Integer Greater Than or Equal to Sequential Prefix Sum".** 

You are given a **0-indexed** array of integers `nums`.

A prefix `nums[0..i]` is **sequential** if, for all `1 <= j <= i`, `nums[j] = nums[j - 1] + 1`. In particular, the prefix consisting only of `nums[0]` is **sequential**.

Return *the **smallest** integer* `x` *missing from* `nums` *such that* `x` *is greater than or equal to the sum of the **longest** sequential prefix.* 

 

Original
Java
 **Example 1:** 

```
Input: nums = [1,2,3,2,5]
Output: 6
Explanation: The longest sequential prefix of nums is [1,2,3] with a sum of 6. 6 is not in the array, therefore 6 is the smallest missing integer greater than or equal to the sum of the longest sequential prefix.

```

 **Example 2:** 

```
Input: nums = [3,4,5,1,12,14,13]
Output: 15
Explanation: The longest sequential prefix of nums is [3,4,5] with a sum of 12. 12, 13, and 14 belong to the array while 15 does not. Therefore 15 is the smallest missing integer greater than or equal to the sum of the longest sequential prefix.

```

 

 **Constraints:** 

- `1 <= nums.length <= 50`
- `1 <= nums[i] <= 50`

## Solution

**Language:** Java  
**Runtime:** 2 ms (beats 73.98%)  
**Memory:** 43.5 MB (beats 50.62%)  
**Submitted:** 2026-12-26T19:03:30.250Z  

```java
class Solution {
    public int missingInteger(int[] nums) {
       int sum=nums[0];
       for(int i=1; i<nums.length;i++){
        if(nums[i-1]+1==nums[i])
        sum=sum+nums[i];
        else break;
       } 
       Set<Integer> set=new HashSet<>();
       for(int num:nums){
        set.add(num);
       }
       while(set.contains(sum)){
        sum++;
       }
       return sum;
    }
}
```

---

[View on LeetCode](https://leetcode.com/problems/smallest-missing-integer-greater-than-sequential-prefix-sum/)