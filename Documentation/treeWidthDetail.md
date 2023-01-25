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
tree widths across all possible tree-decompositions.

## Desing of Implementaion
Animation: The topic Tree Width is explained in a multi-part animation. The first part begins
with a graph in which the vertices are arranged in a circular pattern. The circular form conceals
a tree like structure which can be abstracted out of the graph.
The user while reading the explanation is instructed to press the ’forward‘ button to move to the
first part. The user hops from one part of the animation to another by pressing this ’forward‘
button. In the first part the graph which was hitherto arranged in a circular pattern transforms
into a regular lattice like pattern. The tree-like pattern is more apparent in the new visual form
of the graph. This is also pointed out in the explanation panel.
The next part of the animation shows an example of a piece (a sub-graph) containing three
vertices against the backdrop of the graph. The significance of pieces in the tree-width concept is
discussed in the background chapter. The piece is also represented by a blue dot at the centroid
of the three vertices. In the next part of the animation the whole of the graph is marked by it’s
constituent pieces by blue dots.
In the second last part, the pieces form the nodes of a tree. The tree’s edges (branches) are
colored in golden color to make it stand out from the graph in the background. At this point,
the definition of the tree width is given in the explanation panel.

The final part gives a different tree decomposition to the one mentioned earlier with size of
a piece increased to four. This shows that a graph can be decomposed in more than one way.
Hence the tree-width corresponding to this decomposition would be four. Ideally, though the
tree decomposition of a graph should be performed in such way that the tree-width is kept
at the minimum among all possible tree decompositions. Therefore the tree-width of three
corresponding to the earlier tree decomposition was the correct value of tree-width for the graph.
Learning Impact: The user is expected to learn the concept of tree decomposition of a graph.
