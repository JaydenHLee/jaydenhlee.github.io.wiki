Dijkstra algorithm is the one of the popular algorithms to shortest path problem.
Final result will have all the shortest length to each node.

Procedure:
1. Make dist array and initialize with INF of -1.
2. Mark connectivity between each two nodes
3. Make priority queue

Computational Complexity
For E edges, 
All edges are checked: O(E)
Each edge inserted into priority queue O(E) is inserted and deleted O(logE) -> O(ElogE)
Overall complexity: O(E+ElogE) = O(ElogE)

1. Make dist array and initialize with INF of -1.
```
static final int INF = 100000000;

static int[][] arr = {
    {0, 2, 5, 1, INF, INF},
    {2, 0, 3, 2, ...},
    ...
};
```