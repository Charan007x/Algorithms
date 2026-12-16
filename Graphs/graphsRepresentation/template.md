# Graph Representation

HandTyped by Sai Charan Gottipalli

A graph can be stored in two common ways: an adjacency matrix or an adjacency list.

## Template 1: Adjacency Matrix

`a[i][j]` means there is an edge in the direction `i -> j`.

`n` is the maximum node value. Nodes are treated as 0-based up to `n`.

```java
int[][] adj = new int[n + 1][n + 1];
for (int i = 0; i < edges.length; i++) {
    int u = edges[i][0];
    int v = edges[i][1];
    adj[u][v] = 1;
    adj[v][u] = 1; // only for an undirected graph
}
```

For a weighted edge, store the weight instead of `1`:

```java
int w = edges[i][2];
adj[u][v] = w;
adj[v][u] = w; // only for an undirected graph
```

- Build time: `O(E)`
- Edge check: `O(1)`
- Space: `O(V^2)`

## Template 2: Adjacency List (Unweighted)

Use nested `ArrayList`s. Works for both directed and undirected graphs.

`n` is the maximum node value.

```java
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i <= n; i++) {
    adj.add(new ArrayList<>());
}
for (int i = 0; i < edges.length; i++) {
    int u = edges[i][0];
    int v = edges[i][1];
    adj.get(u).add(v);
    adj.get(v).add(u); // only for an undirected graph
}
```

- Build time: `O(V + E)`
- Space: `O(V + E)`

## Template 3: Adjacency List (Weighted)

Each neighbor is stored as `{node, weight}`.

```java
List<List<int[]>> adj = new ArrayList<>();
for (int i = 0; i <= n; i++) {
    adj.add(new ArrayList<>());
}
for (int i = 0; i < edges.length; i++) {
    int u = edges[i][0];
    int v = edges[i][1];
    int w = edges[i][2];
    adj.get(u).add(new int[]{v, w});
    adj.get(v).add(new int[]{u, w}); // only for an undirected graph
}
```

- Build time: `O(V + E)`
- Space: `O(V + E)`
