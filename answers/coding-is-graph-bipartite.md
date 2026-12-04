# Is Graph Bipartite — answer outline

**Prompt:** Undirected graph as adjacency lists `graph[u]`. Partition vertices into two independent sets so **every edge crosses** the cut (equivalently: **2-color** the graph). Return whether that is possible. The graph may be **disconnected**; no self-loops / parallel edges in the usual statement. (LeetCode 785)

This is the **two-color / odd-cycle** cousin of [coding-graph-valid-tree.md](coding-graph-valid-tree.md) (acyclic + connected) and [coding-course-schedule.md](coding-course-schedule.md) (directed cycle). Not “count components” ([coding-connected-components.md](coding-connected-components.md)). Wikipedia: a graph is bipartite iff it has **no odd cycle**; equivalently chromatic number ≤ 2.

## Probes

- Bipartite ⇔ 2-colorable ⇔ no odd cycle (triangle is the usual fail).
- **Every component** must be 2-colored — starting only at node `0` misses a bad island.
- Isolated nodes and even cycles are fine; trees are bipartite.
- BFS vs DFS: both O(V+E); BFS makes the “opposite color on the next layer” speech easy.
- Compare **colors of already-visited neighbors**, not only unvisited ones.

## Strong answer skeleton — BFS coloring

1. **Clarify:** undirected; nodes `0…n-1`; disconnected OK; empty neighbor lists OK.
2. `color[n]` = uncolored sentinel (`-1`). Colors `{0, 1}`.
3. For each `start` still uncolored: set `color[start] = 0`, BFS. For neighbor `v`:
   - uncolored → `color[v] = 1 - color[u]`, enqueue;
   - same color as `u` → **odd cycle** → false.
4. If every component paints cleanly, true.
5. **Complexity:** O(V+E) time, O(V) space (color + queue).

DFS twin: recurse with the opposite color; conflict on a same-color back edge. Interviewers accept either; say “2-color each component.”

## Sketch (BFS)

```
def isBipartite(graph):
  n = len(graph)
  color = [-1] * n
  for s in range(n):
    if color[s] != -1: continue
    color[s] = 0
    q = deque([s])
    while q:
      u = q.popleft()
      for v in graph[u]:
        if color[v] == -1:
          color[v] = 1 - color[u]
          q.append(v)
        elif color[v] == color[u]:
          return False
  return True
```

`[[1,3],[0,2],[1,3],[0,2]]` → true (even cycle). `[[1,2,3],[0,2],[0,1,3],[0,2]]` → false (odd cycle). `[[],[]]` → true (no edges).

## Mock narration (30 sec)

> “A graph is bipartite if I can 2-color it. I’ll BFS from every uncolored node, painting neighbors the opposite color. If I ever see an edge between two vertices of the same color, that’s an odd cycle and I return false.”

## Common mistakes

- Coloring only the component of node `0`.
- Using `0` as both “uncolored” and a real color.
- Skipping already-colored neighbors (misses the conflict).
- Treating the graph as directed (Course Schedule instincts).
- Claiming UF alone 2-colors — UF finds components, not odd cycles, without extra parity tricks.

## Follow-ups

- **Possible Bipartition (886):** same paint; edges mean “must differ.”
- **Odd-cycle witness:** return the BFS parent path that closed.
- **Graph Valid Tree:** [coding-graph-valid-tree.md](coding-graph-valid-tree.md) — no cycle **at all**, plus connected.

## Sources

- [785. Is Graph Bipartite? — LeetCode](https://leetcode.com/problems/is-graph-bipartite/) — accessed 2026-12-04
- [Is Graph Bipartite? — NeetCode](https://neetcode.io/solutions/is-graph-bipartite) — accessed 2026-12-04
- [Bipartite graph — Wikipedia](https://en.wikipedia.org/wiki/Bipartite_graph) — accessed 2026-12-04
- [Graph coloring — Wikipedia](https://en.wikipedia.org/wiki/Graph_coloring) — accessed 2026-12-04
