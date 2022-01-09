## DIJKSTRA

***

find the lightweight path between source node to all the other nodes at the graph.
Its a greedy algorithm which use a priority queue that contains the lightest node weight at the top and then pop it and check the weight between the node that popped to all his neighbores untill it get through the all nodes at the graph.
The algorithm abov help to find the shortest path distance from one node to all other nodes, in addition find the shortest path as Integer pass like this
if starting node is 1 and we would like to go to 5 so the path look like this  1 -> 4 -> 5.

### TIME COMPLEXITY: O(V + ELOGV)


***


## Center 


***

 Center of a graph is the set of all vertices of minimum eccentricity, The set of all vertices u where the greatest distance d(u,v) to other vertices v is minimal.
In our project we used the Center node, when the marine soldier is not busy or he is not chasing after pirate we moving the soldier to the center.

