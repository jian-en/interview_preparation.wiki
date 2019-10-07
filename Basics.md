## Swap
* a, b = b, a

## Char
* 26 letters, chr <=> ord
* '1'.isdigit(), 'aB'.isalpha(), islower, isupper

## String
* replace(old, new): return a copy
* index(c): raise ValueError if not found <=> find(c): return -1 if not found
* split(sep='.', max_split)
* Leading 0s: 
  - "{:010d}".format(1) -> "{:010d}".format(99999)
  - str.zfill(width) -> pads string on the left with zeros to fill width
* partition:
  - "jian.fu".partition('.') -> ('jian', '.', 'fu')
  - "jianfu".partition('.') -> ('jianfu', '', '')
* endswith, startswith
## Iterables
* zip(\*iterable) can zip multiple iterables
* itertools.zip_longest([1, 2], [1, 2, 3])
* itertools.chain([1,2,3],[4,5]) # => [1,2,3,4,5]
* all, any
* sum([True, False]) == 1
* import random; random.shuffle(a) # in-place
* random.randint(a, b) # [a, b]
* a, *b = [1, 2, 3, 4, 5] -> a = 1, b = [2,3,4,5]
### List
* "".join(list(reversed("fujian")))
* list.reverse()  # in-place reverse
* list[i:j] = list[i:j][::-1]
* \[\[0 for x in range(columns)] for y in range(rows)]
* Copy a list: list(orig), ls[:]
* IF-ELSE + list expressions
* **Costly:** del list[0], list.insert(0, item), list.pop(0), v in list
```python3
[a if cond else b for i in iterable]
```
### Tuple
* Concat: (1,2) + (1,)
* Transform from list to tuple: map(tuple, ls)

### Dict
* items(), keys(), values()
* get(k, default), setdefault(k, default)
* clear(), pop(k, default), popitem(), update

### Set
* A | B (A.union(B)), A |= B (A.update(B))
* & -> intersection, intersection_update
* \- -> difference, difference_update
* ^ -> symmetric_difference, symmetric_difference_update
* <= -> issubset
* \>= -> issuperset

## Math
* 5 / 2 == 2.5, 5//2 == 2
* +/- math.inf, sys.maxsize
* math.log10, math.log(base e), math.log2
* Prime factor: <= math.sqrt(num)
## Matrix
* Transpose a matrix
```python3
M = [[1,2,3],[4,5,6],[7,8,9]]
print(list(zip(*M))) # [(1, 4, 7), (2, 5, 8), (3, 6, 9)]
```
* Matrix traverse
```python3
directions = [(0, 1), (1, 0), (0, -1), (-1, 0)] # right - down - left - up
```
## Functions
* yield, yield from
* functools.reduce(lambda a,b : a if a > b else b,list)  <=> max(list)

## OOP
1. \_\_slots\_\_ VS \_\_dict\_\_, slots is used to reduce the memory consumption, HOWEVER, since python3.3, it is not impressive
2. Magic methods: \_\_cmp\_\_ not in Python3, use lt, gt, lte, gte instead
## Recursion
* Tail recursion: no need to keep the stack info for recursion is the last thing to do. **However**, python does not support tail-recursion optimization.

## Other
* encode info in the existing data structure: board[y][x] ^= 256 for letters