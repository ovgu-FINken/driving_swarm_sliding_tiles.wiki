## Description

We define a 'szenario' as a startconfiguration that have to be transformed into an endconfiguration.
Here a 'startconfiguration' is a constallation of robots placed on nodes resp. cells at the beginning and this startconfiguration is valid if there is way to transform it into an endconfiguration.
So, an 'endconfiguration' is the constallation where the robots reached their finial position (node or cell). 

To guarantee that a startconfiguration can be transferred to a given endconfiguration, we created randomizer. In a kind of backward procedure, the startconfiguration is produced by loops of swapping steps between a single robot that is adjacent to the 'empty field'.

### 1: _randomizer.py_ and _randomizer.ipynb_

These files produce a start- and endconfiguaration for five robots on six nodes on a graph. 
Where the 'empty field' is assigned to a node without a robot.
The graph is created under the condition that any node can be adjacent to any node but must have at least two adjacent nodes.
An endconfiguration is then given by a random initial placement of the robots at the nodes.

Additionally the Jupyter Notebook file includes a Graph Visualization of the randomly generated adjacencies.

![](https://github.com/ovgu-FINken/driving_swarm_sliding_tiles/blob/main/wiki_images/randomizer-graph.png)

### 2: _randomizer_square_5robots.ipynb_ and _randomizer_square_8robots.ipynb_

For our test environment, we restricted the graph to a square grid and we gave a fixed endconfiguration. 
One test consisted of five robots and the other tried to cope with eight robots.
We assigned A,B,C,D,E resp. A,B,C,D,E,F,G,H to the nodes in reading direction for the endconfiguration.

![](https://github.com/ovgu-FINken/driving_swarm_sliding_tiles/blob/main/wiki_images/Figure%201.png)

## Functions
**_def randomize_multi_steps(s: object, edge_list: object, nb_list: object, n)_** and
**_def randomize_multi_steps(s, edge_list, nb_list, n)_**

This method produces a startconfiguration which is solveable. It takes the endconfiguration where the list of robots is placed on nodes list [n1,n2,n3,n4,n5,n6], the edge list how the nodes are connected with each other, the neighbor list of the 'emtpy field' and n is an optional variable to variate the mixing step size. The function randomly selects a neighbor from the list of adjacent robots with the 'empty field' and then swap them.


### Supporting methods

**_def edges(g, edge_list, nodes)_**

generates random adjacencies for a more general graph structure

**_def place_robots(placement_list, graph)_**

generates a random endconfiguration by placing each robot and the 'empty field' on a field 

**_def find_element(element, set_a)_** 

returns the node no. to which a robot is assigned 

**_def find_neighbors(set_a, edge_list)_**

takes the list of robots that are assigned to the nodes list [n1,n2,n3,n4,n5,n6] and the list of edges how the nodes are connected with each other, it then searches for the adjacent robots to the 'empty field' and generates a list of those, the generated list of robots are then candidates with which the 'empty field' can swap
