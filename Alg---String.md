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
2. Rabin-Karp 字符串哈希
```python3
PRIME = 1e9 + 7
BASE = 256


class R:

    def __init__(self):
        self.hash = 0
        self.true_str = ""

    def append(self, c):
        self.hash = (self.hash * BASE + ord(c)) % PRIME
        self.true_str += c

    def skip(self):
        x = len(self.true_str)
        c = self.true_str[0]
        self.hash = ((self.hash % PRIME) -
                     ord(c) * (BASE ** (x - 1) % PRIME)) % PRIME
        self.true_str = self.true_str[1:]

    def __eq__(self, obj):
        if self.hash != obj.hash:
            return False
        if self.true_str == obj.true_str:
            return True
        return False


def rabin_karp(pat, txt):
    rp = R()
    for c in pat:
        rp.append(c)

    rt = R()
    for c in txt[:len(pat)]:
        rt.append(c)

    if rp == rt:
        return True

    for i in range(len(pat), len(txt)):
        rt.skip()
        rt.append(txt[i])
        if rp == rt:
            return True
    return False
```

# Trie
![trie](https://github.com/jian-en/interview_preparation/blob/master/trie.png)

```python3
class Node:

    def __init__(self):
        self.letters = dict() # only allocate an array with 26 if it is all small-letters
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

# Deterministic Finite Automata
"a"， "ab"， "aac" are valid strings

![](https://oi-wiki.org/string/images/automaton1.png)

# KMP



