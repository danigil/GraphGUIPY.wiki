In the GraphAlgo class we manage put together an interface between our DiGraph data structure and our logical methods.
Starting with the Save and Load algorithms:
For the load function we follow the file structure of the provided json file and we can construct a graph object from our json file.
For the save function we do the reverse process of the load, we create data structures similar to the ones we saw in the load function from our graph and then make it into a json string with the json library.

For the ShortestDist Function we use dijksra algorithm as it is the most suitable solution for this problem, in order to counteract a little side effect we have to use a dictionary instead of a list in the function. Whenever we delete a node mid-run we run into a problem because of a mis-coordination between the list access in the function and the fact that because we have one less vertex, the v size function we use returns a lower number, but the node id's in the dict stay the same, and we get some sort of "hole".

For the Center function we use Floyd-Warshal algorithm as it is very easy to implement and use, first we find the eccentricity (the maximum distance of one vertex from other vertex) of every vertex and store it, of all these eccentricities we take the lowest one, and so we end up with the center we needed to get.

For the TSP function we first calculate the floyd-warshal matrix for our graph, through it we check if any node isn't connected, meaning it can't reach all nodes in the graph through the paths, if it isn't connected we ignore it while calculating all the permutations for the input list and thus we will shorten run time a bit(although in the worst-case scenario the runtime is identical).After we have all the permutations we find the one that yields us the lowest weight, and we calculate its path and return it.

