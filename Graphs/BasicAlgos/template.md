# Graph Traversal

HandTyped by Sai Charan Gottipalli

These templates walk an adjacency list. `n` is the maximum node value. Nodes are treated as 0-based up to `n`.

## Template 1: DFS

Visit every component. Skip the outer loop when only one source matters.

```java
List<Integer> list = new ArrayList<>();
int[] vis = new int[n + 1];
for (int i = 0; i <= n; i++) { // covers disconnected components
    if (vis[i] == 0) {
        dfs(adj, i, vis, list);
    }
}
```

```java
public static void dfs(List<List<Integer>> adj, int node, int[] vis, List<Integer> list) {
    if (vis[node] == 1) return;
    vis[node] = 1;
    list.add(node);
    for (int i : adj.get(node)) {
        if (vis[i] == 0) {
            dfs(adj, i, vis, list);
        }
    }
}
```

- Time: `O(V + E)`
- Space: `O(V)` for `vis`, plus the recursion stack

## Template 2: BFS

Level-order traversal from one source. The inner loop runs `sz` times so each pass is one level.

```java
List<Integer> list = new ArrayList<>();
Queue<Integer> q = new LinkedList<>();
int[] vis = new int[n + 1];
bfs(adj, node, vis, q, list);
```

```java
public static void bfs(List<List<Integer>> adj, int node, int[] vis, Queue<Integer> q, List<Integer> list) {
    q.add(node);
    vis[node] = 1;
    while (q.size() > 0) {
        int sz = q.size(); // preserve the level size
        for (int j = 0; j < sz; j++) {
            int temp = q.poll();
            list.add(temp);
            for (int i : adj.get(temp)) { // visit its unvisited neighbors
                if (vis[i] == 0) {
                    q.add(i);
                    vis[i] = 1; // mark as visited when enqueued
                }
            }
        }
    }
}
```

- Time: `O(V + E)`
- Space: `O(V)` for `vis` and the queue

## Template 3: Multi-Source BFS

Add every source to the queue and mark it visited, then run the usual BFS.

```java
Queue<Integer> q = new LinkedList<>();
int[] vis = new int[n + 1];
for (int src : sources) {
    q.add(src);
    vis[src] = 1;
}
while (q.size() > 0) {
    int sz = q.size();
    for (int j = 0; j < sz; j++) {
        int temp = q.poll();
        for (int i : adj.get(temp)) {
            if (vis[i] == 0) {
                q.add(i);
                vis[i] = 1;
            }
        }
    }
}
```

- Time: `O(V + E)`
- Space: `O(V)`
