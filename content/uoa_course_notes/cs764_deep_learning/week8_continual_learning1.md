# Multi-Task, Auxilary and Meta-Learning

## Three kinds of continual learning

- multi-task learning: one model, many tasks, all the data available at once
- auxiliary learning: train on helper tasks only to make one task better
- meta-learning: learning how to learn - adapting to a new task from a few examples



## four approaches 

|                                          | all data available at once | task comes one by one |
| ---------------------------------------- | -------------------------- | --------------------- |
| every task  must work fine               | multi-task learning        | continual learning    |
| only fast adaptation to new task matters | meta-learning              | plain fine-tuning     |

## Multi-task learning

### Parameter sharing

![shard_soft_sharing](./pics/shard_soft_sharing.png)

- hard sharing: multiple prediction heads shares the same backbone, so there is only one set of weights for all three branches. The assumption is prediction heads should have similar functions.
- soft sharing: multiple sets of weights for different tasks, yet their weights are constrained be close to each other by adding a $\mu \sum_{i\ne j}\|\theta_i-\theta_j\|^2$ loss, the larger the $\mu$, the stronger the constraint

### Cross-stitch

$$
\tilde{h_A}=\alpha_{AA}h_A + \alpha_{AB}h_B\\
\tilde{h_B}=\alpha_{BA}h_A + \alpha_{BB}h_B
$$

$h_A$: task A's features at this hidden layer

$\tilde{h_A}$: what is finally sent to the next layer

$\alpha$: four sets of learned weights per layer



If $\alpha_{AB}=\alpha_{BA}=0$, there is no sharing, its basically two separate models

If four $\alpha$ are the same, then its hard sharing



### Why do we share parameters?

- positive transfer, weights learned from one task can help improve the performance on another similar task 
- regularisation: features are shared by multiple tasks, so they are less likely to learn the noise of a certain task, reducing overfitting
- efficiency: less parameters, reduce both training and inference time



However, there can be drawbacks:

- negative transfer
- gredient conflict
- task imbalance

### Task imbalance counter

can be countered by applying scaling hyperparameters to the loss for different tasks:
$$
L(\theta)=\sum_{i=1}^n \lambda_i L_i(\theta)
$$
But how to choose the hyperparameter is a difficult, instead, we can learn this $\lambda$ using backprop:
$$
L(\theta,\sigma)=\sum_{i=1}^n\frac{1}{2\sigma_i^2}L_i(\theta)+log\sigma_i
$$
$\sigma_i$ tells how noisy the model judges task $i$'s labels to be:

- a task the model cannot fit get a large $\sigma_i$, leading to a small $\lambda_i$. It turns itself down

### fix gradient conflict

PCGrad: projecting conflicting gradients projects one gradient onto the plane orthogonal to the other, dropping the conflicting part before the update

 

## Auxiliary Learning

focus only on improving the performance of the main task. So compared with multi-task learning, where multiple tasks are evaluated at training and test phase, auxiliary learning mainly focus on loss of main task during training and ignore other tasks performance completely at test.



the loss function is just pushing main task out from (2):
$$
L=L_{main}+\sum_i \lambda_iL_{aux}^{(i)}
$$
MAXL - mata auxiliary learning. A second network invents the finer labels, rewarded for one thing only: did base label get better



## Meta-learning

 Train a model on small task at a time, drawn from thousands. It is test on data **never seen**, but the model is offered a few examples first before prediction. Multi-task wants every task solved, yet meta-learning wants the next task solved fast. 



An example is to average each class's few examples into representative and when given a new sample, classify it the the nearest representative