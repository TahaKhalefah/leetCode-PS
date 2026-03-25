# Java Problem Solving (LeetCode)

This README is a cleaned and well‑organized Markdown version, 
A curated set of common Java interview problems with Java-friendly solutions.  
Each problem includes: **problem statement**, **example I/O**, and **one or more solutions** 

## Table of Contents

- [175. Two Sum](#175-two-sum)
- [167. Two Sum II - Input Array Is Sorted](#167-two-sum-ii---input-array-is-sorted)
- [15. 3Sum](#15-3sum)
- [16. 3Sum Closest](#16-3sum-closest)
- [18. 4Sum](#18-4sum)
- [347. Top K Frequent Elements](#347-top-k-frequent-elements)
- [13. Roman to Integer](#13-roman-to-integer)
- [12. Integer to Roman](#12-integer-to-roman)
- [9. Palindrome Number](#9-palindrome-number)
- [7. Reverse Integer](#7-reverse-integer)
- [121. Best Time to Buy and Sell Stock](#121-best-time-to-buy-and-sell-stock)
- [53. Maximum Subarray](#53-maximum-subarray)
- [704. Binary Search](#704-binary-search)
- [14. Longest Common Prefix](#14-longest-common-prefix)
- [217. Contains Duplicate](#217-contains-duplicate)
- [26. Remove Duplicates from Sorted Array](#26-remove-duplicates-from-sorted-array)
- [88. Merge Sorted Array](#88-merge-sorted-array)
- [283. Move Zeroes](#283-move-zeroes)
- [344. Reverse String](#344-reverse-string)
- [189. Rotate Array](#189-rotate-array)
- [238. Product of Array Except Self](#238-product-of-array-except-self)
- [169. Majority Element](#169-majority-element)
- [229. Majority Element II](#229-majority-element-ii)
- [796. Rotate String](#796-rotate-string)
- [1528. Shuffle String](#1528-shuffle-string)
- [242. Valid Anagram](#242-valid-anagram)
- [49. Group Anagrams](#49-group-anagrams)
- [20. Valid Parentheses](#20-valid-parentheses)
- [225. Implement Stack using Queues](#225-implement-stack-using-queues)
- [232. Implement Queue using Stacks](#232-implement-queue-using-stacks)
- [946. Validate Stack Sequences](#946-validate-stack-sequences)
- [125. Valid Palindrome](#125-valid-palindrome)
- [66. Plus One](#66-plus-one)
- [136. Single Number](#136-single-number)
- [231. Power of Two](#231-power-of-two)
- [342. Power of Four](#342-power-of-four)
- [326. Power of Three](#326-power-of-three)
- [1780. Check if Number is a Sum of Powers of Three](#1780-check-if-number-is-a-sum-of-powers-of-three)
- [593. Valid Square](#593-valid-square)
- [509. Fibonacci Number](#509-fibonacci-number)
- [70. Climbing Stairs](#70-climbing-stairs)
- [746. Min Cost Climbing Stairs](#746-min-cost-climbing-stairs)
- [198. House Robber](#198-house-robber)
- [213. House Robber II](#213-house-robber-ii)
- [91. Decode Ways](#91-decode-ways)
- [322. Coin Change](#322-coin-change)
- [876. Middle of the Linked List](#876-middle-of-the-linked-list)
- [83. Remove Duplicates from Sorted List](#83-remove-duplicates-from-sorted-list)
- [203. Remove Linked List Elements](#203-remove-linked-list-elements)
- [237. Delete Node in a Linked List](#237-delete-node-in-a-linked-list)
- [19. Remove Nth Node From End of List](#19-remove-nth-node-from-end-of-list)
- [206. Reverse Linked List](#206-reverse-linked-list)
- [100. Same Tree](#100-same-tree)
- [101. Symmetric Tree](#101-symmetric-tree)
- [226. Invert Binary Tree](#226-invert-binary-tree)
- [257. Binary Tree Paths](#257-binary-tree-paths)
- [98. Validate Binary Search Tree](#98-validate-binary-search-tree)
- [700. Search in a Binary Search Tree](#700-search-in-a-binary-search-tree)
- [108. Convert Sorted Array to Binary Search Tree](#108-convert-sorted-array-to-binary-search-tree) 
- [94. Binary Tree Inorder Traversal](#94-binary-tree-inorder-traversal)
- [144. Binary Tree Preorder Traversal](#144-binary-tree-preorder-traversal)
- [145. Binary Tree Postorder Traversal](#145-binary-tree-postorder-traversal)
- [112. Path Sum](#112-path-sum)
- [102. Binary Tree Level Order Traversal](#102-binary-tree-level-order-traversal)
- [104. Maximum Depth of Binary Tree](#104-maximum-depth-of-binary-tree)
- [111. Minimum Depth of Binary Tree](#111-minimum-depth-of-binary-tree)

---

## 175. Two Sum

**Task:**
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.
You can return the answer in any order.

**Example Input/Output:**
**Input:**
```text
Input: nums = [2,7,11,15], target = 9
```

**Output:**
```text
Output: [0,1]
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].
```

**Constraints:**
```text
2 <= nums.length <= 10^4
-10^9 <= nums[i] <= 10^9
-10^9 <= target <= 10^9
Only one valid answer exists.
```

**Solutions:**

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap();
        map.put(nums[0], 0);
        for(int i = 1; i < nums.length; i++) {
            if(map.containsKey(target - nums[i])) {
                return new int[]{map.get(target - nums[i]), i};
            } else {
                map.put(nums[i], i);
            }
        }
        return new int[]{-1, -1};
    }
}
```
---

## 167. Two Sum II - Input Array Is Sorted

**Task:**
Given a 1-indexed array of integers numbers that is already sorted in non-decreasing order,
find two numbers such that they add up to a specific target number. 
Let these two numbers be numbers[index1] and numbers[index2] where 1 <= index1 < index2 <= numbers.length.

Return the indices of the two numbers, index1 and index2, added by one as an integer array [index1, index2] of length 2.

The tests are generated such that there is exactly one solution. You may not use the same element twice.

Your solution must use only constant extra space.

**Example Input/Output:**
**Input:**
```text
Input: nums = [2,7,11,15], target = 9
```

**Output:**
```text
Output: [1,2]
Explanation: The sum of 2 and 7 is 9. Therefore, index1 = 1, index2 = 2. We return [1, 2].
```

**Constraints:**
```text
2 <= numbers.length <= 3 * 10^4
-1000 <= numbers[i] <= 1000
numbers is sorted in non-decreasing order.
-1000 <= target <= 1000
The tests are generated such that there is exactly one solution.
```

**Solutions:**

```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0;
        int right = numbers.length - 1;
        while (left < right) {
            int total = numbers[left] + numbers[right];
            if (total == target) {
                return new int[]{left + 1, right + 1};
            } else if (total > target) {
                right--;
            } else {
                left++;
            }
        }
        return new int[]{-1, -1};
    }
}
```
---

## 15. 3Sum

**Task:**
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]]
such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.

Notice that the solution set must not contain duplicate triplets.

**Example Input/Output:**
**Input:**
```text
Input: nums = [-1,0,1,2,-1,-4]
```

**Output:**
```text
Output: [[-1,-1,2],[-1,0,1]]
Explanation: 
nums[0] + nums[1] + nums[2] = (-1) + 0 + 1 = 0.
nums[1] + nums[2] + nums[4] = 0 + 1 + (-1) = 0.
nums[0] + nums[3] + nums[4] = (-1) + 2 + (-1) = 0.
The distinct triplets are [-1,0,1] and [-1,-1,2].
Notice that the order of the output and the order of the triplets does not matter.
```

**Constraints:**
```text
3 <= nums.length <= 3000
-10^5 <= nums[i] <= 10^5
```

**Solutions:**

```java
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        int n = nums.length;
        if (nums.length < 3) {
            return res;
        }
        Arrays.sort(nums);

        for (int i = 0; i < n - 2; i++) {
            if (nums[i] > 0) {
                break;
            }
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }
            
            int left = i + 1, right = nums.length - 1;

            while (left < right) {
                int total = nums[i] + nums[left] + nums[right];

                if (total > 0) {
                    right--;
                } else if (total < 0) {
                    left++;
                } else {
                    res.add(Arrays.asList(nums[i], nums[left], nums[right]));
                    left++;

                    while (nums[left] == nums[left - 1] && left < right) {
                        left++;
                    }
                }
            }
        }
        return res;        
    }
}
```
---

## 16. 3Sum Closest

**Task:**
Given an integer array nums of length n and an integer target, find three integers at distinct indices in nums such that the sum is closest to target.

Return the sum of the three integers.

You may assume that each input would have exactly one solution.

**Example Input/Output:**
**Input:**
```text
Input: nums = [-1,2,1,-4], target = 1
```

**Output:**
```text
Output: 2
Explanation: The sum that is closest to the target is 2. (-1 + 2 + 1 = 2).
```

**Constraints:**
```text
3 <= nums.length <= 500
-1000 <= nums[i] <= 1000
-10^4 <= target <= 10^4
```

**Solutions:**

```java
class Solution {
    public int threeSumClosest(int[] nums, int target) {
        if (nums.length < 3) {
             return 0;
        }
        if (nums.length == 3) {
            return nums[0] + nums[1] + nums[2];
        }

        Arrays.sort(nums);
        int n = nums.length;

        int closest = nums[n - 1] + nums[n - 2] + nums[n - 3];
        if (closest <= target) {
            return closest;
        }

        closest = nums[0] + nums[1] + nums[2];
        if (closest >= target) {
            return closest;
        }

        for (int i = 0; i < n - 2; i++) {
            if ( i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            int left = i + 1, right = n - 1;

            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];

                if (Math.abs(target - sum) < Math.abs(target - closest)) {
                    closest = sum;
                }

                if (sum == target) {
                    return target;
                } else if (sum < target) {
                    left++;
                } else {
                    right--;
                }
                
            }
        }

        return closest;
    }
    
}
```
---

## 18. 4Sum

**Task:**
Given an array nums of n integers, return an array of all the unique quadruplets [nums[a], nums[b], nums[c], nums[d]] such that:

0 <= a, b, c, d < n

a, b, c, and d are distinct.

nums[a] + nums[b] + nums[c] + nums[d] == target

You may return the answer in any order.

**Example Input/Output:**
**Input:**
```text
Input: nums = [1,0,-1,0,-2,2], target = 0
```

**Output:**
```text
Output: [[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
```

**Constraints:**
```text
1 <= nums.length <= 200
-10^9 <= nums[i] <= 10^9
-10^9 <= target <= 10^9
```

**Solutions:**

```java
class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        List<List<Integer>> res = new ArrayList<>();
        int n = nums.length;
        if (n < 4) {
            return res;
        }

        Arrays.sort(nums);

        for (int i = 0; i < n - 3; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            for (int j = i + 1; j < n - 2; j++) {
                if (j > i + 1 && nums[j] == nums[j - 1]) {
                    continue;
                }

                int left = j + 1, right = n - 1;

                while (left < right) {

                    long total = (long) nums[i] + nums[j] + nums[left] + nums[right];

                    if (total > target) {
                        right--;
                    } else if (total < target) {
                        left++;
                    } else {
                        res.add(Arrays.asList(nums[i], nums[j], nums[left], nums[right]));
                        left++;
                        right--;
                        
                        while (left < right && nums[left] == nums[left - 1]) {
                            left++;
                        }

                        while (left < right && nums[right] == nums[right + 1]) {
                            right--;
                        }
                        
                    }
                }
            }
        }
        return res;
    }
}
```
---

## 347. Top K Frequent Elements

**Task:**
Given an integer array nums and an integer k, return the k most frequent elements. You may return the answer in any order.

**Example Input/Output:**
**Input:**
```text
Input: nums = [1,1,1,2,2,3], k = 2
```

**Output:**
```text
Output: [1,2]
```

**Constraints:**
```text
1 <= nums.length <= 10^5
-10^4 <= nums[i] <= 10^4
k is in the range [1, the number of unique elements in the array].
It is guaranteed that the answer is unique.
```

**Solutions:**

1- Buckets (best in time complexity)

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {

        Map<Integer, Integer> countMap = new HashMap<>();
        for (int n : nums) {
            countMap.put(n, countMap.getOrDefault(n, 0) + 1);
        }

        List<Integer>[] buckets = new List[nums.length + 1];

        for (int num : countMap.keySet()) {
            int frequency = countMap.get(num);
            if (buckets[frequency] == null) {
                buckets[frequency] = new ArrayList<>();
            }
            buckets[frequency].add(num);
        }

        int[] result = new int[k];
        int index = 0;

        for (int i = buckets.length - 1; i >= 0 && index < k; i--) {
            if (buckets[i] != null) {
                for (int num : buckets[i]) {
                    result[index++] = num;
                    if (index == k) return result;
                }
            }
        }

        return result;
    }
}
```

2- Heap

```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {

        Map<Integer, Integer> count = new HashMap<>();
        for (int n : nums) {
            count.put(n, count.getOrDefault(n, 0) + 1);
        }

        PriorityQueue<Integer> heap = new PriorityQueue<>(
            (a, b) -> count.get(a) - count.get(b)
        );

        for (int n : count.keySet()) {
            heap.add(n);
            if (heap.size() > k) {
                heap.poll();
            }
        }

        int[] res = new int[k];
        for (int i = 0; i < k; i++) {
            res[i] = heap.poll();
        }
        
        return res;
    }
}
```

---

## 13. Roman to Integer

**Task:**  
Roman numerals are represented by seven different symbols: I, V, X, L, C, D and M.

```text
+--------+-------+
| Symbol | Value |
+--------+-------+
| I      | 1     |
| V      | 5     |
| X      | 10    |
| L      | 50    |
| C      | 100   |
| D      | 500   |
| M      | 1000  |
+--------+-------+
```

For example, 2 is written as II in Roman numeral, just two ones added together. 12 is written as XII, which is simply X + II. The number 27 is written as XXVII, which is XX + V + II.

Roman numerals are usually written largest to smallest from left to right. However, the numeral for four is not IIII. Instead, the number four is written as IV. Because the one is before the five we subtract it making four. The same principle applies to the number nine, which is written as IX. There are six instances where subtraction is used:

I can be placed before V (5) and X (10) to make 4 and 9. 
X can be placed before L (50) and C (100) to make 40 and 90. 
C can be placed before D (500) and M (1000) to make 400 and 900.

**Example Input/Output:**  
**Input:**
```text
Input: s = "LVIII"
```

**Output:**
```text
Output: 58
Explanation: L = 50, V= 5, III = 3.
```

**Constraints:**
```text
- 1 <= s.length <= 15
- s contains only the characters ('I', 'V', 'X', 'L', 'C', 'D', 'M').
- It is guaranteed that s is a valid roman numeral in the range [1, 3999].
```

**Solutions:**

```java
class Solution {
    
    /*
    static Map<Character, Integer> roman = Map.of(
        'I', 1, 'V', 5, 'X', 10, 'L', 50, 'C', 100, 'D', 500, 'M', 1000
    );
    */

    static Map<Character, Integer> roman = new HashMap<>();

    static {
        roman.put('I', 1);
        roman.put('V', 5);
        roman.put('X', 10);
        roman.put('L', 50);
        roman.put('C', 100);
        roman.put('D', 500);
        roman.put('M', 1000);
    }

    public int romanToInt(String s) {
        int res = 0;
        for (int i = 0; i < s.length() - 1; i++) {
            if (roman.get(s.charAt(i)) < roman.get(s.charAt(i + 1))) {
                res -= roman.get(s.charAt(i));
            } else {
                res += roman.get(s.charAt(i));
            }
        }

        return res + roman.get(s.charAt(s.length() - 1));        
    }

}
```
---


## 12. Integer to Roman

**Task:**  
Seven different symbols represent Roman numerals with the following values:

```text
+--------+-------+
| Symbol | Value |
+--------+-------+
| I      | 1     |
| V      | 5     |
| X      | 10    |
| L      | 50    |
| C      | 100   |
| D      | 500   |
| M      | 1000  |
+--------+-------+
```

Roman numerals are formed by appending the conversions of decimal place values from highest to lowest. Converting a decimal place value into a Roman numeral has the following rules:
- If the value does not start with 4 or 9, select the symbol of the maximal value that can be subtracted from the input, append that symbol to the result, subtract its value, and convert the remainder to a Roman numeral.
- If the value starts with 4 or 9 use the subtractive form representing one symbol subtracted from the following symbol, for example, 4 is 1 (I) less than 5 (V): IV and 9 is 1 (I) less than 10 (X): IX. Only the following subtractive forms are used: 4 (IV), 9 (IX), 40 (XL), 90 (XC), 400 (CD) and 900 (CM).
- Only powers of 10 (I, X, C, M) can be appended consecutively at most 3 times to represent multiples of 10. You cannot append 5 (V), 50 (L), or 500 (D) multiple times. If you need to append a symbol 4 times use the subtractive form.
Given an integer, convert it to a Roman numeral.

**Example Input/Output:**  
**Input:**
```text
Input: num = 3749
```

**Output:**
```text
Output: "MMMDCCXLIX"
3000 = MMM as 1000 (M) + 1000 (M) + 1000 (M)
 700 = DCC as 500 (D) + 100 (C) + 100 (C)
  40 = XL as 10 (X) less of 50 (L)
   9 = IX as 1 (I) less of 10 (X)
Note: 49 is not 1 (I) less of 50 (L) because the conversion is based on decimal places
```

**Constraints:**
```text
1 <= num <= 3999
```

**Solutions:**

```java
class Solution {
    public String intToRoman(int num) {
        StringBuilder s = new StringBuilder();
		while(num>=1000){s.append('M');num -= 1000; }
		if(num>=900){s.append("CM");num -= 900; }
		if(num>=500){s.append('D');num -= 500; }
		if(num>=400){s.append("CD");num -= 400; }
		while(num>=100){s.append('C');num -= 100; }
		if(num>=90){s.append("XC");num -= 90; }
		if(num>=50){s.append('L');num -= 50; }
		if(num>=40){s.append("XL");num -= 40; }
		while(num>=10){s.append('X');num -= 10; }
		if(num==9){s.append("IX");num -= 9; return s.toString(); }
		if(num>=5){s.append('V');num -= 5; }
		if(num==4){s.append("IV");num -= 4; return s.toString(); }
		while(num>=1){s.append('I');num -= 1; }
		return s.toString();
    }
}
```

```java
class Solution {
    public String intToRoman(int num) {
        String M[] = {"", "M", "MM", "MMM"};
        String C[] = {"", "C", "CC", "CCC", "CD", "D", "DC", "DCC", "DCCC", "CM"};
        String X[] = {"", "X", "XX", "XXX", "XL", "L", "LX", "LXX", "LXXX", "XC"};
        String I[] = {"", "I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX"};
        return M[num / 1000] + C[(num % 1000) / 100] + X[( num % 100) / 10] + I[num % 10];
    }
}
```

---

## 9. Palindrome Number

**Task:**  
Given an integer x, return true if x is a palindrome, and false otherwise.

**Example Input/Output:**  
**Input:**
```text
Input: x = 121
```

**Output:**
```text
Output: true
Explanation: 121 reads as 121 from left to right and from right to left.
```

**Constraints:**
```text
-2^31 <= x <= 2^31 - 1
```

**Solutions:**

```java
class Solution {
    public boolean isPalindrome(int x) {
        if(x < 0) {
            return false;
        }

        int reversed = 0;
        int num = x;

        while (num != 0) {
            reversed = reversed * 10 + num % 10;
            num = num / 10;
        }

        return (reversed == x);
    }
}
```
---

## 7. Reverse Integer

**Task:**  
Given a signed 32-bit integer x, return x with its digits reversed. 
If reversing x causes the value to go outside the signed 32-bit integer range [-231, 231 - 1], then return 0.
Assume the environment does not allow you to store 64-bit integers (signed or unsigned).


**Example Input/Output:**  
**Input:**
```text
Input: x = 123
Input: x = -123
```

**Output:**
```text
Output: 321
Output: -321
```

**Constraints:**
```text
-231 <= x <= 231 - 1
```

**Solutions:**

```java
class Solution {
    public int reverse(int x) {
        int result = 0;
        while (x != 0) {
            int lastDigit = x % 10;
            int newResult = result * 10 + lastDigit;
            if (result != (newResult - lastDigit) / 10) {
                // not equality mean overflow happened
                return 0;
            }
            x /= 10;
            result = newResult;
        }
        return result;
    }
}
```
---

## 121. Best Time to Buy and Sell Stock

**Task:**  
You are given an array prices where prices[i] is the price of a given stock on the ith day.

You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.

Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

**Example Input/Output:**  
**Input:**
```text
Input: prices = [7,1,5,3,6,4]
```

**Output:**
```text
Output: 5
Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5.
Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.
```

**Constraints:**
```text
1 <= prices.length <= 10^5
0 <= prices[i] <= 10^4
```

**Solutions:**

```java
class Solution {
    public int maxProfit(int[] prices) {
        int buyPrice = prices[0];
        int profit = 0;
        for (int price : prices) {
            if (price < buyPrice) {
                buyPrice = price;
            }
            profit = Math.max(profit, price - buyPrice);
        }
        return profit;        
    }
}
```
---

## 53. Maximum Subarray

**Task:**  
Given an integer array nums, find the subarray with the largest sum, and return its sum.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
```

**Output:**
```text
Output: 6
Explanation: The subarray [4,-1,2,1] has the largest sum 6.
```

**Constraints:**
```text
1 <= nums.length <= 10^5
0 <= nums[i] <= 10^4
```

**Solutions:**

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSoFar = nums[0];
        int currentMax = nums[0];

        for (int i = 1; i < nums.length; i++) {
            // start from beginning or continue
            currentMax = Math.max(nums[i], currentMax + nums[i]);
            // Keep track of the best sum
            maxSoFar = Math.max(maxSoFar, currentMax);
        }

        return maxSoFar;
    }
}
```
---

## 704. Binary Search

**Task:**  
Given an array of integers nums which is sorted in ascending order, and an integer target, write a function to search target in nums.
If target exists, then return its index. Otherwise, return -1.

You must write an algorithm with O(log n) runtime complexity.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [-1,0,3,5,9,12], target = 9
```

**Output:**
```text
Output: 4
Explanation: 9 exists in nums and its index is 4
```

**Constraints:**
```text
1 <= nums.length <= 10^4
-10^4 < nums[i], target < 10^4
```

**Solutions:**

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2; 
            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return -1;
    }
}
```
---

## 14. Longest Common Prefix

**Task:**  
Write a function to find the longest common prefix string amongst an array of strings.

If there is no common prefix, return an empty string "".

**Example Input/Output:**  
**Input:**
```text
Input: strs = ["flower","flow","flight"]
```

**Output:**
```text
Output: "fl"
```

**Constraints:**
```text
1 <= strs.length <= 200
0 <= strs[i].length <= 200
strs[i] consists of only lowercase English letters if it is non-empty.
```

**Solutions:**

```java
class Solution {
    public String longestCommonPrefix(String[] strs) {
        String prefix = strs[0];
        for(int index = 1; index < strs.length; index++){
            while(strs[index].indexOf(prefix) != 0){
                prefix = prefix.substring(0, prefix.length() - 1);
            }
        }
        return prefix;
    }
}
```
---

## 217. Contains Duplicate

**Task:**  
Given an integer array nums, return true if any value appears at least twice in the array,
and return false if every element is distinct.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [1,2,3,1]
```

**Output:**
```text
Output: true
Explanation:
The element 1 occurs at the indices 0 and 3.
```

**Constraints:**
```text
1 <= nums.length <= 10^5
-10^9 <= nums[i] <= 10^9
```

**Solutions:**

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> set = new HashSet<>();
        for (int i = 0; i < nums.length; i++) {
                if (set.contains(nums[i])) {
                    return true;
                }
                set.add(nums[i]);
        }
        return false;
    }
}
```
---

## 26. Remove Duplicates from Sorted Array

**Task:**  
Given an integer array nums sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once. The relative order of the elements should be kept the same.
Consider the number of unique elements in nums to be k​​​​​​​​​​​​​​. After removing duplicates, return the number of unique elements k.
The first k elements of nums should contain the unique numbers in sorted order. The remaining elements beyond index k - 1 can be ignored.

Custom Judge:
The judge will test your solution with the following code:

int[] nums = [...]; // Input array
int[] expectedNums = [...]; // The expected answer with correct length
int k = removeDuplicates(nums); // Calls your implementation
assert k == expectedNums.length;
for (int i = 0; i < k; i++) {
    assert nums[i] == expectedNums[i];
}
If all assertions pass, then your solution will be accepted.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [0,0,1,1,1,2,2,3,3,4]
```

**Output:**
```text
Output: 5, nums = [0,1,2,3,4,_,_,_,_,_]
Explanation: Your function should return k = 5, with the first five elements of nums being 0, 1, 2, 3, and 4 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
```

**Constraints:**
```text
1 <= nums.length <= 105
-109 <= nums[i] <= 109
nums is sorted in non-decreasing order.
```

**Solutions:**

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        int i = 0;
        for (int j = 1; j < nums.length; j++) {
            if (nums[i] != nums[j]) {
                nums[++i] = nums[j];
            }
        }
        return ++i;
    }
}
```
---


## 88. Merge Sorted Array

**Task:**  
You are given two integer arrays nums1 and nums2, sorted in non-decreasing order, and two integers m and n,
representing the number of elements in nums1 and nums2 respectively.
Merge nums1 and nums2 into a single array sorted in non-decreasing order.
The final sorted array should not be returned by the function, but instead be stored inside the array nums1.
To accommodate this, nums1 has a length of m + n, where the first m elements denote the elements that should be merged,
and the last n elements are set to 0 and should be ignored. nums2 has a length of n.

**Example Input/Output:**  
**Input:**
```text
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
```

**Output:**
```text
Output: [1,2,2,3,5,6]
Explanation: The arrays we are merging are [1,2,3] and [2,5,6].
The result of the merge is [1,2,2,3,5,6] with the underlined elements coming from nums1.
```

**Constraints:**
```text
nums1.length == m + n
nums2.length == n
0 <= m, n <= 200
1 <= m + n <= 200
-109 <= nums1[i], nums2[j] <= 109
```

**Solutions:**

```java
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int i = m - 1;
        int j = n - 1;
        int k = m + n - 1;
        
        while (j >= 0) {
            if (i >= 0 && nums1[i] > nums2[j]) {
                nums1[k--] = nums1[i--];
            } else {
                nums1[k--] = nums2[j--];
            }
        }
    }
}
```
---

## 283. Move Zeroes

**Task:**  
Given an integer array nums, move all 0's to the end of it while maintaining the relative order of the non-zero elements.
Note that you must do this in-place without making a copy of the array.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [0,1,0,3,12]
```

**Output:**
```text
Output: [1,3,12,0,0]
```

**Constraints:**
```text
1 <= nums.length <= 10^4
-2^31 <= nums[i] <= 2^31 - 1
```

**Solutions:**

```java
class Solution {
    public void moveZeroes(int[] nums) {
        for (int readPos = 0, writePos = 0; readPos < nums.length; readPos++) {
            if (nums[readPos] != 0) {
                if (readPos != writePos) {
                    int tmp = nums[readPos];
                    nums[readPos] = nums[writePos];
                    nums[writePos] = tmp;
                }
                writePos++;
            }
        }
    }
}
```

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int writePos = 0;
        for (int num : nums) {
            if (num != 0) {
                nums[writePos++] = num;
            }
        }
        while (writePos < nums.length) {
            nums[writePos++] = 0;
        }
    }
}
```
---

## 344. Reverse String

**Task:**  
Write a function that reverses a string. The input string is given as an array of characters s.
You must do this by modifying the input array in-place with O(1) extra memory.

**Example Input/Output:**  
**Input:**
```text
Input: s = ["h","e","l","l","o"]
```

**Output:**
```text
Output: ["o","l","l","e","h"]
```

**Constraints:**
```text
1 <= s.length <= 10^5
s[i] is a printable ascii character.
```

**Solutions:**

```java
class Solution {
    public void reverseString(char[] s) {
        int left = 0;
        int right = s.length - 1;
        while (left < right) {
            char temp = s[left];
            s[left] = s[right];
            s[right] = temp;
            left++;
            right--;
        }
    }
}
```
---

## 189. Rotate Array

**Task:**  
Given an integer array nums, rotate the array to the right by k steps, where k is non-negative.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [1,2,3,4,5,6,7], k = 3
```

**Output:**
```text
Output: [5,6,7,1,2,3,4]
Explanation:
rotate 1 steps to the right: [7,1,2,3,4,5,6]
rotate 2 steps to the right: [6,7,1,2,3,4,5]
rotate 3 steps to the right: [5,6,7,1,2,3,4]
```

**Constraints:**
```text
1 <= nums.length <= 10^5
-2^31 <= nums[i] <= 2^31 - 1
0 <= k <= 10^5
```

**Solutions:**

```java
class Solution {
    public void rotate(int[] nums, int k) {
        k %= nums.length;
        rotate(nums, 0, nums.length - 1);
        rotate(nums, 0, k - 1);
        rotate(nums, k, nums.length - 1);
    }

    private void rotate(int[] nums, int left, int right) {
        while (left < right) {
            int temp = nums[left];
            nums[left] = nums[right];
            nums[right] = temp;
            left++;
            right--;
        }
    }    
}
```
---

## 238. Product of Array Except Self

**Task:**  
Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.

You must write an algorithm that runs in O(n) time and without using the division operation.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [1,2,3,4]
```

**Output:**
```text
Output: [24,12,8,6]
```

**Constraints:**
```text
2 <= nums.length <= 10^5
-30 <= nums[i] <= 30
The input is generated such that answer[i] is guaranteed to fit in a 32-bit integer.
```

**Solutions:**

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] ans = new int[n];

        int prefix = 1;
        for (int i = 0; i < n; i++) {
            ans[i] = prefix;
            prefix *= nums[i];
        }

        int suffix = 1;
        for (int i = n - 1; i >= 0; i--) {
            ans[i] *= suffix;
            suffix *= nums[i];
        }

        return ans;
    }
}
```
---

## 169. Majority Element

**Task:**  
Given an array nums of size n, return the majority element.
The majority element is the element that appears more than ⌊n / 2⌋ times.
You may assume that the majority element always exists in the array.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [2,2,1,1,1,2,2]
```

**Output:**
```text
Output: 2
```

**Constraints:**
```text
n == nums.length
1 <= n <= 5 * 10^4
-10^9 <= nums[i] <= 10^9
The input is generated such that a majority element will exist in the array.
```

**Solutions:**

```java
// Approach 1: Sorting
class Solution {
    public int majorityElement(int[] nums) {
        Arrays.sort(nums);
        return nums[nums.length / 2];
    }
}
```

```java
// Approach 2: Hash Map
class Solution {
    public int majorityElement(int[] nums) {
        int n = nums.length;
        Map<Integer, Integer> map = new HashMap<>();
        
        for (int i = 0; i < n; i++) {
            map.put(nums[i], map.getOrDefault(nums[i], 0) + 1);
        }
        
        n = n / 2;
        for (Map.Entry<Integer, Integer> entry : map.entrySet()) {
            if (entry.getValue() > n) {
                return entry.getKey();
            }
        }
        
        return 0;
    }
}
```

```java
// Approach 3: Boyer-Moore Voting Algorithm
class Solution {
    public int majorityElement(int[] nums) {
        int majority = 0;
        int count = 0;
        
        for (int num : nums) {
            if (count == 0) {
                majority = num;
            }
            
            if (num == majority) {
                count++;
            } else {
                count--;
            }
        }
        
        return majority;
    }
}
```
---

## 229. Majority Element II

**Task:**  
Given an integer array of size n, find all elements that appear more than ⌊ n/3 ⌋ times.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [3,2,3]
```

**Output:**
```text
Output: [3]
```

**Constraints:**
```text
n == nums.length
1 <= n <= 5 * 10^4
-10^9 <= nums[i] <= 10^9
The input is generated such that a majority element will exist in the array.
```

**Solutions:**

```java
// Approach 1: Hash Map
class Solution {
    public List<Integer> majorityElement(int[] nums) {
        // Create a frequency map to store the count of each element
        Map<Integer, Integer> elementCountMap = new HashMap<>();
        
        // Iterate through the input array to count element occurrences
        for (int i = 0; i < nums.length; i++) {
            elementCountMap.put(nums[i], elementCountMap.getOrDefault(nums[i], 0) + 1);
        }
        
        List<Integer> majorityElements = new ArrayList<>();
        int threshold = nums.length / 3;
        
        // Iterate through the frequency map to identify majority elements
        for (Map.Entry<Integer, Integer> entry : elementCountMap.entrySet()) {
            int element = entry.getKey();
            int count = entry.getValue();
            
            // Check if the element count is greater than the threshold
            if (count > threshold) {
                majorityElements.add(element);
            }
        }
        
        return majorityElements;
    }
}
```

```java
// Approach 2: Boyer-Moore Voting Algorithm
class Solution {
    public List<Integer> majorityElement(int[] nums) {
        int majority1 = 0;
        int majority2 = 0;
        int count1 = 0;
        int count2 = 0;

        // Find potential candidates
        for (int num : nums) {
            if (num == majority1) {
                count1++;
            } 
            else if (num == majority2) {
                count2++;
            } 
            else if (count1 == 0) {
                majority1 = num;
                count1 = 1;
            } 
            else if (count2 == 0) {
                majority2 = num;
                count2 = 1;
            } 
            else {
                count1--;
                count2--;
            }
        }

        // Verify candidates
        count1 = 0;
        count2 = 0;

        for (int num : nums) {
            if (num == majority1) {
                count1++;
            } 
            else if (num == majority2) {
                count2++;
            }
        }

        List<Integer> res = new ArrayList<>();
        int n = nums.length;

        if (count1 > n / 3) {
            res.add(majority1);
        }

        if (count2 > n / 3) {
            res.add(majority2);
        }

        return res;
    }
}
```
---

## 796. Rotate String

**Task:**  
Given two strings s and goal, return true if and only if s can become goal after some number of shifts on s.
A shift on s consists of moving the leftmost character of s to the rightmost position.

For example, if s = "abcde", then it will be "bcdea" after one shift.

**Example Input/Output:**  
**Input:**
```text
Input: s = "abcde", goal = "cdeab"
```

**Output:**
```text
Output: true
```

**Constraints:**
```text
1 <= s.length, goal.length <= 100
s and goal consist of lowercase English letters.
```

**Solutions:**

```java
class Solution {
    public boolean rotateString(String s, String goal) {
        if (s.length() != goal.length()) {
            return false;
        }
        return (s + s).contains(goal);
    }
}
```
---

## 1528. Shuffle String

**Task:**  
You are given a string s and an integer array indices of the same length. 
The string s will be shuffled such that the character at the ith position moves to indices[i] in the shuffled string.
Return the shuffled string.

**Example Input/Output:**  
**Input:**
```text
Input: s = "codeleet", indices = [4,5,6,7,0,2,1,3]
```

**Output:**
```text
Output: "leetcode"
Explanation: As shown, "codeleet" becomes "leetcode" after shuffling.
```

**Constraints:**
```text
s.length == indices.length == n
1 <= n <= 100
s consists of only lowercase English letters.
0 <= indices[i] < n
All values of indices are unique.
```

**Solutions:**

```java
class Solution {
    public String restoreString(String s, int[] indices) {
        int len = indices.length;
        char[] arr = new char[len];

        for (int i = 0; i < len; i++) {
            arr[indices[i]] = s.charAt(i);
        }

        return String.valueOf(arr);
    }
}
```
---

## 242. Valid Anagram

**Task:**  
Given two strings s and t, return true if t is an anagram of s, and false otherwise.

**Example Input/Output:**  
**Input:**
```text
Input: s = "anagram", t = "nagaram"
```

**Output:**
```text
Output: true
```

**Constraints:**
```text
1 <= s.length, t.length <= 5 * 10^4
s and t consist of lowercase English letters.
```

**Solutions:**

```java
class Solution {
     public boolean isAnagram(String s, String t) {
       char[] sSortedArray = s.toCharArray();
       char[] tSortedArray = t.toCharArray();
       Arrays.sort(sSortedArray);
       Arrays.sort(tSortedArray);
       String sSortedString = new String(sSortedArray);
       String tSortedString = new String(tSortedArray);
       return sSortedString.equals(tSortedString);
    }
}
```
---

## 49. Group Anagrams

**Task:**  
Given an array of strings strs, group the anagrams together. You can return the answer in any order.

**Example Input/Output:**  
**Input:**
```text
Input: strs = ["eat","tea","tan","ate","nat","bat"]
```

**Output:**
```text
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]
Explanation:
There is no string in strs that can be rearranged to form "bat".
The strings "nat" and "tan" are anagrams as they can be rearranged to form each other.
The strings "ate", "eat", and "tea" are anagrams as they can be rearranged to form each other.
```

**Constraints:**
```text
1 <= strs.length <= 10^4
0 <= strs[i].length <= 100
strs[i] consists of lowercase English letters.
```

**Solutions:**

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> ans = new HashMap<>();

        for (String s : strs) {
            char[] chars = s.toCharArray();
            Arrays.sort(chars);
            String key = new String(chars);
            if (!ans.containsKey(key)) {
                ans.put(key, new ArrayList<>());
            }
            ans.get(key).add(s);
        }

        return new ArrayList<>(ans.values());
    }
}
```
---

## 20. Valid Parentheses

**Task:**  
Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.
An input string is valid if:
Open brackets must be closed by the same type of brackets.
Open brackets must be closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.

**Example Input/Output:**  
**Input:**
```text
Input: s = "([])"
```

**Output:**
```text
Output: true
```

**Constraints:**
```text
1 <= s.length <= 104
s consists of parentheses only '()[]{}'.
```

**Solutions:**

```java
class Solution {
    public boolean isValid(String s) {
        Stack<Character> stack = new Stack<>();
        for (char c : s.toCharArray()) {
            if (c == '(') stack.push(')'); 
            else if (c == '{') stack.push('}'); 
            else if (c == '[') stack.push(']'); 
            else if (stack.isEmpty() || stack.pop() != c) return false;
        }
        return stack.isEmpty();
    }
}
```

```java
class Solution {
    public boolean isValid(String s) {
        Map<Character, Character> map = new HashMap<>();
        map.put(')', '(');
        map.put('}', '{');
        map.put(']', '[');

        Stack<Character> stack = new Stack<>();

        for (char c : s.toCharArray()) {
            if (map.containsValue(c)) {
                stack.push(c);
            } else if (map.containsKey(c)) {
                if (stack.isEmpty() || map.get(c) != stack.pop()) {
                    return false;
                }
            }
        }
        return stack.isEmpty();        
    }
}
```
---

## 225. Implement Stack using Queues

**Task:**  
Implement a last-in-first-out (LIFO) stack using only two queues. The implemented stack should support all the functions of a normal stack (push, top, pop, and empty).

Implement the MyStack class:
void push(int x) Pushes element x to the top of the stack.
int pop() Removes the element on the top of the stack and returns it.
int top() Returns the element on the top of the stack.
boolean empty() Returns true if the stack is empty, false otherwise.

Notes:
You must use only standard operations of a queue, which means that only push to back, peek/pop from front, size and is empty operations are valid.
Depending on your language, the queue may not be supported natively. 
You may simulate a queue using a list or deque (double-ended queue) as long as you use only a queue's standard operations.

**Example Input/Output:**  
**Input:**
```text
["MyStack", "push", "push", "top", "pop", "empty"]
[[], [1], [2], [], [], []]
```

**Output:**
```text
Output
[null, null, null, 2, 2, false]

Explanation
MyStack myStack = new MyStack();
myStack.push(1);
myStack.push(2);
myStack.top(); // return 2
myStack.pop(); // return 2
myStack.empty(); // return False
```

**Constraints:**
```text
1 <= x <= 9
At most 100 calls will be made to push, pop, top, and empty.
All the calls to pop and top are valid.
```

**Solutions:**

```java
class MyStack {

    private Queue<Integer> q;

    public MyStack() {
        q = new LinkedList<>();
    }

    public void push(int x) {
        q.add(x);
        for (int i = 0; i < q.size() - 1; i++) {
            q.add(q.poll());
        }
    }

    public int pop() {
        return q.poll();
    }

    public int top() {
        return q.peek();
    }

    public boolean empty() {
        return q.isEmpty();
    }
}
```

```java
class MyStack {

    private Queue<Integer> q1;
    private Queue<Integer> q2;

    public MyStack() {
        q1 = new ArrayDeque<>();
        q2 = new ArrayDeque<>();
    }

    public void push(int x) {
        q1.add(x);
    }

    public int pop() {
        while (q1.size() > 1) {
            q2.add(q1.poll());
        }

        int poppedVal = q1.poll();
        Queue<Integer> temp = q1;
        q1 = q2;
        q2 = temp;

        return poppedVal;
    }

    public int top() {
        while (q1.size() > 1) {
            q2.add(q1.poll());
        }

        int topVal = q1.peek();
        q2.add(q1.poll());
        Queue<Integer> temp = q1;
        q1 = q2;
        q2 = temp;

        return topVal;
    }

    public boolean empty() {
        return q1.isEmpty();
    }
}
```
---

## 232. Implement Queue using Stacks

**Task:**  
Implement a first in first out (FIFO) queue using only two stacks. The implemented queue should support all the functions of a normal queue (push, peek, pop, and empty).

Implement the MyQueue class:

- void push(int x) Pushes element x to the back of the queue.
- int pop() Removes the element from the front of the queue and returns it.
- int peek() Returns the element at the front of the queue.
- boolean empty() Returns true if the queue is empty, false otherwise.

Notes:
- You must use only standard operations of a stack, which means only push to top, peek/pop from top, size, and is empty operations are valid.
- Depending on your language, the stack may not be supported natively. You may simulate a stack using a list or deque (double-ended queue) as long as you use only a stack's standard operations.

**Example Input/Output:**  
**Input:**
```text
["MyQueue", "push", "push", "peek", "pop", "empty"]
[[], [1], [2], [], [], []]
```

**Output:**
```text
Output
[null, null, null, 1, 1, false]

Explanation
MyQueue myQueue = new MyQueue();
myQueue.push(1); // queue is: [1]
myQueue.push(2); // queue is: [1, 2] (leftmost is front of the queue)
myQueue.peek(); // return 1
myQueue.pop(); // return 1, queue is [2]
myQueue.empty(); // return false
```

**Constraints:**
```text
1 <= x <= 9
At most 100 calls will be made to push, pop, peek, and empty.
All the calls to pop and peek are valid.
```

**Solutions:**

```java
class MyQueue {
    private Stack<Integer> input;
    private Stack<Integer> output;

    public MyQueue() {
        input = new Stack<>();
        output = new Stack<>();
    }

    public void push(int x) {
        input.push(x);
    }

    public int pop() {
        peek();
        return output.pop();
    }

    public int peek() {
        if (output.isEmpty()) {
            while (!input.isEmpty()) {
                output.push(input.pop());
            }
        }
        return output.peek();
    }

    public boolean empty() {
        return input.isEmpty() && output.isEmpty();
    }
}
```
---

## 946. Validate Stack Sequences

**Task:**  
Given two integer arrays pushed and popped each with distinct values, return true if this could have been the result of a sequence of push and pop operations on an initially empty stack, or false otherwise.

**Example Input/Output:**  
**Input:**
```text
Input: pushed = [1,2,3,4,5], popped = [4,5,3,2,1]
```

**Output:**
```text
Output: true
Explanation: We might do the following sequence:
push(1), push(2), push(3), push(4),
pop() -> 4,
push(5),
pop() -> 5, pop() -> 3, pop() -> 2, pop() -> 1
```

**Constraints:**
```text
1 <= pushed.length <= 1000
0 <= pushed[i] <= 1000
All the elements of pushed are unique.
popped.length == pushed.length
popped is a permutation of pushed.
```

**Solutions:**

```java
class Solution {
    public boolean validateStackSequences(int[] pushed, int[] popped) {
        int i = 0;
        int j = 0;

        for (int val : pushed) {
            pushed[i++] = val;
            while(i > 0 && pushed[i - 1] == popped[j]) {
                i--;
                j++;
            }
        }
        return i == 0;
    }
}
```

```java
class Solution {
    public boolean validateStackSequences(int[] pushed, int[] popped) {
        Stack<Integer> st = new Stack<>();
        int l = 0;
        for (int i : pushed) {
            st.push(i);
            while (!st.empty() && st.peek() == popped[l]) {
                st.pop();
                l++;
            }
        }
        return st.empty();
    }
}
```
---

## 125. Valid Palindrome

**Task:**  
A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Alphanumeric characters include letters and numbers.

Given a string s, return true if it is a palindrome, or false otherwise.

**Example Input/Output:**  
**Input:**
```text
Input: s = "A man, a plan, a canal: Panama"
```

**Output:**
```text
Output: true
Explanation: "amanaplanacanalpanama" is a palindrome.
```

**Constraints:**
```text
1 <= s.length <= 2 * 105
s consists only of printable ASCII characters.
```

**Solutions:**

```java
class Solution {
    public boolean isPalindrome(String s) {
        s = s.toLowerCase().replaceAll("[^a-z0-9]", "");
        int left = 0;
        int right = s.length() - 1;

        while (left < right) {
            if (s.charAt(left) != s.charAt(right)) {
                return false;
            }
            left++;
            right--;
        }
        return true;        
    }
}
```
---

## 66. Plus One

**Task:**  
You are given a large integer represented as an integer array digits, where each digits[i] is the ith digit of the integer. The digits are ordered from most significant to least significant in left-to-right order. The large integer does not contain any leading 0's.

Increment the large integer by one and return the resulting array of digits.

**Example Input/Output:**  
**Input:**
```text
Input: digits = [1,2,3]
```

**Output:**
```text
Output: [1,2,4]
Explanation: The array represents the integer 123.
Incrementing by one gives 123 + 1 = 124.
Thus, the result should be [1,2,4].
```

**Constraints:**
```text
1 <= digits.length <= 100
0 <= digits[i] <= 9
digits does not contain any leading 0's.
```

**Solutions:**

```java
class Solution {
    public int[] plusOne(int[] digits) {
        for (int i = digits.length - 1; i >= 0; i--) {
            if (digits[i] < 9) {
                digits[i]++;
                return digits;
            }
            digits[i] = 0;
        }
        digits = new int[digits.length + 1];
        digits[0] = 1;
        return digits;   
    }
}
```
---

## 136. Single Number

**Task:**  
Given a non-empty array of integers nums, every element appears twice except for one. Find that single one.
You must implement a solution with a linear runtime complexity and use only constant extra space.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [2,2,1]
```

**Output:**
```text
Output: 1
```

**Constraints:**
```text
1 <= nums.length <= 3 * 104
-3 * 104 <= nums[i] <= 3 * 104
Each element in the array appears twice except for one element which appears only once.
```

**Solutions:**

```java
class Solution {
    public int singleNumber(int[] nums) {
        int res = 0;
        for (int n : nums) {
            res ^= n; // xor same number = 0 and single number remains
        }
        return res;        
    }
}
```
---

## 231. Power of Two

**Task:**  
Given an integer n, return true if it is a power of two. Otherwise, return false.
An integer n is a power of two, if there exists an integer x such that n == 2^x.

**Example Input/Output:**  
**Input:**
```text
Input: n = 16
```

**Output:**
```text
Output: true
Explanation: 2^4 = 16
```

**Constraints:**
```text
-2^31 <= n <= 2^31 - 1
```

**Solutions:**

```java
public class Solution {
    public boolean isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }
}
```
---

## 342. Power of Four

**Task:**  
Given an integer n, return true if it is a power of four. Otherwise, return false.
An integer n is a power of four, if there exists an integer x such that n == 4^x.

**Example Input/Output:**  
**Input:**
```text
Input: n = 16
```

**Output:**
```text
Output: true
```

**Constraints:**
```text
-2^31 <= n <= 2^31 - 1
```

**Solutions:**

```java
class Solution {
    public boolean isPowerOfFour(int n) {
        return (n & (n - 1)) == 0 && n % 3 == 1;
    }
}
```
---

## 326. Power of Three

**Task:**  
Given an integer n, return true if it is a power of three. Otherwise, return false.

An integer n is a power of three, if there exists an integer x such that n == 3^x.

**Example Input/Output:**  
**Input:**
```text
Input: n = 27
```

**Output:**
```text
Output: true
Explanation: 27 = 33
```

**Constraints:**
```text
-2^31 <= n <= 2^31 - 1
```

**Solutions:**

```java
public class Solution {
    public boolean isPowerOfThree(int n) {
        if (n < 1) return false;
        while (n % 3 == 0) n /= 3;
        return n == 1;   
    }
}
```
---

## 1780. Check if Number is a Sum of Powers of Three

**Task:**  
Given an integer n, return true if it is possible to represent n as the sum of distinct powers of three. Otherwise, return false.

An integer y is a power of three if there exists an integer x such that y == 3^x.

**Example Input/Output:**  
**Input:**
```text
Input: n = 12
```

**Output:**
```text
Output: true
Explanation: 12 = 3^1 + 3^2
```

**Constraints:**
```text
1 <= n <= 10^7
```

**Solutions:**

```java
class Solution {
    public boolean checkPowersOfThree(int n) {
        while (n > 0) {
            if (n % 3 == 2) return false;
            n /= 3;
        }
        return true;
    }
}
```
---

## 593. Valid Square

**Task:**  
Given the coordinates of four points in 2D space p1, p2, p3 and p4, return true if the four points construct a square.
The coordinate of a point pi is represented as [xi, yi]. The input is not given in any order.
A valid square has four equal sides with positive length and four equal angles (90-degree angles).

**Example Input/Output:**  
**Input:**
```text
Input: p1 = [0,0], p2 = [1,1], p3 = [1,0], p4 = [0,1]
Input: p1 = [0,0], p2 = [1,1], p3 = [1,0], p4 = [0,12]
```

**Output:**
```text
Output: true
Output: false
```

**Constraints:**
```text
p1.length == p2.length == p3.length == p4.length == 2
-104 <= xi, yi <= 104
```

**Solutions:**

```java
class Solution {
    public boolean validSquare(int[] p1, int[] p2, int[] p3, int[] p4) {
        Set<Integer> set = new HashSet();
        set.add(distanceSquare(p1, p2));
        set.add(distanceSquare(p1, p3));
        set.add(distanceSquare(p1, p4));
        set.add(distanceSquare(p2, p3));
        set.add(distanceSquare(p2, p4));
        set.add(distanceSquare(p3, p4));
        return !set.contains(0) && set.size() == 2;
    }
    private int distanceSquare(int[] a, int[] b){
        return (a[0] - b[0]) * (a[0] - b[0]) + (a[1] - b[1]) * (a[1] - b[1]);
    }
}
```
---

## 509. Fibonacci Number

**Task:**  
The Fibonacci numbers, commonly denoted F(n) form a sequence, called the Fibonacci sequence,
such that each number is the sum of the two preceding ones, starting from 0 and 1. That is,

F(0) = 0, F(1) = 1
F(n) = F(n - 1) + F(n - 2), for n > 1.

Given n, calculate F(n).

**Example Input/Output:**  
**Input:**
```text
Input: n = 4
```

**Output:**
```text
Output: 3
Explanation: F(4) = F(3) + F(2) = 2 + 1 = 3.
```

**Constraints:**
```text
0 <= n <= 30
```

**Solutions:**

```java
class Solution {
    public int fib(int n) {
        if(n <= 1) return n;
        return fib(n - 1) + fib(n - 2);
    }
}
```

```java
class Solution {
    public int fib(int n) {
        if(n <= 1) return n;

        int fib[] = new int[n + 1];
        fib[0] = 0;
        fib[1] = 1;

        for (int i = 2; i <= n; i++) {
            fib[i] = fib[i - 1] + fib[i - 2];
        }

        return fib[n];
    }
}
```

```java
class Solution {
    public int fib(int n) {
        if (n <= 1) return n;

        int prev2 = 0;
        int prev1 = 1;

        for (int i = 2; i <= n; i++) {
            int current = prev1 + prev2;
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```
---

## 70. Climbing Stairs

**Task:**  
You are climbing a staircase. It takes n steps to reach the top.

Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?

F(0) = 0, F(1) = 1
F(n) = F(n - 1) + F(n - 2), for n > 1.

Given n, calculate F(n).

**Example Input/Output:**  
**Input:**
```text
Input: n = 3
```

**Output:**
```text
Output: 3
Explanation: There are three ways to climb to the top.
1. 1 step + 1 step + 1 step
2. 1 step + 2 steps
3. 2 steps + 1 step
```

**Constraints:**
```text
0 <= n <= 45
```

**Solutions:**

```java
// Recursive, Time complexity: O(2^n), Space complexity: O(n)
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;

        return climbStairs(n - 1) + climbStairs(n - 2);
    }
}
```

```java
// Recursion + Memoization (Top-Down DP), Time complexity: O(n), Space complexity: O(n)
class Solution {
    public int climbStairs(int n) {
        int[] memo = new int[n + 1];
        return solve(n, memo);
    }

    private int solve(int n, int[] memo) {
        if (n <= 2) return n;

        if (memo[n] != 0) return memo[n];

        memo[n] = solve(n - 1, memo) + solve(n - 2, memo);
        return memo[n];
    }
}
```

```java
// Tabulation (Bottom-Up DP), Time complexity: O(n), Space complexity: O(n)
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;

        int[] dp = new int[n + 1];
        dp[1] = 1;
        dp[2] = 2;

        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }

        return dp[n];
    }
}
```

```java
// Space Optimized DP (Best Solution), Time complexity: O(n), Space complexity: O(1)
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;

        int prev2 = 1;
        int prev1 = 2;

        for (int i = 3; i <= n; i++) {
            int current = prev1 + prev2;
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```
---

## 746. Min Cost Climbing Stairs

**Task:**  
You are given an integer array cost where cost[i] is the cost of ith step on a staircase. Once you pay the cost, you can either climb one or two steps.

You can either start from the step with index 0, or the step with index 1.

Return the minimum cost to reach the top of the floor.

**Example Input/Output:**  
**Input:**
```text
Input: cost = [1,100,1,1,1,100,1,1,100,1]
```

**Output:**
```text
Output: 6
Explanation: You will start at index 0.
- Pay 1 and climb two steps to reach index 2.
- Pay 1 and climb two steps to reach index 4.
- Pay 1 and climb two steps to reach index 6.
- Pay 1 and climb one step to reach index 7.
- Pay 1 and climb two steps to reach index 9.
- Pay 1 and climb one step to reach the top.
The total cost is 6.
```

**Constraints:**
```text
2 <= cost.length <= 1000
0 <= cost[i] <= 999
```

**Solutions:**

```java
// Tabulation (Bottom-Up DP), Time complexity: O(n), Space complexity: O(n)
class Solution {
    public int minCostClimbingStairs(int[] cost) {
        int n = cost.length;
        int[] dp = new int[n];

        dp[0] = cost[0];
        dp[1] = cost[1];

        for (int i = 2; i < n; i++) {
            dp[i] = Math.min(dp[i - 1], dp[i - 2]) + cost[i];
        }
        
        return Math.min(dp[n - 1], dp[n - 2]);
    }
}
```

```java
// Space Optimized DP (Best Solution), Time complexity: O(n), Space complexity: O(1)
class Solution {
    public int minCostClimbingStairs(int[] cost) {
        int n = cost.length;

        int prev2 = cost[0];
        int prev1 = cost[1];

        for (int i = 2; i < n; i++) {
            int current = Math.min(prev1, prev2) + cost[i];
            prev2 = prev1;
            prev1 = current;
        }

        return Math.min(prev1, prev2);
    }
}
```
---

## 198. House Robber

**Task:**  
You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed, the only constraint stopping you from robbing each of them is that adjacent houses have security systems connected and it will automatically contact the police if two adjacent houses were broken into on the same night.

Given an integer array nums representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [1,2,3,1]
```

**Output:**
```text
Output: 4
Explanation: Rob house 1 (money = 1) and then rob house 3 (money = 3).
Total amount you can rob = 1 + 3 = 4.
```

**Constraints:**
```text
1 <= nums.length <= 100
0 <= nums[i] <= 400
```

**Solutions:**

```java
// Tabulation (Bottom-Up DP), Time complexity: O(n), Space complexity: O(n)
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];

        int[] dp = new int[n];
        dp[0] = nums[0];
        dp[1] = Math.max(nums[0], nums[1]);

        for (int i = 2; i < n; i++) {
            dp[i] = Math.max(nums[i] + dp[i - 2], dp[i - 1]);
        }

        return dp[n - 1];
    }
}
```

```java
// Space Optimized DP (Best Solution), Time complexity: O(n), Space complexity: O(1)
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];

        int prev2 = nums[0];
        int prev1 = Math.max(nums[0], nums[1]);

        for (int i = 2; i < n; i++) {
            int current = Math.max(nums[i] + prev2, prev1);
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```
---

## 213. House Robber II

**Task:**  
You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed. All houses at this place are arranged in a circle. That means the first house is the neighbor of the last one. Meanwhile, adjacent houses have a security system connected, and it will automatically contact the police if two adjacent houses were broken into on the same night.

Given an integer array nums representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

**Example Input/Output:**  
**Input:**
```text
Input: nums = [1,2,3,1]
```

**Output:**
```text
Output: 4
Explanation: Rob house 1 (money = 1) and then rob house 3 (money = 3).
Total amount you can rob = 1 + 3 = 4.
```

**Constraints:**
```text
1 <= nums.length <= 100
0 <= nums[i] <= 1000
```

**Solutions:**

```java
// Space Optimized DP (Best Solution), Time complexity: O(n), Space complexity: O(1)
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;

        if (n == 1) return nums[0];

        return Math.max(
            robLinear(nums, 0, n - 1),
            robLinear(nums, 1, n)
        );
    }

    private int robLinear(int[] nums, int start, int end) {
        int prev2 = 0;
        int prev1 = 0;

        for (int i = start; i < end; i++) {
            int current = Math.max(nums[i] + prev2, prev1);
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```
---

## 91. Decode Ways

**Task:**  
You have intercepted a secret message encoded as a string of numbers. The message is decoded via the following mapping:

"1" -> 'A'

"2" -> 'B'

...

"25" -> 'Y'

"26" -> 'Z'

However, while decoding the message, you realize that there are many different ways you can decode the message because some codes are contained in other codes ("2" and "5" vs "25").

For example, "11106" can be decoded into:
- "AAJF" with the grouping (1, 1, 10, 6)
- "KJF" with the grouping (11, 10, 6)
- The grouping (1, 11, 06) is invalid because "06" is not a valid code (only "6" is valid).

Note: there may be strings that are impossible to decode.

Given a string s containing only digits, return the number of ways to decode it. If the entire string cannot be decoded in any valid way, return 0.

The test cases are generated so that the answer fits in a 32-bit integer.

**Example Input/Output:**  
**Input:**
```text
Input: s = "226"
```

**Output:**
```text
Output: 3
Explanation:
"226" could be decoded as "BZ" (2 26), "VF" (22 6), or "BBF" (2 2 6).
```

**Constraints:**
```text
1 <= s.length <= 100
s contains only digits and may contain leading zero(s).
```

**Solutions:**

```java
// Tabulation (Bottom-Up DP), Time complexity: O(n), Space complexity: O(n)
class Solution {
    public int numDecodings(String s) {
         if(s == null || s.length() == 0 || s.charAt(0) == '0'){
            return 0;
        }
        int n = s.length();
        int[] dp = new int[n + 1];

        dp[0] = 1;
        dp[1] = 1;

        for (int i = 2; i <= n; i++) {
            if(s.charAt(i - 1) != '0'){
                dp[i] += dp[i - 1];
            }
            int twoDigits = (s.charAt(i - 2) - '0') * 10 + (s.charAt(i - 1) - '0');

            if (twoDigits >= 10 && twoDigits <= 26) {
                dp[i] += dp[i - 2];
            }
        }

        return dp[n];
    }
}
```

```java
// Space Optimized DP (Best Solution), Time complexity: O(n), Space complexity: O(1)
class Solution {
    public int numDecodings(String s) {

        if (s == null || s.length() == 0 || s.charAt(0) == '0')
            return 0;

        int prev2 = 1;
        int prev1 = 1;

        for (int i = 2; i <= s.length(); i++) {
            int current = 0;

            if (s.charAt(i - 1) != '0')
                current += prev1;

            int twoDigits = (s.charAt(i - 2) - '0') * 10 + (s.charAt(i - 1) - '0');

            if (twoDigits >= 10 && twoDigits <= 26)
                current += prev2;

            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```
---

## 322. Coin Change

**Task:**  
You are given an integer array coins representing coins of different denominations and an integer amount representing a total amount of money.

Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

You may assume that you have an infinite number of each kind of coin.

**Example Input/Output:**  
**Input:**
```text
Input: coins = [1,2,5], amount = 11
```

**Output:**
```text
Output: 3
Explanation: 11 = 5 + 5 + 1
```

**Constraints:**
```text
1 <= coins.length <= 12
1 <= coins[i] <= 2^31 - 1
0 <= amount <= 10^4
```

**Solutions:**

```java
// Tabulation (Bottom-Up DP), Time complexity: O(n), Space complexity: O(n)
class Solution {
    public int coinChange(int[] coins, int amount) {

        int[] dp = new int[amount + 1];
        Arrays.fill(dp, amount + 1);

        dp[0] = 0;

        for (int coin : coins) {
            for (int i = coin; i <= amount; i++) {
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
            }
        }

        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```
---

## 876. Middle of the Linked List

**Task:**  
Given the head of a singly linked list, return the middle node of the linked list.

If there are two middle nodes, return the second middle node.

**Example Input/Output:**  
**Input:**
```text
1 -> 2 -> 3 -> 4 -> 5
Input: head = [1,2,3,4,5]
```

**Output:**
```text
3 -> 4 -> 5
Output: [3,4,5]
Explanation: The middle node of the list is node 3.
```

**Constraints:**
```text
The number of nodes in the list is in the range [1, 100].
1 <= Node.val <= 100
```

**Solutions:**

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode middleNode(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }
}
```
---

## 83. Remove Duplicates from Sorted List

**Task:**  
Given the head of a sorted linked list, delete all duplicates such that each element appears only once. Return the linked list sorted as well.

**Example Input/Output:**  
**Input:**
```text
1 -> 1 -> 2
Input: head = [1,1,2]
```

**Output:**
```text
1 -> 2
Output: [1,2]
```

**Constraints:**
```text
The number of nodes in the list is in the range [0, 300].
-100 <= Node.val <= 100
The list is guaranteed to be sorted in ascending order.
```

**Solutions:**

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
   public ListNode deleteDuplicates(ListNode head) {
        ListNode current = head;

        while (current != null && current.next != null) {
            if (current.val == current.next.val) {
                current.next = current.next.next;
            } else {
                current = current.next;
            }
        }

        return head;
    }
}
```
---

## 203. Remove Linked List Elements

**Task:**  
Given the head of a linked list and an integer val,
remove all the nodes of the linked list that has Node.val == val, and return the new head.

**Example Input/Output:**  
**Input:**
```text
1 -> 2 -> 6 -> 3 -> 4-> 5 -> 6
Input: head = [1,2,6,3,4,5,6], val = 6
```

**Output:**
```text
1 -> 2 -> 3 -> 4-> 5
Output: [1,2,3,4,5]
```

**Constraints:**
```text
The number of nodes in the list is in the range [0, 10^4].
1 <= Node.val <= 50
0 <= val <= 50
```

**Solutions:**

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode removeElements(ListNode head, int val) {
        ListNode dummy = new ListNode(0, head), curr = dummy;
        while (curr.next != null) {
            if (curr.next.val == val) {
                curr.next = curr.next.next;
            } else {
                curr = curr.next;
            }
        }
        return dummy.next;
    }
}

```

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode removeElements(ListNode head, int val) {
        if(head == null) return null;
        head.next = removeElements(head.next, val);
        return head.val == val ? head.next : head;
    }
}
```
---

## 237. Delete Node in a Linked List

**Task:**  
There is a singly-linked list head and we want to delete a node node in it.

You are given the node to be deleted node. You will not be given access to the first node of head.

All the values of the linked list are unique, and it is guaranteed that the given node node is not the last node in the linked list.

Delete the given node. Note that by deleting the node, we do not mean removing it from memory. We mean:
- The value of the given node should not exist in the linked list.
- The number of nodes in the linked list should decrease by one.
- All the values before node should be in the same order.
- All the values after node should be in the same order.

**Example Input/Output:**  
**Input:**
```text
4 -> 5 -> 1 -> 9
Input: head = [4,5,1,9], node = 5
```

**Output:**
```text
4 -> 1 -> 9
Output: [4,1,9]
Explanation: You are given the second node with value 5,
the linked list should become 4 -> 1 -> 9 after calling your function.
```

**Constraints:**
```text
The number of the nodes in the given list is in the range [2, 1000].
-1000 <= Node.val <= 1000
The value of each node in the list is unique.
The node to be deleted is in the list and is not a tail node.
```

**Solutions:**

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) { val = x; }
 * }
 */
class Solution {
    public void deleteNode(ListNode node) {
        node.val = node.next.val;
        node.next = node.next.next;
    }
}
```
---

## 19. Remove Nth Node From End of List

**Task:**  
Given the head of a linked list, remove the nth node from the end of the list and return its head.

**Example Input/Output:**  
**Input:**
```text
1 -> 2 -> 3 -> 4 -> 5
Input: head = [1,2,3,4,5], n = 2
```

**Output:**
```text
1 -> 2 -> 3 -> 5
Output: [1,2,3,5]
```

**Constraints:**
```text
The number of nodes in the list is sz.
1 <= sz <= 30
0 <= Node.val <= 100
1 <= n <= sz
```

**Solutions:**

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0, head);
        ListNode fast = dummy;
        ListNode slow = dummy;

        // Move fast n+1 steps ahead
        for (int i = 0; i <= n; i++) {
            fast = fast.next;
        }

        // Move both pointers fast on null and slow before deleted node
        while (fast != null) {
            fast = fast.next;
            slow = slow.next;
        }

        // Delete node
        slow.next = slow.next.next;

        return dummy.next;
    }
}
```
---

## 206. Reverse Linked List

**Task:**  
Given the head of a singly linked list, reverse the list, and return the reversed list.

**Example Input/Output:**  
**Input:**
```text
1 -> 2 -> 3 -> 4 -> 5
Input: head = [1,2,3,4,5]
```

**Output:**
```text
5 -> 4 -> 3 -> 2 -> 1
Output: [5,4,3,2,1]
```

**Constraints:**
```text
The number of nodes in the list is the range [0, 5000].
-5000 <= Node.val <= 5000
```

**Solutions:**

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode current = head;

        while(current != null) {
            ListNode next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        return prev;
    }
}
```
---

## 100. Same Tree

**Task:**  
Given the roots of two binary trees p and q, write a function to check if they are the same or not.
Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

**Example Input/Output:**  
**Input:**
```text
     (1)             (1)
    /   \           /   \
  (2)   (3)       (2)   (3)

Input: p = [1,2,3], q = [1,2,3]
```

**Output:**
```text
Output: true
```

**Constraints:**
```text
The number of nodes in both trees is in the range [0, 100].
-10^4 <= Node.val <= 10^4
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) {
            return true;
        }

        if (p == null || q == null) {
            return false;
        }

        return p.val == q.val
                && isSameTree(p.left, q.left)
                && isSameTree(p.right, q.right);
    }
}
```
---

## 101. Symmetric Tree

**Task:**  
Given the root of a binary tree, check whether it is a mirror of itself (i.e., symmetric around its center).

**Example Input/Output:**  
**Input:**
```text
          (1)
        /     \
       /   |   \
     (2)   |   (2)
     / \   |   / \
   (3) (4) | (4) (3)
           |

Input: root = [1,2,2,3,4,4,3]
```

**Output:**
```text
Output: true
```

**Constraints:**
```text
The number of nodes in the tree is in the range [1, 1000].
-100 <= Node.val <= 100
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public boolean isSymmetric(TreeNode root) {
        return isMirror(root.left, root.right);
    }
    
    private boolean isMirror(TreeNode n1, TreeNode n2) {
        if (n1 == null && n2 == null) {
            return true;
        }
        
        if (n1 == null || n2 == null) {
            return false;
        }
        
        return n1.val == n2.val 
                && isMirror(n1.left, n2.right) 
                && isMirror(n1.right, n2.left);
    }
}
```
---

## 226. Invert Binary Tree

**Task:**  
Given the root of a binary tree, invert the tree, and return its root.

**Example Input/Output:**  
**Input:**
```text
          (4)                         (4)
        /     \                     /     \
       /       \                   /       \
     (2)       (7)               (7)       (2)
     / \       / \               / \       / \
   (1) (3)   (6) (9)           (9) (6)   (3) (1)

Input: root = [4,2,7,1,3,6,9]
```

**Output:**
```text
Output: [4,7,2,9,6,3,1]
```

**Constraints:**
```text
The number of nodes in the tree is in the range [0, 100].
-100 <= Node.val <= 100
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) {
            return null;
        }
        
        TreeNode temp = root.left;
        root.left = root.right;
        root.right = temp;
        
        invertTree(root.left);
        invertTree(root.right);
        
        return root;        
    }
}
```
---

## 257. Binary Tree Paths

**Task:**  
Given the root of a binary tree, return all root-to-leaf paths in any order.
A leaf is a node with no children.

**Example Input/Output:**  
**Input:**
```text
          (1)
        /     \
       /       \
     (2)       (3)
       \
       (5)

Input: root = [1,2,3,null,5]
```

**Output:**
```text
Output: ["1->2->5","1->3"]
```

**Constraints:**
```text
The number of nodes in the tree is in the range [1, 100].
-100 <= Node.val <= 100
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public List<String> binaryTreePaths(TreeNode root) {
    List<String> answer = new ArrayList<String>();
    if (root != null) binaryTreePaths(root, "", answer);
    return answer;
    }
    private void binaryTreePaths(TreeNode root, String path, List<String> answer) {
        if (root.left == null && root.right == null) answer.add(path + root.val);
        if (root.left != null) binaryTreePaths(root.left, path + root.val + "->", answer);
        if (root.right != null) binaryTreePaths(root.right, path + root.val + "->", answer);
    }
}
```
---

## 98. Validate Binary Search Tree

**Task:**  
Given the root of a binary tree, determine if it is a valid binary search tree (BST).

A valid BST is defined as follows:
- The left subtree of a node contains only nodes with keys strictly less than the node's key.
- The right subtree of a node contains only nodes with keys strictly greater than the node's key.
- Both the left and right subtrees must also be binary search trees.

**Example Input/Output:**  
**Input:**
```text
          (2)
        /     \
       /       \
     (1)       (3)

          (5)
        /     \
       /       \
     (1)       (4)
               / \
             (3) (6)

Input: root = [2,1,3]
Input: root = [5,1,4,null,null,3,6]
```

**Output:**
```text
Output: true
Output: false
Explanation: The root node's value is 5 but its right child's value is 4.
```

**Constraints:**
```text
The number of nodes in the tree is in the range [1, 10^4].
-2^31 <= Node.val <= 2^31 - 1
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public boolean isValidBST(TreeNode root) {
        return isValidBST(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    private boolean isValidBST(TreeNode node, long minimum, long maximum) {
        if (node == null) return true;
        if (!(node.val > minimum && node.val < maximum)) return false;
        return isValidBST(node.left, minimum, node.val) 
                && isValidBST(node.right, node.val, maximum);
    }

}
```
---

## 700. Search in a Binary Search Tree

**Task:**  
You are given the root of a binary search tree (BST) and an integer val.

Find the node in the BST that the node's value equals val and return the subtree rooted with that node.
If such a node does not exist, return null.

**Example Input/Output:**  
**Input:**
```text
          (4)
        /     \
       /       \
     (2)       (7)
     / \
   (1) (3)

Input: root = [4,2,7,1,3], val = 2
```

**Output:**
```text
Output: [2,1,3]
```

**Constraints:**
```text
The number of nodes in the tree is in the range [1, 5000].
1 <= Node.val <= 10^7
root is a binary search tree.
1 <= val <= 10^7
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode searchBST(TreeNode root, int val) {
        if (root == null) {
            return null;
        }
        if (root.val == val) {
            return root;
        } else if (root.val > val) {
            return searchBST(root.left, val);
        } else {
            return searchBST(root.right, val);
        }        
    }
}
```
---

## 108. Convert Sorted Array to Binary Search Tree

**Task:**  
Given an integer array nums where the elements are sorted in ascending order,
convert it to a height-balanced binary search tree.

**Example Input/Output:**  
**Input:**
```text
          (0)
        /     \
       /       \
     (-3)      (9)
     /         /
  (-10)      (5)

Input: nums = [-10,-3,0,5,9]
```

**Output:**
```text
Output: [0,-3,9,-10,null,5]
Explanation: [0,-10,5,null,-3,null,9] is also accepted:
```

**Constraints:**
```text
1 <= nums.length <= 10^4
-10^4 <= nums[i] <= 10^4
nums is sorted in a strictly increasing order.
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {
        return convert(nums, 0, nums.length - 1);
    }

    private TreeNode convert(int[] nums, int left, int right) {
        if (left > right) {
            return null;
        }

        int mid = left + (right - left) / 2;

        TreeNode node = new TreeNode(nums[mid]);

        node.left = convert(nums, left, mid - 1);
        node.right = convert(nums, mid + 1, right);

        return node;
    }
}
```
---

## 94. Binary Tree Inorder Traversal

**Task:**  
Given the root of a binary tree, return the inorder traversal of its nodes' values.

**Example Input/Output:**  
**Input:**
```text
            (1)
         /       \
       /           \
     (2)           (3)
     / \             \
   (4) (5)           (8)
       / \           /
     (6) (7)       (9)
           
Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
```

**Output:**
```text
Output: [4,2,6,5,7,1,3,9,8]
```

**Constraints:**
```text
The number of nodes in the tree is in the range [0, 100].
-100 <= Node.val <= 100
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        inorder(root, res);
        return res;        
    }

    private void inorder(TreeNode node, List<Integer> res) {
        if (node == null) return;
        inorder(node.left, res);
        res.add(node.val);
        inorder(node.right, res);
    }    
}
```
---

## 144. Binary Tree Preorder Traversal

**Task:**  
Given the root of a binary tree, return the preorder traversal of its nodes' values.

**Example Input/Output:**  
**Input:**
```text
            (1)
         /       \
       /           \
     (2)           (3)
     / \             \
   (4) (5)           (8)
       / \           /
     (6) (7)       (9)
           
Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
```

**Output:**
```text
Output: [1,2,4,5,6,7,3,8,9]
```

**Constraints:**
```text
The number of nodes in the tree is in the range [0, 100].
-100 <= Node.val <= 100
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        preorder(root, res);
        return res;        
    }

    private void preorder(TreeNode node, List<Integer> res) {
        if (node == null) return;
        res.add(node.val);
        preorder(node.left, res);
        preorder(node.right, res);
    }    
}
```
---

## 145. Binary Tree Postorder Traversal

**Task:**  
Given the root of a binary tree, return the preorder traversal of its nodes' values.

**Example Input/Output:**  
**Input:**
```text
            (1)
         /       \
       /           \
     (2)           (3)
     / \             \
   (4) (5)           (8)
       / \           /
     (6) (7)       (9)
           
Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
```

**Output:**
```text
Output: [4,6,7,5,2,9,8,3,1]
```

**Constraints:**
```text
The number of nodes in the tree is in the range [0, 100].
-100 <= Node.val <= 100
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        postorder(root, res);
        return res;        
    }

    private void postorder(TreeNode node, List<Integer> res) {
        if (node == null) return;
        postorder(node.left, res);
        postorder(node.right, res);
        res.add(node.val);
    }
}
```
---

## 112. Path Sum

**Task:**  
Given the root of a binary tree and an integer targetSum,
return true if the tree has a root-to-leaf path such that adding up all the values along the path equals targetSum.

A leaf is a node with no children.

**Example Input/Output:**  
**Input:**
```text
            (5)
          /     \
         /       \
       (4)       (8)
       /         / \
    (11)      (13) (4)
    /  \
  (7)  (2)
           
Input: root = [5,4,8,11,null,13,4,7,2,null,null,null,1], targetSum = 22
```

**Output:**
```text
Output: true
Explanation: The root-to-leaf path with the target sum is shown.
```

**Constraints:**
```text
The number of nodes in the tree is in the range [0, 5000].
-1000 <= Node.val <= 1000
-1000 <= targetSum <= 1000
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public boolean hasPathSum(TreeNode root, int targetSum) {
        if (root == null) {
            return false;
        }
        if (root.left == null && root.right == null) {
            return targetSum - root.val == 0;
        }
        targetSum -= root.val;
        return hasPathSum(root.left, targetSum) || hasPathSum(root.right, targetSum);        
    }
}
```
---

## 102. Binary Tree Level Order Traversal

**Task:**  
Given the root of a binary tree, return the level order traversal of its nodes' values. (i.e., from left to right, level by level).

**Example Input/Output:**  
**Input:**
```text
            (3)
          /     \
         /       \
       (9)      (20)
                /  \
             (15)  (7)

Input: root = [3,9,20,null,null,15,7]
```

**Output:**
```text
Output: [[3],[9,20],[15,7]]
```

**Constraints:**
```text
The number of nodes in the tree is in the range [0, 2000].
-1000 <= Node.val <= 1000
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> res = new ArrayList<>();
        traversal(root, 0, res);
        return res;
    }

    public void traversal(TreeNode root, int lvl, List<List<Integer>> res) {
        if (root == null) return;
        if (res.size() <= lvl) {
            res.add(new ArrayList());
        }
        res.get(lvl).add(root.val);
        traversal(root.left, lvl + 1, res);
        traversal(root.right, lvl + 1, res);
    }
}
```
---

## 104. Maximum Depth of Binary Tree

**Task:**  
Given the root of a binary tree, return its maximum depth.

A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

**Example Input/Output:**  
**Input:**
```text
            (3)
          /     \
         /       \
       (9)      (20)
                /  \
             (15)  (7)

Input: root = [3,9,20,null,null,15,7]
```

**Output:**
```text
Output: 3
```

**Constraints:**
```text
The number of nodes in the tree is in the range [0, 10^4].
-100 <= Node.val <= 100
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public int maxDepth(TreeNode root) {
        if(root == null) return 0;
        return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
    }
}
```
---

## 111. Minimum Depth of Binary Tree

**Task:**  
Given a binary tree, find its minimum depth.

The minimum depth is the number of nodes along the shortest path from the root node down to the nearest leaf node.

Note: A leaf is a node with no children.

**Example Input/Output:**  
**Input:**
```text
            (3)
          /     \
         /       \
       (9)      (20)
                /  \
             (15)  (7)

Input: root = [3,9,20,null,null,15,7]
```

**Output:**
```text
Output: 2
```

**Constraints:**
```text
The number of nodes in the tree is in the range [0, 10^5].
-1000 <= Node.val <= 1000
```

**Solutions:**

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public int minDepth(TreeNode root) {
        if (root == null) return 0;
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);
        int depth = 1;
        while (!queue.isEmpty()) {
            int levelSize = queue.size();
            for (int i = 0; i < levelSize; i++) {
                TreeNode node = queue.poll();
                if (node.left == null && node.right == null) return depth;
                if (node.left != null) queue.offer(node.left);
                if (node.right != null) queue.offer(node.right);
            }
            depth++;
        }
        return depth;
    }
}
```

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
public class Solution {
    public int minDepth(TreeNode root) {
        if(root == null) return 0;
        int left = minDepth(root.left);
        int right = minDepth(root.right);
        if (left == 0 || right == 0)  {
            return left + right + 1;
        }
        return Math.min(left, right) + 1;
    }
}
```
---
