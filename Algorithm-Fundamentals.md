# Divide and Conquer
## MergeSort
```python3
def merge(a, lo, mid, hi):
    i, j = lo, mid + 1
    aux = list(a)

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
    a = aux


def sort(a, lo, hi):
    if hi <= lo:
        return
    mid = lo + (hi - lo) // 2
    sort(a, lo, mid)
    sort(a, mid+1, hi)
    merge(a, lo, mid, hi)
```