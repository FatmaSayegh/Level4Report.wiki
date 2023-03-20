## Week 1
- Got to know the topic and the professor.

## Week 2
- Read the basics of graph terminologies and definitions.
- Made a tentative list of topics.
- Wrote the defintion of Graph Isomorphism and Hamiltonian paths.

## Week 3 (Planned)
### Agenda given by the professor
- Wire frame, more reading, methodology

## Week 4
### Prof says
- Add two more things
	- Tree Width (Even she has problem understanding)
	- Max k-Cut
- Methodology about the functionality of the app. (At least write)
- The survey of hard problems.
- Asking from people, what are the hard problems and how they would want to visualize it given certain options.
- Two surveys - What are the hard problems? How would they want it to be visualized?
- Make a list of problems. Make a list of visualization techniques.
- Create Latex framework (Done)
- Create BibTex. (With four or five books, and one paper. Compile the latex to pdf) (Done)





### Topics for me
- Read the Mathematics of Graphs
- Try out elm and get to know how it works.
- Draw a wire frame on paper. Scan it.
- Write an essay on Isomorphism and Hamiltonian Paths.
- Write Methodology.
- Come up with new easy topics as they would have be studied in a sequential order anyway.  - Talk to the professor if such topics would be okay to add in the dissertation.  - Talk to the professor if topics could be added throughout the period of dissertaiton.  ### Topics for week 4 - Compile latex file and see if the references are going at the right place.
- Read Max k-cut, and tree width. Write up and refrences.
- Drawings of visualization of at least one problem.
- Make notes.

#### Tentative Topics Chosen:
- Graph Isomorphism								(Studied)
- Hamiltonian Cycle								(Studied)
- Graph Colouring								(Studied)
- Indentification of Independent Set			(Studied)
- Identification of Cliques in a Graph
- Finding Minimum spanning tree in Graph
- Finding of Vertex cover
- Tree Width
- Max k-Cut

## Week 5
- Researched about different technologies.
- Learned about elm-framework.
- A wireframe was created
- Researched about how to draw simple shapes with svg.
- Researched about how to move svg shapes with time.
- Research was done about tree-width.


## Week 6
- Abstracted over Svg to form vertices and edges.
- Coded to place vertices and edges together to form graphs.
- edges defined as made up of vertices, therefore no need to define
   their positions explicitly.
- Linear algebra, was used to draw polygons on vertices n and define
  edges between the vertices in various fashions. (fully connected, cycles)
- Modified the survey for better.

## Week 7
### Morphing a graph using Grid.
- We want to transform the graphs visual geometry, without changing the topology
   - Therefore a function morphGraph was created so that a particular graph can be modified
     by using a grid. A grid is nothing but a list of 3d vectors.
   - This will also help us in making animations in the future.
   - Will morphing a graph a new graph is created, but with the edges between the same vertices
     as the original graph.

### Coloring mechanism
- Colour is created out of HSL cylinder depending on the number of vertices to colour.
- Some variation in Lightness and saturation is also done make the colours different.



## Week 8
### Animation

- The morphGraph function which changes the geometry of a graph is used in animation, by morphing
  a graph to a grid somewhere incremently nearer to the final position.

- A bool field is added to the Vertex type, to reflect if the particular vertex is selected by keyboard or mouse.
- Functionality is added to the animation such that edges connected to the chosen vertex and the vertices, related to
  those edges are marked out specially.
- Such selection of edges and highlighting of the connected vertices in 2 isomorphic graph can be used to explain
  the definition of isomorphism.
- A user story is being developed for isomorphism, on how to give a tour of animations and user interaction to the user.

## Week 9
### Max-Cut

- Animation for max cut was developed.
- The edges were introduced by the help of a list of tuples of vertex numbers.
- The two sets of vertices which form the max cut were hardcoded.
- In the animation the two aforementioned sets move apart vertically clearly distinguishing the edges which connect the two sets.
- The animation was done by the same mechanism as isomorphism.
- Additionally a max-cut line was introduced, which shows the division of the two sets of vertices.
- The line, wherever it intersects with the edges, makes a blue dot. This will
  make the counting of the edges from one set to another easier for the  user.
- The points of intersection was calculated by finding the point of intersection of two lines.

## Week 10-11
### Graph Coloring
- Graph Coloring developed as a user interaction exercise.
- The user has to pick a color from a color palette and color vertices.
- The color chosen is shown in the differently sized color block on the palette.
- After choosing the color, the user has to click the vertex and then the vertex will acquire the chosen color.
- If two color of two adjacent vertices are same then the user is notified of the error in a message on the explanation panel.

### Vertex Cover
- Vertex Cover is developed as a user interaction exercise.
- The user clicks on the vertices, or presses a number on the keyboard the select a vertex.
- The selected vertex appears differently on the screen (in golden color).
- The minimum vertex cover of a graph is 4 in length. If the user uses more than 4 vertices, the explantion
part advices him to use only 4 vertices.


## Week 12-13

### Navigation Buttons
- Play/Pause buttons were added to play pause the animations for a particular topic.
- Navigation pane at the bottom has buttons, and names of the next and previous topics.

### Tree Width
- Tree width animation prepared.
- Method to find centroid of the subgraphs, included.
- Elucidation based on pressing forward button to make the animation go forward.
- With each stage in animation the explanation text changes to suit the same.

### Max 3 Cut
- Max cut hitherto only had a max 2 cut demonstration.
- Max 3 cut was added to it.
- Animation of Max 3 cut was prepared.
- A way to navigate between one animation to the next for the same topic was divised.

## Semester 2: Week 1
- Working on Dissertation Report
- Improving animations (smoothing out)
- Started Home Page
- Device Compatibility
- Started About Page
- Learning testing techniques

## Semester 2: Week 2
- Quiz added in Isomorphism, graph coloring and vertex cover.
- Working on Dissertation Report
- About Page
- Device Compatibility
- Working on Dissertation Report
- Evaluation Plan

## Semester 2: Week 3
- Evaluation survey form distribution
- Testing
- Working on Dissertation Report


## Semester 2: Week 4
- Analysis of Evaluation
- Shortlisting of implementable feedback.
- Working on Dissertation Report (Feedback).

## Semester 2: Week 5
- Implement changes in the application based on the feedback.
- Working on Dissertation Report (Feedback)

## Semester 2: Week 6
- Did not work due to health issue.

## Semester 2: Week 7
- Writing dissertation (Proofreading: Introduction, Background).
- Writing dissertation (Future work, reflections)

## Semester 2: Week 8
- Writing dissertation (Proofreading: Introduction, Background, Design).
- Writing dissertation (Making corrections: Introduction, Background, Design).
- Writing dissertation (Writing: Conclusion)
- Started to work on presentation.

## Semester 2: Week 9
- Writing dissertation (Proofreading: Implementation, Evaluation).
- Writing dissertation (Minor changes in referencing  and definitions).
- Working on presentation

## Semester 2: Week 10
- Working on other coursework.

## Semester 2: Week 11
- Working on dissertation (Final proof reading)
- Working on presentation.
