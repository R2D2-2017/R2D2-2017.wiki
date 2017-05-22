__ WIP __
# A* (A star) algorithm

## What is A*

A* is a commonly used pathfinding algorithm due to its speed and efficiency. It's essentialy an extension to Dijkstra's algorithm, where in addition to the distance between each node, the distance as the crow flies between each node and the goal node is also used (euclidian distance). Nodes need to have a specified location for this reason, often denoted with x and y coordinates. It's also a best-first search, meaning that it will look for a path that looks as if it is the best path.

## Functionality

Let's take a simple graph to explain how A* works:

!(https://i.stack.imgur.com/J3C64.png)