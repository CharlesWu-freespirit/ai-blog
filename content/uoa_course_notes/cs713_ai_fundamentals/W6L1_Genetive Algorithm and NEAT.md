# Genetive Algorithm and NEAT

## Individuals and population

An individual is a candidate (often sub-optimal) solution to a problem - it may be represented by a neural network, a decision tree, or another model.

A population is a collection of such individuals, all sharing the same underlying representation or structure.

## Genes

Each individual’s configuration can be viewed as its set of genes. For example, in a neural network, the genes correspond to its weights.

## Crossover

Crossover is the process of combining two individuals to produce hybrid offspring (typically two child models).

Suppose we can flatten the genes of two individuals $A, B$ into 1D vectors, then there are three primary ways of crossover:

- **Single-point crossover**: Pick a random index along the vector and split both individuals at that point. The first segment of $A$ is concatenated with the second segment of $B$, and the first segment of $B$ is concatenated with the second segment of $A$.
- **multi-point crossover**: Make several cuts and reassemble the parts, like shuffling two decks cards.
- **uniform crossover**: at every single index, the gene is selected randomly from $A$ or $B$.

Some individuals can be passed to the next generation directly if its performance is good enough.

## Mutation

If **Crossover** is about combining the best of what already exists, **Mutation** is about introducing brand-new ideas, adding diversity and randomness.

### Meaning

- introduce randomness. Mutation prevents the model stucks at local optimum.
- discovery of new traits: By altering genes to values not present in the parent generation, mutation ensures the model can explore possibilities beyond simple combination of existing traits.

### Approches

**Gaussian mutation**

Each feature of the offspring has a low probability of undergoing mutation. When selected, a small amount of Gaussian noise is added to the value.

**Random mutation**

Similar to Gaussian mutation, only a very small proportion of features are selected, and they are replaced by a reasonable random value (eg. flip bit if binary, choose another category if categorical, generate a valid number for numerics)



## NEAT algorithm

Description: NEAT is a specific GA approach creating neural networks with small numbers of nodes.

### Operations

**add connection**

Build a new connection between two existing nodes(can be the same nodes, then a self-loop is generated). A connection may connect a node with another one whose outputs flows into it, forming a loop. Such recurrent connection enables the model to remember the past information - current output can depend on its previous internal state.

**insert node**

Choose an existing edge $(a,b)$, disable it, add a new node $c$ as intermedia connecting two ends, forming two new connections $(a,c)$ and $(c,b)$, where $(a,c)$ has weight = 1 and $(c,b)$ inherits the weight from $(a,b)$. In this way, the new model has the same initial performance as the pre-mutation individual.

### innovation number

An **innovation number** is used to uniquely mark each connection and is required whenever a new edge is built. For instance,

- "add connection" operation: one new ID is required. 
- "insert node" operation: two new IDs are needed to represent the two new edges created. 

A **global counter** is used to generate these numbers sequentially, ensuring that every new discovery is logged in the order it appeared.

These innovation numbers are used to distinguish connections between different individuals in the population. Two connections are considered identical **if they have the same innovation number**, signifying they share a common historical origin. Because of this, a new number is only generated for a truly new discovery. 

With the aid of a global registry - which records the correspondence between specific node pairings and their assigned IDs - you may get an old number back if you link two nodes that have already been connected by another individual **in the same generation**. Such registry is erased for each generation! In other words, building a connection between the same nodes but in different generations is considered a different operation and will be granted different IDs. 

## Crossover

> When crossing over, the genes in both genomes with the same innovation numbers are lined up. These genes are called matching genes. Genes that do not match are either disjoint or excess, depending on whether they occur within or outside the range of the other parent’s innovation numbers. They represent structure that is not present in the other genome. In composing the offspring, genes are randomly chosen from either parent at matching genes, whereas all excess or disjoint genes are always included from the more fit parent.  
>
> -- Stanley, K. O., & Miikkulainen, R. (2002). Evolving neural networks through augmenting topologies. *Evolutionary Computation*, *10*(2), 99–127. https://direct.mit.edu/evco/article-abstract/10/2/99/1123/Evolving-Neural-Networks-through-Augmenting?redirectedFrom=fulltext

When we crossover two individuals, based on their innovation numbers, we can easily divide their genes into two groups:

- matching genes. **Attention**: a pair of matching genes only imply the same connections but their weights may still be different. 
- disjoint or excess genes

<img src="./pics/NEAT_crossover.png" alt="NEAT_crossover" style="zoom:70%;" />

When composing the offsprint, for matching genes, we randomly choose from either parent; for not-matching genes, we only take genes from the parent with higher fitness scores; if the parent have the same scores, then do randomly pick for each slot. 

-   Q: In the NEAT algorithm's crossover phase, we align genes using innovation numbers. Matching genes are chosen randomly, while mismatched (disjoint/excess) genes are inherited from the fitter parent. Is this understanding correct? Also, what happens if a connection is disabled in Parent A (higher fitness) but active in Parent B? Do they still match? If the offspring inherits Parent B's active connection and Parent A's mismatched intermediate nodes, it ends up with both a direct and an indirect path. Is this structurally valid?
- A: Yes, your overall understanding of the crossover mechanism is exactly right.
  Regarding your specific scenario, the resulting structure is completely valid:
  - **They still match:** Innovation numbers track a gene's historical origin, not its active or disabled status. The genes will align during crossover.
  - **Inheriting the active state:** While NEAT has rules that favor keeping a gene disabled if it was disabled in either parent, there is still a chance the offspring inherits the active state from Parent B.
  - **Parallel paths are functional:** Having both a direct connection and an intermediate path is perfectly okay. Structurally, it functions similarly to a **skip connection** (or residual connection) in modern deep learning. The direct connection preserves the original behavior that helped the parent survive, while the newly inherited intermediate nodes allow the network to safely test complex new transformations.

## Speciation

Adding nodes and connections usually initially decreases the fitness of the network, they have little hope of surviving more than one generation even though the innovations they represent might be crucial towards solving the task in the long run. 

The solution is to protect innovation by **speciating** the population - grouping similar individuals into species. New structures compete only within their own niches. this gives them a grace period to improve.

### Distance equation

$$
\delta=c1\frac{E}{N} +c2\frac{D}{N}+c_3\bar{W}
$$

where c1, c2 and c3 are tunable parameters.

$E$ stands for excess counts, and $D$ stands for disjoint counts. $\bar{W}$ is the average of weight differences of matching genes. $N$ is the number of genes in the larger genome.

---

Individuals born are matched into a species based on distance, or it may become a species by itself.

The average fitness scores over a group is used to represent the fitness of the species. Such value determines the breeding quota. (similar to stratefied sampling!)

