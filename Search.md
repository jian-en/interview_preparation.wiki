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


## Backtracking
* Recursion on every possible solutions
* Use memo to prune the branches