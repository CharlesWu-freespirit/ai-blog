# Mining Social Networks 4

## Find the influential users

Problem definition:

> Given a social network $G=(V,E)$, find a seed-set $S$ of $k$ influential people in $V$ such that by targeting them we maximize the `inference spread`.

**Influence spread**: Select a seed $S$ from the node set $V$, the inference spread is the expected number of influenced users after propagation terminates.



We discuss three propagations models

- Linear Threshold Model
- Independent Cascade Model
- Mutually-exclusive Cascade Model

## Linear Threshold(LT) Model

Settings:

- each edge $(u,v)\in E$ has weight $b_{u,v}$

- edges leading to a node sums up at most to 1 (could be less than 1!)
  $$
  \forall v\in V, \sum_{(u,v)\in E}b_{u,v}\le1
  $$

Propagation:

- Select an intial set $S_0$ as the activation set $S_t=S_0$

- Randomly pick an activation threshold $\theta_v \sim U[0,1]$ for each node $v$

- For each time step

  - if a node $v$ receives enough weights from its activated neighbors, it becomes activated:
    $$
    S_{t+1}\leftarrow S_{t}\cup \{v\}\text{ if } \sum_{(u,v)\in E, u\in S}b_{u,v}>\theta_v
    $$

The process is really similar to BFS.

Propagation process ends when no new nodes are activated in a time step.

## Independent Cascade(IC) Model

Settings:

- each edge $(u,v)\in E$ has influence probability $0\le p_{u,v}\le 1$ 

Propagation:

- Select an initial set $S_0$ as the activation set $S_t=S_0$
- For each time step
  - Each newly activated node $u\in (S_t-S_{t-1})$ attemps to activate its unactivated neighbor $v$ with $p_{u,v}$ success rate. In other words, only the those nodes added to activation set at timestep $t-1$ can "wake up" its inactive neighbors at timestep $t$
  - Another way of putting it is that each node is used only once. After its attempts of propagating the news to all its unactivated neighbors, it no longer contributes in further time steps. In other words, each edge is used only once.

Propagation stops when no new nodes are added.

## Mutually-exclusive Cascade(MC) Model

Similar to Linear Threshold model, you just add up the probablity. (Not well explained in lecture)



