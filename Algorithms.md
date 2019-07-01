# Bit Manipulation
* num &(num-1) == 0  <=> num is power of 2
* num ^= 1 <=> flip between 0 and 1
* 0, 1 -> 2, 3 | 00, 01 -> 10, 11 => use bits to encode more information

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


## Sorting
### QuickSort

### Topological sort
#### DFS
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
Cycle-detection: if the topo sequence num is not equal to the total, there is a cycle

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


## Dynamic Programming
* Define the transition formula
* Break it into two problems: forward traverse and backward traverse
* Top-bottom approach + memorization -> Recursive
* Bottom-top approach + result set -> Iterative