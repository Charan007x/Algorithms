# Disjoint Set Union

HandTyped by Sai Charan Gottipalli

DSU keeps nodes in groups. `find` returns the representative of a node's group. `union` merges two groups. Nodes are `1` to `n`.

## Template 1: Path Compression

Each node starts as its own parent. `find` flattens the path so later lookups are faster.

```java
int[] parent = new int[n + 1];
for (int i = 1; i <= n; i++) {
    parent[i] = i;
}
```

```java
int find(int x) {
    if (parent[x] == x) return x;
    return parent[x] = find(parent[x]);
}

void union(int x, int y) {
    int pa = find(x);
    int pb = find(y);
    if (pa != pb) parent[pb] = pa;
}
```

- Find and union: amortized `O(log n)` with path compression alone
- Space: `O(n)`

## Template 2: Union by Size

Attach the smaller group under the larger one. Combined with path compression, this is the usual DSU.

```java
int[] parent = new int[n + 1];
int[] size = new int[n + 1];
for (int i = 1; i <= n; i++) {
    parent[i] = i;
    size[i] = 1;
}
```

```java
int find(int x) {
    if (parent[x] == x) return x;
    return parent[x] = find(parent[x]);
}

void union(int x, int y) {
    int pa = find(x);
    int pb = find(y);
    if (pa == pb) return;
    if (size[pa] < size[pb]) {
        parent[pa] = pb;
        size[pb] += size[pa];
    } else {
        parent[pb] = pa;
        size[pa] += size[pb];
    }
}
```

`size[find(x)]` is the number of nodes in the group of `x`.

- Find and union: amortized `O(α(n))`, effectively constant
- Space: `O(n)`

## Connected Components

After all unions, group nodes by their representative.

```java
HashMap<Integer, List<Integer>> map = new HashMap<>();
for (int i = 1; i <= n; i++) {
    int root = find(i);
    if (!map.containsKey(root)) map.put(root, new ArrayList<>());
    map.get(root).add(i);
}
```
