# Data structure
## Namedtuple:
* Person = collections.namedtuple('Person', 'name age gender')

## Tree
```python3
class Node:
    def __init__(self, val):
        self.val = val
        self.left = self.right = None
```
* Tree Traversals
  - Pre-order: top-bottom
  - In-order: BST(ascending order)
  - Post-order: bottom-top
  - Level-order: bfs (two queue/deque)
* Recursive
```python3
def pre_order(node):
    if node is None: return
    **process(node.val)**
    pre_order(node.left)
    pre_order(node.right)

def in_order(node):
    if node is None: return
    in_order(node.left)
    **process(node)**
    in_order(node.right)

def post_order(node):
    if node is None: return
    post_order(node.left)
    post_order(node.right)
    **process(node)**
```
* Iterative
```python3
def pre_order(root):
    stack = [root]
    while stack:
        node = stack.pop()
        **process(node)**
        if node.right:
            stack.append(node.right)
        if node.left:
            stack.append(node.left)

def in_order(root):
    stack = []
    node = root
    while stack or node:
        while node:
            stack.append(node)
            node = node.left
        node = stack.pop()
        **process(node)**
        node = node.right

#Two Stack
def post_order(root):
    stack = [root]
    stack_second = []
    while stack:
        node = stack.pop()
        stack_second.append(node)
        if node.left:
            stack.append(node.left)
        if node.right:
            stack.append(node.right)

    while stack_second:
        node = stack_second.pop()
        **process(node)**

#One Stack
def post_order(root):
    stack = []
    node = root
    while stack or node:
        if node:
            stack.append(node)
            node = node.left
        else:
            tmp = stack[-1].right
            if tmp:
                node = tmp
            else:
                tmp = stack.pop()
                process(tmp)
                while stack and tmp is stack[-1].right:
                    tmp = stack.pop()
                    process(tmp)  
```
* Morris Traversal

![Morris](https://github.com/jian-en/interview_preparation/blob/master/morris.jpg)

```python3
def morris_traversal(root):
    cur = root
    while cur:
        if cur.left is None:
            process(cur)
            cur = cur.right
        else:
            #Find the inorder predecessor of current
            pre = cur.left
            while pre.right is not None and pre.right != cur:
                pre = pre.right
            if pre.right is None:
                pre.right = cur
            else:
                pre.right = None
                process(cur)
            cur = cur.left
```
![Complexity](https://github.com/jian-en/interview_preparation/blob/master/morris-complexity.jpg)

## Binary Search Tree

* Search for a node
* Update a node (insert a node)
* Iterate the tree (inorder traversal)
* Max / Min
* Floor / Ceiling
* Size / Rank
* DeleteMin -> Hibbard Delete



## Segment Tree
![segmentTree](https://github.com/jian-en/interview_preparation/blob/master/segtree.png)

## Heap:
* heapq, API:
   - heapq.heapify(ls) -> O(N)
   - heapq.heappush(ls, item) -> O(logN)
   - heapq.heappop(ls) -> O(logn)
   - heapq.heapreplace(ls, item) => pop + push -> O(logN)
   - heapq.nlargest(n, ls), heapq.nsmallest(n, ls) -> O(N * logn)
   - heapq.merge(\*data)
* PriorityQueue
```python3
from queue import PriorityQueue

q = PriorityQueue()

q.put((2, 'code'))
q.put((1, 'eat'))
q.put((3, 'sleep'))
print(q.qsize())
while not q.empty():
    next_item = q.get()
    print(next_item)

# Result:
#   3
#   (1, 'eat')
#   (2, 'code')
#   (3, 'sleep')
```
## Trie
![trie](https://github.com/jian-en/interview_preparation/blob/master/trie.png)

```python3
class Node:

    def __init__(self):
        self.letters = dict()
        self.is_word = False # store other useful info here, eg: word = ""

class Trie:

    def __init__(self):
        self.root = Node()

    def insert_word(self, word):
        node = self.root
        for c in word:
            if c not in node.letters:
                node.letters[c] = Node()
            node = node.letters[c]
        node.is_word = True

    def search_word(self, word):
        node = self.root
        for c in word:
            if c not in node.letters:
                return False
            node = node.letters[c]
        return node.is_word

    def _delete(self, node, word, index):
        if node.is_word and node.letters:
            node.is_word = False
            return node
        elif node.is_word and not node.letters:
            return None
        else:
            val = self._delete(node.letters[word[index]], word, index + 1)
            if val is None:
                del node.letters[word[index]]
                if not node.letters:
                    return None
            return node

    def delete_word(self, word):
        if self.search_word(word):
            self._delete(self.root, word, 0)
```

## Union Find
### Quick Find
```python3
class UF:
    def __init__(self, N):
        self.nodes = list(range(N))
    def root(self, i):  # find
        return self.nodes[i]
    def connected(self, i, j):
        return self.root(i) == self.root(j)
    def union(self, i, j): # union too expensive, trees are flat but expensive to keep
        iid = self.nodes[i]
        jid = self.nodes[j]
        for index in range(N):
            if self.nodes[index] == jid:
                self.nodes[index] = iid
```
## Quick Union
```python3
class UF:
    ...
    def root(self, i): # find: if tree is tall, too expensive
        while self.nodes[i] != i:
            i = self.nodes[i]
        return i 
    ...  
    def union(self, i, j): # trees get tall
        iid = self.root(i)
        jid = self.root(j)
        self.nodes[iid] = jid
```
## Imp: Weighted Quick Union
```python3
class UF:
    def __init__(self, N):
        ...
        self.size = [1] * N
    def root(self, i): pass # as above
    def connected(self, i, j): pass
    def union(self, i, j): # depth of any node is at most lgN
        iid = self.root(i)
        jid = self.root(j)
        if self.size[iid] > self.size[jid]:
            self.nodes[jid] = iid
            self.size[iid] += self.size[jid]
        else:
            self.nodes[iid] = jid
            self.size[jid] += self.size[iid]
```
## Imp: Path compression
```python3
class UF:
    ...
    def root(self, i):
        while self.nodes[i] != i:
            self.nodes[i] = self.nodes[self.nodes[i]] # half the root
            i = self.nodes[i]
        return i
    ...
```


## Graph
### Adjacency List
1. Space Complexity: O(E + V)
```python3
from collections import defaultdict
graph = defaultdict(list) # set
if connected(i, j):
    # undirected -> symmetric
    graph[i].append(j)
    graph[j].append(i)

if path(i, j):
    graph[i].append(j)
```
### Adjacency Matrix
```python3
adj_matrix = [[0] * size for _ in range(size)]
```
* Cons: sparse matrix?!, seldom used

### Weighted undirected graph
```python3
edges = [(v, w, weight)]
graph = defaultdict(list) # graph = defaultdict(dict)
for v, w, weight in edges:
    graph[v].append((w, weight)) # graph[v][w] = weight
    graph[w].append((v, weight)) # graph[w][v] = weight
```
```python3
class Edge:
    def __init__(self, v, w, weight):
        self.v = v
        self.w = w
        self.weight = weight

    def __lt__(self, edge):
        return self.weight < edge.weight

    def __gt__(self, edge):
        return self.weight > edge.weight

    def __lte__(self, edge):
        return self.weight <= edge.weight

    def __gte__(self, edge):
        return self.weight >= edge.weight

    def __str__(self):
        return "{} -> {}".format(self.v, self.w)

    def __repr__(self):
        return str(self)

    def either(self):
        return self.v

    def other(self, vertice):
        return self.v if vertice == self.w else self.w

class Graph:
    def __init__(self, edges):
        self.graph = defaultdict(set)
        for edge in edges:
            v = edge.either()
            w = edge.other(v)
            self.graph[v].add(edge)
            self.graph[w].add(edge)

    def V(self):
        return len(self.graph)

    def adj(self, vertice):
        return self.graph[vertice]
```

## Deque

## Stack
* Two stacks technique (the other stack records more information, eg: minStack, maxStack)
### Monotone Stack
* Complexity: O(n), only stack-in and stack-out at most once
```python3
# existing sequence
stack = []
# Add index rather than the value
while i < len(sequence):
    while stack and v > sequence[stack[-1]]: # Non-increasing stack
    # while stack and v < sequence[stack[-1]]: # Non-decreasing stack
        j = stack.pop()
        process_logic(j)
    else:
        stack.append(i)
        i += 1
```

## Counter
* Init: list, string, dict, params
* API:
  - update: Like dict.update() but add counts instead of replacing them.
  - elements: Iterator over elements repeating each as many times as its count.
  - most_common: List the n most common elements and their counts from the most common to the least.  If n is None, then list all element counts.
  - Like dict: can access the value with c\[key\]
  - Arithmetic: +, -, &(min), |(max)