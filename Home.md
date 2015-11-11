Project One: Knowledge Base Report  
Partners: Richard Muraski, Lucas Vaccaro, Tirumala Kavala
	
For our project, creating a knowledge base required making a graph. We had to choose between an adjacency matrix and an adjacency list when created the graph. An adjacency matrix takes O(v^2) to run, has fast searches when looking for a single edge but is slow when going over all the edges in the graph. An adjacency list uses an amount of memory based on the number of edges the graph has. We decided to go with an adjacency list because of how sparse a matrix would have been. Because of this it will be faster to run through the entire graph. 
	
The project consists of 3 classes: Neighbor, Vertex, and Graph. When making the graph the program reads in a txt file or an input form stdin. By having both, it gives us more flexibility when using this program for future projects. When a word is read into the program it is added to the adjacency list and connects to its neighbors. 
	
Part one of the project, citing the number or all of the subtypes, is done with two of our methods, cite and citeAll. Both methods use recursion to find the subtypes. The second part of the project, finding the most diverse sub-species, is accomplished by using our mostDiverse method. This method compares the number of neighbors of every vertex and returns the one with the highest number. Part three of the project, finding the lowest ancestor uses three methods: lowestCommonAncestor, getCommonAncestor, and BFS. We use a BFS to search through the graph to set the parent attribute of the vertices.

Part3 IDEA:
find the shortest path to s2 from s1
traverse back from the s2 to source s1 and from every ancestor try finding the path to s3 if exists
if exists then that is the lowest common ancestor.


Complexity Analysis:  
Question 1: O(E+V)  
Question 2: O(V)  
Question 3: O(E+V)*S where S is the shortest distance to one of the ancestor
	
Finally our main tests all three parts of the project. The main can be slightly changed to work on any txt file. Our current program will easily be incorporated into future projects.
