# Model of Computation
1. RAM Model: Array, List, HashTable
2. Pointer Model: LinkedList

# Binary Search
```python3
# Search
import bisect
bisect.bisect([1,2,3,3,4], 3) # bisect_right, return 4
bisect.bisect_left([1,2,3,3,4], 3) # return 2
```
```python3
def binary_search(nums, target):
    lo = 0
    hi = len(nums) - 1
    while lo + 1 < hi: # Stop when lo + 1 == hi
        mid = lo + (hi - lo) // 2  # Avoid overflow
        if nums[mid] > target:
            hi = mid  # Invariant: nums[hi] > target => the rightest
        else:
            lo = mid   
            
    if nums[lo] == target:
        return lo
    if nums[hi] == target:
        return hi
    return -1
```

# Divide and Conquer
## MergeSort
```python3
def merge(a, aux, lo, mid, hi): # O(n)
    i, j = lo, mid + 1
    for k in range(lo, hi+1):
        aux[k] = a[k]

    for k in range(lo, hi+1):
        if i > mid:
            a[k] = aux[j]
            j += 1
        elif j > hi:
            a[k] = aux[i]
            i += 1
        elif aux[j] < aux[i]:
            a[k] = aux[j]
            j += 1
        else:
            a[k] = aux[i]
            i += 1


def sort(a, aux, lo, hi): # O(logn)
    if hi <= lo:
        return
    mid = lo + (hi - lo) // 2
    sort(a, aux, lo, mid)
    sort(a, aux, mid+1, hi)
    merge(a, aux, lo, mid, hi)
```

# Greedy
Greedy choice property: 
* A global (overall) optimal solution can be reached by choosing the optimal choice at each step.
* Optimal substructure: A problem has an optimal substructure if an optimal solution to the entire problem contains the optimal solutions to the sub-problems.
* Combined with Priority Queue
* Counter example:
![greedyalg](https://github.com/jian-en/interview_preparation/blob/master/greedyalg.png)

# Prefix sum
```python3
A = [1, 2, 3, 2, 1, 2, 3]
prefix_sum = [0]
for i in range(len(A)):
    prefix_sum.append(A[i] + prefix_sum[-1])
# [i, j] -> prefix_sum[j+1] - prefix_sum[i]
```