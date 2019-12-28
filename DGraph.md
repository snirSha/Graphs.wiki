A graph is a pair G = (V, E), where V is a set whose elements are called vertices (singular: vertex), and E is a set of two-sets (sets with two distinct elements) of vertices, whose elements are called edges (sometimes links or lines).

In this class we used a data structure called HashMap. The HashMap contains every node in the graph and it called nodes.
Other parameters: 
counterEdges - counts all the edges in the graph for future use.
changes - counts the changes in the graph like adding and removing (nodes and edges).

This class consist on constructors, getters and setters (nothing too difficult).
Other functions:
* addNode - adding a node to the graph if it not exist already.
* connect - adding an edge between a source and destination node.
* getV - return a collection of all the nodes in the graph.
* getE - return a collection of edges that are have the same source node.
* removeNode - remove a node and all the edges that it connects to.
* removeEdge - remove a single edge between a source and destination.
* nodeSize - return the amount of nodes in the graph.
* edgeSize - reutrn the amount of edges in the graph using the global parameter "counterEdges".
* getMC - return the amount of changes that were in the graph until now, using the global parameter "changes".
*reversedGraph - somthing we added to help us in the algorithms class. return the reversed graph.



![image](https://user-images.githubusercontent.com/46107190/71549103-8df00b00-29c0-11ea-9428-b032b79c2430.png)

  