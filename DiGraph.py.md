# DiGraph
In this page we will explain all the classes we use in the DiGraph file.
## Node 
This class is a basic representation of a node in a directed-weighted graph.
In terms of methods, this class only has getters and setters.

### ID
Every node has an integer as an ID, it is unique, no two nodes can have the same ID.

### Position (pos)
Every node has a tuple of two float values, representing the node's position on a 2d plane

### Distance (dist)
Every node has a float value named dist, we use it in our algorithms, specifically in dijkstra algorithm.

### Edges (edges_in, edges_out)
Every node has two dictionaries, edges_in keeps the Edge objects of nodes that connect _to_ it,
edges_out keeps the Edge objects of nodes that it connects to them.
It is Built as such: let d={k1,k2,k3,...} be a dictionary with keys k1,k2,k3, lets assume we're talking about an edges_out dict for a node with ID: 3,
for every key: k_i, d[k_i] will hold the Edge object which has 3 as its source, and k_i as its destination.
Whereas when we talk about an edges_in dict, d[k_i] will hold the Edge object which has k_i as its source, and 3 as its destination.

## Edge
This class is a basic representation of an edge in a directed-weighted graph.
In terms of methods, this class only has getters and setters.

### Source (src)
Every edge has an integer as source ID, meaning this Edge object originates in the Node objects associated with that ID.

### Destination (dest)
Every edge has an integer as destination ID, similarly to the source, meaning this Edge objects' destination is the Node object that's associated with that ID.

### Weight(weight)
Every node has a float value named weight, it is used to represents the edge's weight.



