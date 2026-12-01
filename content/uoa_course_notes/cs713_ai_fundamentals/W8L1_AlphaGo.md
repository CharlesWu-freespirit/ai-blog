# Alpha Go

Brute-force calculate every possible move in Go is mathematically impossible, so AlphaGo leverages policy network, value network and Monte Carlo Tree Search to do space search.



## Policy Network

This network takes in a board state and outputs a probability distribution (what will a human professional play next) over all legal moves, serving as a filter to narrow down the search space.



## Training steps

- supervised learning, aimining to predict the next human expert movement
- reinforcement learnining by playing with itself, aiming to maximize the wining rate

## Value Network

This network takes in a board state and returns a single number - an estimated winning rate, serving like a heuristic estimation function.



## Training steps

Reinforcement learning: self-play, maximing the accuracy of prediction of win or loss

## Monte Carlo Tree Search(Upper confidence trees)

Definition: A leaf node is a node with at least one unvisited child node. 

The algorithm follows these steps, for each iteration:

1. set current node = root

2. check if current node is a leaf node

   a. if yes, pick one valid move, based on which a new child node is generated. Set current node to this child node and go to step 3.

   b. if no, compute the UCB for each child node and set current node to the node with highest UCB value, go to step 2.

3. estimate the win/value score $W$ of the current node. In classic setting, a rollout is run, while in alphaGo, the value network is also used to generate a heuristic score.

4. update the visit counts and win scores for this node and all nodes from root to this one.

### UCB (Upper Confidence Bound applied to Trees)

The formula of UCB is: 
$$
UCT=\frac{W}{N} + c*\sqrt{\frac{ln N_p}{N}}
$$
where $\frac{W}{N}$ is the wining rate, $N_p$ is the number of visits to its parent node, and N is the visit count to this node; $c$ is a hyperparameter.  

This formula takes into consideration a combination of exploitation(the first term) and exploration(the second term), balancing the choice between high wining rate branches and uncertain branches.