# Divide and Conquer
## MergeSort
```python3
def merge(a, aux, lo, mid, hi):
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


def sort(a, aux, lo, hi):
    if hi <= lo:
        return
    mid = lo + (hi - lo) // 2
    sort(a, aux, lo, mid)
    sort(a, aux, mid+1, hi)
    merge(a, aux, lo, mid, hi)
```

## Greedy
Greedy choice property: 
* A global (overall) optimal solution can be reached by choosing the optimal choice at each step.
* Optimal substructure: A problem has an optimal substructure if an optimal solution to the entire problem contains the optimal solutions to the sub-problems.
* Combined with Priority Queue
* Counter example:
![greedyalg](https://github.com/jian-en/interview_preparation/blob/master/greedyalg.png)