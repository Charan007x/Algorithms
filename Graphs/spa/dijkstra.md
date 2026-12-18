# Dijkstra's Algorithm

HandTyped by Sai Charan Gottipalli

Shortest paths from `src` when every edge weight is non-negative. Nodes are `0` to `V - 1`. Each neighbor in `adj` is stored as `{node, weight}`. `dist[node]` is the best distance from `src`. Unreached nodes stay `Integer.MAX_VALUE`.

## Template: Min-Heap Dijkstra

```java
public static int[] dijkstra(int V, List<List<int[]>> adj, int src) {
    int[] dist = new int[V]; // nodes are 0 to V - 1
    Arrays.fill(dist, Integer.MAX_VALUE);
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    dist[src] = 0;
    pq.add(new int[]{0, src});

    while (pq.size() > 0) {
        int[] curr = pq.poll();
        int d = curr[0];
        int node = curr[1];
        if (d > dist[node]) continue; // skip outdated heap entries
        for (int[] edge : adj.get(node)) {
            int nei = edge[0];
            int wt = edge[1];
            if (d + wt < dist[nei]) {
                dist[nei] = d + wt;
                pq.add(new int[]{dist[nei], nei});
            }
        }
    }
    return dist;
}
```

The heap stores `{distance, node}`. A node can be pushed more than once, so an entry is ignored when a shorter distance was already found.

Works for both a directed and an undirected graph, as long as no edge weight is negative.

- Time: `O((V + E) log V)`
- Space: `O(V + E)`

Practice question: [LeetCode 743](https://leetcode.com/problems/network-delay-time/).
