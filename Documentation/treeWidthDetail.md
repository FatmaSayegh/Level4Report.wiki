## Tree Width
I will explain in two parts. First I will define what a tree decomposition of a graph is. Then
we will define tree width of the graph.
To decompose a Graph in a tree is to put nodes into sets called pieces, subject to certain conditions.
The first condition is that all the vertices of 𝐺 should belong to at least one piece. Every edge of
𝐺, must be present in at least one piece which contains both ends of the edge. And finally, in the
tree decomposition, if there is a node 𝑛 present in a walk from a node 𝑛1 to 𝑛2, and if both 𝑛1
and 𝑛2 have a vertex 𝑣 in common, then the node 𝑛 also contains that vertex 𝑣.
Any graph can be decomposed into a tree. Trivially, a graph can be tree decomposed by putting
all of it’s vertices in just one node. But it will not be a very useful tree decomposition. Therefore
a good tree decomposition of a tree is the one which has small pieces. Tree width is defined as
the size of the biggest piece 𝑉𝑡 − 1. A tree-width of a graph is the minimum of such possible
tree widths across all possible tree-decompositions. See Kleinberg and Tardos (2006) in the
bibliography.
