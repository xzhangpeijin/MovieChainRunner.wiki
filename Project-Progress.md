##Progress log for the project


Component generation was the obvious first step. We examined the connected components of the graph and found that most components were < 10 vertices in size. The remaining largest component was a graph of size 4266.

Initial naive random walks on the 4266 size graph produced longest paths of around length 20 on average.

Further graph reduction was performed by looking at the reachable nodes from every vertex. If a node was able to reach less vertices than our desired path length, we removed the node from the graph. This reduced our size to 3240. 

Naive random walks on the reduced graph produced longest paths of around length 50 on average.

First phase intelligent walking was to pass the walker a map of the reachable nodes from each node in the graph. We only select nodes whose reachable nodes are large enough such that if we were able to hit all those nodes, our final path would be more than 315. This improvement brought our path lengths up to around 175.

Second pass intelligent walking was to generate reachability maps in real time. This means that we account for the fact that we cannot revisit any nodes already in our path. However this also means that we have to calculate reachablility at every step, which is computationally intensive. This slows down our walk speed by a lot. These random walks produced paths of around 220 on average.

Deterministic walking was done by starting at every vertex and walking in the same manner as the second phase intelligent walking. However, instead of picking a random valid node, we pick the valid node with largest reachability set at each point. This produces a longest path of length 266. However note that the random walk is able to hit this 266, and also has the probability of hitting a longer path given enough runtime.
