
---

# 📘 **Problem 1: Count Subarrays With Sum Equal to K**

## 📝 **Problem Statement**

Given an integer array `nums` and an integer `k`, return the **number of continuous subarrays** whose sum equals `k`.

### Example:

```
Input:
nums = [1, 1, 1], k = 2

Output:
2
```

---

# 🎯 **Why This Problem Matters**

This is the **core problem** of the *Prefix Sum + Hashmap* pattern — one of the most important patterns in DSA interviews (Amazon, Google, Meta, Microsoft).

It teaches you:

* prefix sums
* hashmap frequency counting
* subarray-sum logic
* O(n) optimization

---

# 💡 **Intuition / Explanation**

Let `prefix[i]` = sum of elements from index 0 to i.

A subarray `(i+1 .. j)` has sum = `k` if:

```
prefix[j] - prefix[i] = k
```

Rearranged:

```
prefix[i] = prefix[j] - k
```

So while iterating:

* Let `prefix` = current prefix sum.
* We need to count how many times `prefix - k` has occurred before.
* Use a hashmap to store frequencies of prefix sums.

### Important:

We must put:

```
mp[0] = 1
```

This counts subarrays starting from index 0.

---

# ✅ **C++ Solution (Efficient O(n) Approach)**

```cpp
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> mp;   // prefix sum -> frequency
        mp[0] = 1;                    // prefix sum 0 occurs once

        int prefix = 0;
        int count = 0;

        for (int num : nums) {
            prefix += num;

            // number of times prefix - k has appeared
            if (mp.count(prefix - k)) {
                count += mp[prefix - k];
            }

            // store current prefix sum
            mp[prefix]++;
        }

        return count;
    }
};
```

---

# ⏱ **Time Complexity**

```
O(n)
```

# 🧠 **Space Complexity**

```
O(n)
```

---

# 📌 **Summary**

This problem is the foundation of many advanced prefix-sum problems like:

* Subarrays Divisible by K
* Count Subarrays with Sum Zero
* Longest Subarray with Equal 0s and 1s


Here is a **clean, polished, ready-to-paste GitHub Markdown entry** for **Problem 2**.

# 📘 Problem 2 — Count Subarrays Divisible by K

## 📝 Problem Statement

Given an integer array `nums` and an integer `k`, return **the number of non-empty subarrays** whose sum is divisible by `k`.

A subarray is a contiguous part of the array.

---

## 🔍 Example

```txt
Input:
nums = [4, 5, 0, -2, -3, 1], k = 5

Output:
7
```

These 7 subarrays have sums divisible by 5.

---

## 🎯 Intuition

Let `prefix[i]` = sum of elements from index `0` to `i`.

A subarray `(i+1 .. j)` is divisible by `k` if:

```
(prefix[j] - prefix[i]) % k == 0
```

Which simplifies to:

# ⭐ prefix[j] % k == prefix[i] % k

So:

> If two prefix sums have the **same remainder** when divided by `k`,
> the subarray between them is divisible by `k`.

Therefore, we keep a **frequency map** of remainders.

* If remainder `r` has appeared `x` times before
* Then it contributes **x** valid subarrays when it appears again

---

## ⚠ Handling Negative Prefix Sums

If `prefix % k` becomes negative, fix it using:

```cpp
rem = (rem + k) % k;
```

This ensures remainder is always in `[0, k-1]`.

---

## ✅ C++ Solution (Prefix Sum + Remainder Frequency)

```cpp
class Solution {
public:
    int subarraysDivByK(vector<int>& nums, int k) {
        unordered_map<int, int> mp;
        mp[0] = 1;  // remainder 0 seen once (empty prefix)

        int prefix = 0;
        int count = 0;

        for (int num : nums) {
            prefix += num;

            int rem = prefix % k;
            if (rem < 0) rem += k;  // handle negative remainders

            if (mp.count(rem)) {
                count += mp[rem];
            }

            mp[rem]++;
        }

        return count;
    }
};
```

---

## ⏱ Time Complexity

```
O(n)
```

## 🧠 Space Complexity

```
O(k) average, O(n) worst-case
```

---

## 📌 Summary

* One of the most important problems of the **Prefix Sum + Hashmap** pattern
* Uses the idea that equal remainders → difference divisible by k
* Appears frequently in FAANG interviews

---
