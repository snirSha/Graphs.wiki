About the algorithms in this class :
* Strongly Connected Graph - In the mathematical theory of directed graphs, a graph is said to be strongly connected or diconnected if every vertex is reachable from every other vertex.
* Depth first search - an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking.
* Shortest Path Distance - the shortest path problem is the problem of finding a path between two vertices (or nodes) in a graph such that the sum of the weights of its constituent edges is minimized.
* dijkstra - is an algorithm for finding the shortest paths between nodes in a graph, which may represent, for example, road networks.
* The travelling salesman problem (TSP) - Given a list of cities and the distances between each pair of cities, what is the shortest possible route that visits each city and returns to the origin city?


The functions:
* init from graph - set this graph to the parameter's graph
* init from file - initial a graph from a file
* save - save a graph to a file
* isConnected - uses the reverseGraph and the DFS functions to check if the graph is strongly connected. first it calls DFS to "take a walk" all over the graph, if it succeed to get to all the nodes in the graph, it uses the reverse graph and the DFS again from the same starting node. the graph is strongly connected if it get to all the nodes.
* shortestPathDist - uses the diakstra helper function, return the distance of shortest path between the source node and destination node.
* diakstra - a recursive function that calculate the distance between two nodes and updates the weights and the inforamtion of the nodes in the path. (weight for the function shortestPathDist, information for shortestPath).
* shortestPathDist - uses the diakstra helper function,  return the list of nodes in the shortest path between source node and destination node.
* TSP(list<int>targets) - uses the function shortestPath on every two nodes in the list it got, until he find the path that contains all the targets nodes.
* copy - deep copy graph.


![image](https://user-images.githubusercontent.com/46107190/71549523-90099800-29c7-11ea-906d-ade34b85cde5.png)

