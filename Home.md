# Concept − Sliding Tiles with TurtleBots

## How to play Sliding Tiles Puzzle?
![](https://github.com/ovgu-FINken/driving_swarm_sliding_tiles/blob/main/wiki_images/Eight-Sliding-Tiles-Game.png)

Sliding Tiles Puzzle is a combination game that challenges the player to reach a certain endconfiguaration to a given startconfiguration. 

The square tiles can change their configuration by swapping one tile with the single 'empty field'. Only tiles adjacent to the 'empty field' can perform the swap operation.

This swapping contiues until a certain order of the tiles is reached. For example, an order of numbers from 1 to 15 on a 4x4 square grid. There are other forms of the puzzle which have an image to be achieved as a goal.


## Concept 

The concept based on the classic Sliding Tiles Puzzle with numbers.
The goal is to find the shortest path between start- and endconfiguration. 

Each Turtlebot is assigned a number and placed on a square grid.
The single 'empty field' is simply a cell without a robot.
The algorithm was tested with robots up to eight.

A randomizer generates random startconfigurations with a different number of robots and modifiable mixing steps. 
The solving algorithm builds a breadth-search pseudo tree that finds the path with the least amount of steps in order to achieve the endconfiguration.

## Final testing environment
 
We were able to successfully test the algorithm with up to five robots.
(Video and pictures coming soon)
