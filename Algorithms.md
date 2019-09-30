# Bit Manipulation
* num &(num-1) == 0  <=> num is power of 2
* num ^= 1 <=> flip between 0 and 1
* 0, 1 -> 2, 3 | 00, 01 -> 10, 11 => use bits to encode more information
* Use mask to represent states

# Search
* Linear search | randomly VS sorted
* Binary Search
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
# Two Pointer
```python3
i, j = 0, 0
while i < len(s1) and j < len(s2):
  # move i, j accordingly
  # if there is while statement, check the boundary
  pass
  
def longest_common_prefix(a, b):
  i = 0
  while i < len(a) and i < len(b) and a[i] == b[i]:
    i += 1
    return i
```
## Same direction
start, end = 0, 0 + Hashmap | find substring that satisfies some restrictions

## Slow and fast pointers
```python3
def findMiddle(head):
    fast_ptr = slow_ptr = head
        
    while fast_ptr and fast_ptr.next: 
       prev_ptr = slow_ptr
       slow_ptr = slow_ptr.next
       fast_ptr = fast_ptr.next.next
       return slow_ptr
```
Linked list to detect the entry to a cycle
L1 + L2 + L3 + L2 = 2 * (L1 + L2)
L3 = L1
- Revert fast pointer to the start


## Sorting
### QuickSort
1. Basic
```python3
import random

def partition(ls, lo, hi):
    pivot = ls[lo]
    i, j = lo + 1, hi
    while True:
        while i < hi and ls[i] < pivot:
            i += 1
        while j > lo and ls[j] > pivot:
            j -= 1
        if i >= j: break
        ls[i], ls[j] = ls[j], ls[i]
        i += 1
        j -= 1
    ls[lo], ls[j] = ls[j], ls[lo]
    return j

def _quick_sort(ls, lo, hi):
    if lo >= hi:
        return
    else:
        k = partition(ls, lo, hi)
        _quick_sort(ls, lo, k - 1)
        _quick_sort(ls, k+1, hi)

def quick_sort(ls):
    random.shuffle(ls)
    _quick_sort(ls, 0, len(ls) - 1)
```
2. Complexity: balanced <> unbalanced
   - Best case: NlgN
   - Worst case(already sorted, why shuffle): 1/2 N^2
   - Average case: 2N lnN ~ (probability) 1.39 NlgN

3. Improvements:
   - Cutoff to Insertion Sort: M = 5 ~ 15 to avoid "recursion" overhead
   - Sample median (median of three) as the pivot
   - So many duplicates: 3-way quick sort, entropy optimal
      - stop on equal: NlgN
      - not stop on equal: 1/2 N^2
```python3
def three_way_quick(ls, lo, hi):
    if hi <= lo: return
    pivot = ls[lo]
    lt, i, gt = lo, lo + 1, hi
    while i <= gt:
        if ls[i] < pivot:
            
            ls[lt], ls[i] = ls[i], ls[lt]
            i += 1
            lt += 1
        elif ls[i] > pivot:
            ls[i], ls[gt] = ls[gt], ls[i]
            gt -= 1
        else:
            i += 1
     three_way_quick(ls, lo, lt - 1)
     three_way_quick(ls, gt + 1, hi)
```

4. Application: quick-select
```python3
import random
def select(a, k):
    random.shuffle(a)
    lo, hi = 0, len(a) - 1
    while hi > lo:
        j = partition(a, lo, hi)
        if j == k:
            return a[k]
        elif j > k:
            hi = j - 1
        else: # j < k
            lo = j + 1
    return a[k]
```

### Topological sort
#### DFS

Reverse post order
```python3
stack = []

visited = [False] * size
def dfs(node, graph):
    visited[node] = True
    for nei in graph[node]:
        if not visited[nei]:
            dfs(nei, graph)
    stack.append(node)
for node in range(size):
    if not visited[node]:
        dfs(node, graph)
res = stack[::-1]
```
### BFS
loop from those with in-degree 0
* deque
* defaultdict

Cycle-detection: 

A digraph has a topological order **iff** no directed cycle.

if the topo sequence num is not equal to the total, there is a cycle

## Breadth First Search
- Shortest path, Six-degree
```python3
from collections import deque
def bfs(graph, source):
    visited = [False] * size
    edge_to = [None] * size
    distance_to = [None] * size
    queue = deque([source])
    visited[source] = True
    edge_to[source] = source
    distance_to[source] = 0
    while queue:
        ele = queue.popleft()
        for nei in graph[ele]:
            if not visited[nei]:
                queue.append(nei)
                visited[nei] = True
                edge_to[nei] = ele
                distance_to[nei] = distance_to[ele] + 1

```
## Depth First Search
* Connected Component Problem
  - Mark vertices as visited
  - Recursively visite all unmarked adjacent vertices
* Add cache
* Detect a cycle on DAG: unvisited, visited, finished
### Iterative - stack
```python3
seen = [False] * num_of_elements
for i in range(num_of_elements):
    if not seen[i]:
        stack = [i]
        seen[i] = True
        while stack:
            item = stack.pop()
            process(item)
            for nei in neighbors:
                if not seen[nei]:
                    seen[nei] = True
                    stack.append(nei)
```
### Recursive
```python3
def dfs(graph, node):
    visited[node] = True
    for nei in graph[node]:
        if not visited[node]:
            dfs(graph, nei)
            edge_to[nei] = node
edge_to = [None] * size
visited = [False] * size
dfs(graph, first_node)
```

## Backtracking
* Recursion on every possible solutions
* Use memo to prune the branches

## Greedy Algorithm

Greedy choice property: 
* A global (overall) optimal solution can be reached by choosing the optimal choice at each step.
* Optimal substructure: A problem has an optimal substructure if an optimal solution to the entire problem contains the optimal solutions to the sub-problems.
* Counter example:
![greedyalg](https://github.com/jian-en/interview_preparation/blob/master/greedyalg.png)

### Minimum Spanning Tree
#### Properties
* MST has V - 1 edges
* The min edge across the ""cut"" is in the MST
![](https://github.com/jian-en/interview_preparation/blob/master/MST.png)
#### Kruskal
* Use both UF and PQ
* Time: E * logE, Space: E
![](https://github.com/jian-en/interview_preparation/blob/master/Kruskal.png)
```python3
def kruskal(data, N):
    heap = []
    res = []
    # E*logE
    for edge in data:
        heapq.heappush(heap, Edge(*edge))
    uf = UF(N)
    while len(heap) > 0 and len(res) < N - 1: # Properties
        edge = heapq.heappop(heap)
        v = edge.either()
        w = edge.other(v)
        if not uf.connected(v, w):
            uf.union(v, w)
            res.append(edge)
    return res
```
#### Prim
* Slowly grow a vertice
* Priority Queue + marked
##### Lazy
* Time: E * logE, Space: E
![](https://github.com/jian-en/interview_preparation/blob/master/LazyPrim.png)
```python3
def visit(graph, heap, marked, i):
    marked[i] = True
    for edge in graph.adj(i):
        j = edge.other(i)
        if not marked[j]:
            heapq.heappush(heap, edge)


def lazy_prim(data):
    edges = [Edge(*edge) for edge in data]
    graph = Graph(edges)

    heap = []
    res = []
    marked = [False] * graph.V()
    visit(graph, heap, marked, 0)
    while heap and len(res) < graph.V() - 1:
        edge = heapq.heappop(heap)
        v = edge.either()
        w = edge.other(v)
        if marked[v] and marked[w]: continue
        if not marked[v]: visit(graph, heap, marked, v)
        if not marked[w]: visit(graph, heap, marked, w)
        res.append(edge)
    return res
```
##### Eager



## Dynamic Programming
* Define the transition formula
* Break it into two problems: forward traverse and backward traverse
* Top-bottom approach + memorization -> Recursive
* Bottom-top approach + result set -> Iterative