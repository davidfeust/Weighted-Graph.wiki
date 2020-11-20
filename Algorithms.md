# General Explanation
WGraph_Algo class contains a set of algorithms that can be executed on a weighted graph.

### The Algorithms:
1. copy - deep copy of a graph.
2. isConnected - check if it is a valid path from one node to the other.
3. shortestPathDist - returns the shortest path weight between two nodes.
3. shortestPath - returns the shortest path between tow nodes as list of nodes.
4. save - save a graph to file.
5. load - load a graph from file.

## Implementation
The implementation of isConnected are based on BFS algorithms, and of shortestPath are based on dijkstra algorithms.

### To see more:
- https://en.wikipedia.org/wiki/Breadth-first_search
- https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm