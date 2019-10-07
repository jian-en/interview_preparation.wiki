# Basic
1. Missing a character:
```python3
[w[:i] + w[i+1:] for i in range(len(w))]
```

# String Matching
1. Brute force: O(NM)
```python3
def search(pat, txt):
    M, N = len(pat), len(txt)
    for i in range(N-M+1):
        for j in range(M):
            if pat[j] != txt[i+j]: break
        if j == M: return i
    return N
```