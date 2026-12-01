# Graph Neural Networks

## Adjacency matrix

If we use a matrix $A$ to present a graph with a **zero diagonal**, then $A^k$ records how many different paths exist from a node to another using exactly k steps (not equal or less, but exactly k steps). For instance, suppose we only have two nodes: node 1 and node 2, and they connect to each other, then the adjacency matrix looks like:
$$
A = \begin{bmatrix}
0 & 1\\
1 & 0\\
\end{bmatrix}
$$

then:
$$
A^2 = \begin{bmatrix}
1 & 0\\
0 & 1\\
\end{bmatrix}
$$
$A_{1,1}$ is 1 here, meaning there is one path starting from node 1 and ending at node 1 using exactly two steps: node 1 -> node 2 -> node 1. $A_{1,2}$ is 0, indicating that there is no path from node 1 to node 2 taking two steps.

## Graph Neural Network

A GNN is an optimizable transformation on all attributes of the graph (nodes, edges) that preserves graph symmetries (permutation invariance). It takes **adjacency matrix** and **node embeddings** (node matrix) as input, and output new embeddings for all nodes.



The new embeddings of the nodes can be used to do:

- graph classification (concatenate these embeddings into a matrix)
- node classification
- edge prediction

### permutation invariance (graph level)

The model maps a graph as a whole to an embedding:

the model outputs the same output embedding for the graph regardless of the exact indexing (permutation) of nodes. In other words, as long as the graph structure remains the same, the output of the model stays consistent no matter how you shuffle the node indexing.



In math:
$$
f(A_1, X_1) = f(A_2, X_2)
$$

### permutation equivariance (node level)

The model maps each node to an embedding:

the model outputs the same vector embeddings for the node at a position of the graph regardless the indexing of the nodes. On other words, suppose a node is previously encoded as node 1 in setting A as node 4 in setting B, then the first line of the A's output should be the same as the fourth line of the B's output.



In math ($P$ is a permutation matrix):
$$
f(PAP^{T}, PX) = Pf(A, X)
$$
GNN consists of multiple permutation equivvariant and invariant functions



### Graph Convolutional Networks (GCNs)

GCN is one type of GNN which updates each node by aggregating information from adjacent nodes (neighbors)

#### Simple GCN layer

The representation of node $n$ at the round $k+1$ can be represented by the formula:
$$
h_{k+1}^{(n)}=\sigma(\beta_k+\Omega_k \cdot h_k^{(n)}+\Omega_k \cdot agg(neighbors))
$$
Where:

-  $\beta_k$ and $\Omega_k$ are shared among all nodes in layer k. 
- $\Omega_k$ is a linear transformation having the same dimension of the node embeddings, so $\Omega_k \cdot h_k^{(n)}$ is a element-wise multiplication.
- $agg$ function can be sum, average, max pooling, attention aggregation...

#### The real formula used

$$
H^{k+1}=\sigma(\tilde{D}^{-\frac{1}{2}}\tilde{A}\tilde{D}^{-\frac{1}{2}}H^{(k)}W^{k})
$$

where $\tilde{D}$ is the degree matrix (a matrix with all zeros except for the diagonal, there the i-th element is the degree of the node)



The GCN is permutatioon invariant because the aggregation operation(sum, average, pooling, attention) is permutation invariant. It is also permutation equivariant.