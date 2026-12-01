# Tree Search 

## Reflex agent vs planning agent

reflex agent chooses ations based on current perception without considering the consequences of the action - it does not predict the future. Planning agent predicts the future of its action. Planning here means search over possible action sequences.



## Search Algorithm

Completeness: the algorithm guarantees to find a solution if exists

Optimality: the algorithm guarantees to find the optimal solution if exists



### Uninformed search

#### DFS

suppose the branching factor is $b$ and the the maximum depth is $m$ 



Time complexity: $O(b^m)$ 

Space complexity: $O(bm)$

If m is finite, this algorithm is complete but not optimal (returns the first solution it finds)



#### BFS

suppose the shallowest solution is at level $d$

Time complexity: $O(b^d)$

Space complexity: $O(b^d)$

If m is finite, this algorithm is complete but not optimal (return the shallowest solution it finds)



#### Iterative Deepening (ID)

do DFS with depth limit 1, 2, 3...

Time complexity: $O(b^d)$

Space complexity: $O(bd)$

Completeness and optimality is the same as BFS.



#### Uniform Cost Search

equivalent to dijkstra algorithm.



### Informed search

#### heuristic function

an estimation function of the cost from a state to the target state. If this function output always no larger than the true cost, it is called **admissible**.



#### Greedy best-first search

expand the nodes with smallest heuristic value (estimated distance to target). This approach is not optimal.

#### A*

##### steps

use the current cost + heuristic to determine which node to expand. If the heuristic function is **admissible**, then it guarantees to find the optimal solution. 



UCS is just a special version of A* where the heuristic function always returns 0. Since the estimated cost is always 0, smaller than the real cost, this function is admissible, and that explains why UCS is optimal.



