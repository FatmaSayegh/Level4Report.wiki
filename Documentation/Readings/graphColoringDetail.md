# Graph Coloring Implementation
It was realised that user interaction is the best way to elucidate the problem of graph coloring.
## User Interaction
To visualize graph coloring, we employ a user interaction task, in which the
user is presented with a uncolored graph, i.e. all the vertices of the graph
are colored white. The user has to pich a color from a color palette (of three colors) and color
the vertices such that no two adjacent vertices have the same color to each other.
The selected color in the vertex is shown differently in the color palette so that the user
can keep track of which color is currently chosen.

If two adjacent vertices are colored the same due to a fault of the user then the edge 
between the two vertices is marked differently to point out that a mistake has been made.
A text appears in the explanation part too in such a case asking the user to reconsider his
choice of coloring.

If the user realises that the coloring has gone too wrong. He has the facility to start from the begining
be resetting to the default color white and start again.

When all the vertices are colored, then the program runs a check on all the edges if their vertices
are colored differently and prints a message of congratulations on the screen.
