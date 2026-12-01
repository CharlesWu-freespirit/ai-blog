# Continual Learning

## Three kinds of incremental 

Recall that in 713 we cover:

Each task may introduce new classes, domains or tasks.

• **Class**:

A distinct category or group that a data point is labelled as belonging to.

E.g. “Cat”, “Dog”, “Happy”, “Popular”, “Correct”

• **Domain**:

A feature space and marginal probability density function.

E.g. Sunny photos of pets, painting of pets, audio recording of pet.

• **Task**:

A label space and conditional probability density function.

E.g. Does the image contain a dog or a cat? How many dogs are in this image?



Task-incremental: **you are told which take the input belongs to** at test time, for instance, if task 1 is to classify cats and dogs, task 2 is to classify cows and sheep; then during inference time, the task is impossible to be "classify cats and sheep"



Class-incremental: you are told nothing. Must select from all labels it seens so far.



Domain-incremental: the labels never changes, but at different task, the input domain changes, say cartoon images of cats and dogs or realistic photos of them.



## Five methods to avoid catastrophic forgetting

- replay: record old sample data and use them in training
- regularization: 

### Regularization

**EWC**
$$
Loss = L_t(\theta)+\lambda \sum_j F_j(\theta_j-\theta_j^*)^2
$$
$\theta^*$ is the weights after previous tasks' training

$\theta$ is the weights after current tasks' training

$\lambda$ describes how much penalty we add for deviations in weights

$F_j$ is per-weight based, measuring its importance to previous task (Fisher matrix)



So this function tells: you can modify the weights not really important to previous task, but leave important ones close to their original value 



**LwF - learning without forgetting**

Keep the old weights and train on a new task to have a new set of weights, then use the old and new weights to process the data in new task, their output should be similar. In short, the old and new model should give similar output for data in new task. 



The bill: one extra forwards pass

### Replay

For every old task, keep a small buffer containing real examples, expecting the data in buffer has the same distribution as real data distribution

The bill: memory



We can also train a generator alongisde the model and make it generate old examples so that nothing real is kept. 

The bill: second model, and it inherits that model's mistake



### Optimization

**GEM**

Solve gradient conflict by tilt the new gradient until it no longer against the old task's gradient, therefore we must store examples of previous tasks' samples.



### Representation

If the embedding has too few dimension, it may not have the capacity to accomondate multiple task - it can only choose one and abadon another one. But larger representation can resolve the conflict.



### Architecture

parameters are specific for each task and do not share among them, but you will run out of usable parameters. Another way is to expand new parameters to the network.







