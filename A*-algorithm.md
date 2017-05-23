__ WIP __
# A* (A star) algorithm

## What is A*

A* is a commonly used pathfinding algorithm due to its speed and efficiency. It's essentialy an extension to Dijkstra's algorithm, where in addition to the distance between each node, the distance as the crow flies between each node and the goal node is also used (euclidian distance). Nodes need to have a specified location for this reason, often denoted with x and y coordinates. It's also a best-first search, meaning that it will look for a path that looks as if it is the best path.

## Functionality

A* is based on the following simple calculation:

` f(n) = g(n) + h(n) `

n is the node the algorithm is currently looking at, g(n) is the total path distance to that node and h(n) is the heuristic distance from node n to the final node. The algorithm places each node for which it did this calculation - each neighbour of each visited node so far - in a queue, sorted from lowest f(n) to highest. At first, the queue will only contain the starting node of which the f(n) value is purely hueristic as the path from start to start costs 0. It will then remove the node from the queue and look at its neighbours that have not been evaluated yet, calculating their g(n) from the current node. The parent node with the the lowest g(n) value will be defined at node n as the previous node as a way of defining the path. Once all neighbours have been evaluated and added to the queue, the next node in the queue with the lowest f(n) value is removed and it goes through the same process. Once the goal node has been found, the algorithm stops and instead reconstructs the path based on the parent node from the goal.

Let's take a simple graph to see the algorithm in action:

![](https://i.stack.imgur.com/J3C64.png)

In this graph, each node has an x and y value and the distance between each nodes neighbours is 1. For this example, we'll use the node at (0,0) as the starting node and (3,4) as the goal node. f(n) = g(n) + h(n) = 0 + sqrt((|goal.x - n.x|)^2 + (|goal.y - n.y|)^2) = sqrrt(9+16) = 15. The next two nodes will look like this:

`n = (0,1)`

`f(n) = 1 + sqrt(9 + 9)`

`n = (1,0)`

`f(n) = 1 + sqrt(4 + 16)`


f(n) for n is node (0,1) has the lower value, so it will set its parent node as (0,0) and look further evaluating its neighbours.

## Pseudocode

```
function A*(start, goal)
    // The set of nodes already evaluated.
    closedSet := {}
    // The set of currently discovered nodes that are not evaluated yet.
    // Initially, only the start node is known.
    openSet := {start}
    // For each node, which node it can most efficiently be reached from.
    // If a node can be reached from many nodes, cameFrom will eventually contain the
    // most efficient previous step.
    cameFrom := the empty map

    // For each node, the cost of getting from the start node to that node.
    gScore := map with default value of Infinity
    // The cost of going from start to start is zero.
    gScore[start] := 0 
    // For each node, the total cost of getting from the start node to the goal
    // by passing by that node. That value is partly known, partly heuristic.
    fScore := map with default value of Infinity
    // For the first node, that value is completely heuristic.
    fScore[start] := heuristic_cost_estimate(start, goal)

    while openSet is not empty
        current := the node in openSet having the lowest fScore[] value
        if current = goal
            return reconstruct_path(cameFrom, current)

        openSet.Remove(current)
        closedSet.Add(current)
        for each neighbor of current
            if neighbor in closedSet
                continue		// Ignore the neighbor which is already evaluated.
            // The distance from start to a neighbor
            tentative_gScore := gScore[current] + dist_between(current, neighbor)
            if neighbor not in openSet	// Discover a new node
                openSet.Add(neighbor)
            else if tentative_gScore >= gScore[neighbor]
                continue		// This is not a better path.

            // This path is the best until now. Record it!
            cameFrom[neighbor] := current
            gScore[neighbor] := tentative_gScore
            fScore[neighbor] := gScore[neighbor] + heuristic_cost_estimate(neighbor, goal)

    return failure

function reconstruct_path(cameFrom, current)
    total_path := [current]
    while current in cameFrom.Keys:
        current := cameFrom[current]
        total_path.append(current)
    return total_path
```

### Sources

http://code.activestate.com/recipes/577457-a-star-shortest-path-algorithm/

https://en.wikipedia.org/wiki/A*_search_algorithm

https://www.youtube.com/watch?v=ySN5Wnu88nE