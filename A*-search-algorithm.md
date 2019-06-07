A* selects the path that minimizes

f(n) = g(n) + h(n)

where n is the next node on the path, g(n) is the cost of the path from the start node to node n, and h(n) is a heuristic estimation of the cheapest cost from n to the goal.
If the heuristic function is admissible (never overestimates the actual cost), A* is guaranteed to return a least-cost path from start to goal.
This algorithm continues until a goal node has a lower f value than any node in the queue.

A* algorithm normally returns the cost of the shortest path, not the route.
When a path is required at the end of the search, it is common to keep with each node a reference to that node's parent.

Dijkstra's algorithm can be viewed as a special case of A* where h(x) = 0.
Both Dijkstra's and A* are special cases of dynamic programming.

Computational complexity
It depends on the heuristic.
In the worst case of an unbounded search space, it increases exponentially.
