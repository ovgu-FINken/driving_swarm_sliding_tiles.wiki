## Description:

**Breadth_search** is utilized by calling **solve(init_config, target_config, data_config)**. A breadth-search pseudo tree is then built to find the path of the empty field with the least amount of steps in order to achieve the target configuration (**target_config**). The sequence of moved robots is being returned.
The tree consists of a list of nodes on each level. The nodes in the tree are represented by the **TreeNode **objects.

Configurations are stored in a dictionary in order to detect and skip reoccurring configurations thus avoiding loops.

***

## Functions:

**def find_neighbors(node, edge_list)**

Returns list of neighbors for a given graph node and the respective edge list.

**def get_robot_node(configuration, robot, node_list)**

Returns the node of the given robot in the current configuration.

**def swap_neighbor(config, node, node_list)**

Swaps a designated robot with the empty field 'x0' and returns the new configuration.

**def find_neighbors_of_x(configuration, node_list, edge_list)**

Finds all neighbor nodes of the empty field 'x0' and returns a list of all neighbor nodes

**def trace_route(treenode)**

Traverses the tree nodes from bottom to the top, starting from the given tree node. Returns of list of robots by the order of their turns.

**def loop(target_config, config_dict, node_list, edge_list, start_node)**

Loop for the tree construction and the subsequent pathfinding. New configurations are inserted into the dictionary and reoccurring configurations are skipped.

**def solve(init_config, target_config, data_config)**

Returns the list and order (starting from the first element) of robots moved in each step in order to achieve the target configuration.
