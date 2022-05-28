randomizer.py and randomizer.ipynb
## Description
This Python file produces an endconfiguaration for five robots on six nodes on a general graph. 
Where the 'empty field' is assigned to a node without a robot.
A startconfiguration is given by a random initial placement of the robots at the nodes.
The graph is build under the condition that each node must have at least two adjacent nodes.

Additionally the Jupyter Notebook file includes a Graph Visualization of the randomly generated adjacencies.

![](https://github.com/ovgu-FINken/driving_swarm_sliding_tiles/blob/main/wiki_images/randomizer-graph.png)

## Functions
def randomize_multi_steps(s: object, edge_list: object, nb_list: object)
