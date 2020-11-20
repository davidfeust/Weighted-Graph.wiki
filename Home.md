# General Explanation

A Weighted Graph is an abstract data structure, that contains nodes and edges, and every edge has a real non-negative number weight. The graph is unidirectional, which means that if one vertex is the neighbor of a second vertex, then the other vertex will also a neighbor of the first.

## Implementation
The implementation in this project is done by using Hash-Maps. One Hash-Map stores the vertices in the graph, with each vertex having a unique key, which allows access through this key to the value in the Hash-Map. The edges are also stored in the Hash-Map, where the key is the key's vertex and the value is another Hash-Map, which is used as keys for the neighboring vertices, and as values to the weight between these two vertices.
Such a form of implementation allows for quick access while running values in the Hash-Map using their key, even when it comes to large graphs.


### To see more:
- https://en.wikipedia.org/wiki/Graph_(discrete_mathematics)