# Concept − Sliding Tiles with TurtleBots

## How to play Sliding Tiles Puzzle?

![](https://ae01.alicdn.com/kf/HTB1XTpffpOWBuNjy0Fiq6xFxVXaG/Eight-Sliding-Tiles-IQ-Game-Toys-8-Puzzle-Math-Wooden-Brain-Teaser-Puzzle-Numbers-1-8.jpg)

Sliding Tiles Puzzle is a combination game that challenges the player to reach a certain endconfiguaration to a given startconfiguration. 

The square tiles can change their configuration by swapping one tile with the single 'empty field'. Only tiles adjacent to the 'empty field' can perform the swap operation.

This swapping contiues until a certain order of the tiles is reached. For example, an order of numbers from 1 to 15 on a 4x4 square grid. There are other forms of the puzzle which have an image to be achieved as a goal.

## Task

The task is to write an algorithm that solves the Sliding Tiles Puzzle problem for Turtlebots. 

## Concept 

Our concept based on the classic Sliding Tiles Puzzle with numbers.
Each Turtlebot is assigned a number. We placed the robots on a square grid.
The single 'empty field' is simply a cell without a robot.
We tested the algorithm with robots up to eight.

The goal is encoded in a given endconfiguration that assigned each turtelbot a target position on the cell grid.
A randomizer generates random startconfigurations with a different number of robots and modifiable mixing steps. 
The solving algorithm builds a breadth-search pseudo tree that finds the path with the least amount of steps in order to achieve the endconfiguration.

## Final testing environment
 
We were able to successfully test the algorithm with up to five robots.
(Video and pictures coming soon)
