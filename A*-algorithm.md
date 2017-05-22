__ WIP __
# A* (A star) algorithm

## What is A*

A* is a commonly used pathfinding algorithm due to its speed and efficiency. It's essentialy an extension to Dijkstra's algorithm, where in addition to the distance between each node, the distance as the crow flies between each node and the goal node is also used (euclidian distance). Nodes need to have a specified location for this reason, often denoted with x and y coordinates. It's also a best-first search, meaning that it will look for a path that looks as if it is the best path.

## Functionality

A* is based on the following simple calculation:

` f(n) = g(n) + h(n) `

n is the node the algorithm is currently looking at, g(n) is the total path distance to that node and h(n) is the heuristic distance from node n to the final node. The algorithm places each node for which it did this calculation - each neighbour of each visited node so far - in a queue, sorted from lowest f(n) to highest. At first, the queue will only contain the starting node of which the f(n) value is purely hueristic as the path from start to start costs 0. It will then remove the node from the queue and look at its neighbours that have not been evaluated yet, calculating their g(n) from the current node. The parent node with the the lowest g(n) value will be defined at node n as the previous node as a way of defining the path. Once all neighbours have been evaluated and added to the queue, the next node in the queue with the lowest f(n) value is removed and it goes through the same process.

Let's take a simple graph to explain how A* works:

![](https://i.stack.imgur.com/J3C64.png)

In this graph, each node has an x and y value and the distance between each nodes neighbours is 1. For this example, we'll use the node at (0,0) as the starting node and (3,4) as the goal node. f(n) = g(n) + h(n) = 0 + sqrt((