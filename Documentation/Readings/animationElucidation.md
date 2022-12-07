### Animation

Animation, that is movement of objects on a display window, can be used to convey
information or insights which are difficult to be communicated by a still image
or a diagram.  

For example, the animation done for the topic graph isomorphism, shows how a
graph changing it's shape to look like another graph.  The animation almost
proves that the original graph and the metamorphosised graph are the same
graphs as in that animation the movement of the vertices and the edges happen
by conserving all the edges which the eyes can verify during the animation (or
pretend to verify).

In the case of graph cut, the animation shows the vertices of the original
graph being segregated into two sets, showing that the graph cut problem is
basically a problem of partitioning the vertices in two sets. It also shows the
large number of edges passing from one set to another which is not visible in
the original graph.  Once again, the animation gives the user's eyes evidence
that the original graph and the newly created graph are the same as during the
transition the edges are conserved.


Animation in the above cases is achieved by first creating a lattice of future positions (a list
of position vectors) for vertices for the metamorphosised graph. Then using
simple constant velocity kinematics, the vertices of the original graph move
towards the positions stored in the lattice.
