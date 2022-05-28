randomizer.py and randomizer.ipynb
## Description
This Python file produces an endconfiguaration for five robots on six nodes on a general graph. 
Where the 'empty field' is assigned to a node without a robot.
A startconfiguration is given by a random initial placement of the robots at the nodes.
The graph is build under the condition that each node must have at least two adjacent nodes.

Additionally the Jupyter Notebook file includes a Graph Visualization.
https://drive.google.com/drive/folders/1e39QAqW1U9tGeBFlzNR_ZrY6Kpqmoiqj

## Functions
def randomize_multi_steps(s: object, edge_list: object, nb_list: object)
