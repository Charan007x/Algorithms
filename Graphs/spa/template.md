# Shortest Path in an Unweighted Graph

HandTyped by Sai Charan Gottipalli

BFS gives the shortest path when every edge has the same weight. `n` is the maximum node value. `vis[node]` stores the distance from `src`. Unreached nodes stay `-1`.

## Template: BFS Distance

```java
int[] vis = new int[n + 1];
Arrays.fill(vis, -1);

Queue<Integer> q = new LinkedList<>();
vis[src] = 0;
q.add(src);

while (q.size() > 0) {
    int temp = q.poll();
    for (int node : adj.get(temp)) {
        if (vis[node] == -1) {
            vis[node] = vis[temp] + 1;
            q.add(node);
        }
    }
}
```

After the loop, `vis[node]` is the number of edges on the shortest path from `src` to `node`.

Works for both Directed and Un-Directed Graph

- Time: `O(V + E)`
- Space: `O(V)`

Practice question: [LeetCode 1971](https://leetcode.com/problems/find-if-path-exists-in-graph/).
