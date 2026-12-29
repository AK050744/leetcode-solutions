# Q3. Repeated String Match

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

You are given two strings `a` and `b`​​​​​​​ consisting of lowercase English letters​​​​​​​.

Return the **minimum** number of times you should repeat string `a` so that string `b` is a **substring** of it. If it is **impossible** for `b`​​​​​​ to be a substring of `a` after repeating it, return -1.

**Note:** string `"abc"` repeated 0 times is `""`, repeated 1 time is `"abc"` and repeated 2 times is `"abcabc"`.

A **subarray** is a contiguous sequence of elements within an array.

 

Original
Python3
**Example 1:**

```
Input: a = "abcd", b = "cdabcdab"
Output: 3
Explanation: We return 3 because by repeating a three times "abcdabcdabcd", b is a substring of it.

```

**Example 2:**

```
Input: a = "a", b = "aa"
Output: 2

```

 

**Constraints:**

- 1 <= a.length, b.length <= 104
- a and b consist of lowercase English letters.

## Solution

**Language:** Python  
**Runtime:** 1 ms (beats 50.72%)  
**Memory:** 19.1 MB (beats 70.59%)  
**Submitted:** 2026-12-29T11:13:54.439Z  

```py
class Solution:
    def repeatedStringMatch(self, a: str, b: str) -> int:
        t = math.ceil(len(b)/len(a))
        if b in (a*t):
            return t
        if b in (a*(t+1)):
            return t+1
        return -1
```

---

[View on LeetCode](https://leetcode.com/problems/repeated-string-match/)