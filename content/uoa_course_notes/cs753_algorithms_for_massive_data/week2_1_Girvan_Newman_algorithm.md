#  Mining Social Networks 1

## Basic Concepts

- eccentricity of node $v\in V$: the distance between $v$ and the node furthest to it $\underset{v'\in V}{max}\  dist(v, v')$
- radius of graph $G$: the minimum eccentricity of nodes in $G$: $\underset{v\in V}{min}\ ecc(v)$
- diameter of graph $G$: the maximum eccentricity of nodes in $G$: $\underset{v\in V}{max}\ ecc(v)$

## Triadic closure

Triadic closure of a person measures the likelihood of two friends of his are also friends. It can be computed using **clustering coefficient**:
$$
CC(u)=\frac{\#edges\ between\ neighbors\ of\ u}{\#\ of\ node\ pairs\ in\ the\ neighbors\ of\ u}=\frac{|{(v,w)\in E}|:v,w\in N(u)}{\frac{|N(u)|(|N(u)|-1)}{2}}
$$

## Edge Betweenness

Edge betweenness measures the importance of an edge to a graph, in other words, how important it serves as a bridge connecting nodes. The computation of this value is based on all pair of nodes:
$$
EB(e)=\sum_{s\ne t\in V}\frac{\sigma_{st}(e)}{\sigma_{st}}
$$
$\sigma_{st}$ denotes the number of shortest path between node $s$ and $t$, and $\sigma_{st}(e)$ represents how many of them passing through edge $e$.



Brutally compute $EB$ for an edge takes $\Theta(n^3)$ time. Luckily, **Brandes' Algorithm** improves it to $\Theta(|V||E|)$ for unweighted graph and $\Theta(|V|\ |E|\ log|V|)$ for weighted graph.



### Brandes' Algorithm (for unweighted graph)

For each node $s$:

- Top-down phase: do a BFS starting from $s$. In the process, each node $v$ keeps a record of

  - its distance from $s$: $dist[v]$

  - a list of predecessors (node $u$ adjacent to $v$ with $dist[u]=dist[v]-1$): $preList[v]$

  - the total number of shortest path from $s$ to $v$: $\sigma[v]$:
    $$
    \sigma[v]=\sum_{u\in preList[v]}\sigma[u]
    $$

- Bottom-up phase: backpropagate from leaves - nodes furthest to $s$, that is, nodes with largest $dist$ values. In the process, for each node $v$

  - set its $credit[v]=1$ if the node is a leaf

  - set its credit to the sum of edge credits plus 1 if its not a leaf
    $$
    credit[v]=1+\sum_{w\in succ(v)}credit_{v,w}
    $$

  - split $credit[v]$ among incoming edges $(u,v)$ proportionate to its precursor's shortest path count $\sigma[u]$
    $$
    credit_{u,v}+=credit_v\times\frac{\sigma[u]}{\sigma[v]}
    $$

Repeat this process for all nodes in the graph, half the accumulated $credit$ for each edge is its Edge Betweenness.



In each iteration, what we actually compute is the increment of edge betweeness( for each edge) brought by shortest paths starting from a certain node $s$.

### Girvan-Newman algorithm

This algorithm segregates a graph into subgraph by iteratively removing edges with highest `edge betweenness` until the a desired number of clusters are generated or there is no edges left. Every time an edge is removed, the edge betweeness needs to be recomputed using Brande's algorithm.





