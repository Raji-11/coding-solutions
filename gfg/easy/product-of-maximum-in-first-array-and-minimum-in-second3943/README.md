# Max and Min Product from 2 Arrays

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given two arrays of arr1 and arr2, the task is to calculate the product of the maximum element of the first array arr1, and minimum element of the second array arr2.

 **Examples :** 

```
Input : arr1[] = [5, 7, 9, 3, 6, 2], arr2[] = [1, 2, 6, 1, 9]
Output : 9
Explanation: The max in arr1 is 9. The min element in arr2 is 1. The product is 9*1 = 9.

``` ```
Input : arr1[] = [0, 0, 0, 0], arr2[] = [1, 1, 2]
Output : 0

```

## Solution

**Language:** Java  
**Runtime:** 0.99 s  
**Memory:** N/A  
**Submitted:** 2026-12-31T04:54:51.784Z  

```java

class Solution {

    public long minMaxProduct(int[] arr1, int[] arr2) {
        // code here
        Arrays.sort(arr1);
        Arrays.sort(arr2);

        return arr1[arr1.length-1]* arr2[0];
    }
}
```

---

[View on GeeksforGeeks](https://practice.geeksforgeeks.org/problems/product-of-maximum-in-first-array-and-minimum-in-second3943/1)