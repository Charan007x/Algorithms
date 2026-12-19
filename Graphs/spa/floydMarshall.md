# Floyd-Warshall Algorithm

HandTyped by Sai Charan Gottipalli

All-pairs shortest paths. Nodes are `0` to `n - 1`. `dist[i][j]` is the shortest distance from `i` to `j`. Unreached pairs stay `inf`. The value `10000000` is used so two distances can be added without overflowing `int`.

## Template: All-Pairs Shortest Path

```java
int[][] dist = new int[n][n]; // nodes are 0 to n - 1
int inf = 10000000;
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        dist[i][j] = inf;
    }
    dist[i][i] = 0;
}

for (int i = 0; i < edges.length; i++) {
    int u = edges[i][0];
    int v = edges[i][1];
    int w = edges[i][2];
    dist[u][v] = w;
    dist[v][u] = w; // only for an undirected graph
}

for (int k = 0; k < n; k++) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (dist[i][k] != inf && dist[k][j] != inf) {
                dist[i][j] = Math.min(dist[i][j], dist[i][k] + dist[k][j]);
            }
        }
    }
}
```

`k` is the intermediate node. A path from `i` to `j` is improved when going through `k` is shorter than the current `dist[i][j]`.

Works for both a directed and an undirected graph, including negative edge weights when there is no negative cycle. A negative cycle makes some `dist[i][i]` negative.

- Time: `O(n^3)`
- Space: `O(n^2)`

Practice question: [LeetCode 1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/).
