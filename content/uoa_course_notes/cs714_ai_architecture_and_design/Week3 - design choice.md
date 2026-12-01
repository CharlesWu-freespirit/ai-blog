# Week 3 - Design Choice

## activation function should be non-linear

If we only used a linear activation function, no matter how many layers of neurons are there, the network is as simple as a single layered linear model. The proof is as follows:

The output of the neurons at l-th layer can be written as:
$$
y^{\left(l\right)}=f\left(z^{\left(l\right)}\right)=f\left(W^{\left(l\right)}y^{\left(l-1\right)}\right)
$$
Since the activation function `f` is linear, the above equation can be further written as:
$$
y^{(l)}=k^{(l)}W^{(l)}y^{(l-1)}+b^{(l)}
$$
For a m-layered network, the final output can therefore be repsented as:
$$
y\ =k^{(m)}W^{(m)}(k^{(m-1)}W^{(m-1)}(\ldots)+b^{(m-1)})\ +\ b^{(m)}
$$

$$
y\ =(\prod_{i=1}^{m}{k^{(i)}W^{(i)}})x\ +\ b
$$

where `b` is a polynomial unrelated to x.

In conclusion, if the activation function is linear, the multi-layered network reduces to a single layer.

## characteristics of a good activation function

- nonlinear
- can solve gradient vanishing
- Zero-centered (see below)
- computational inexpensive
- defferentiable

## zig-zag problem in training

First, we look at the derivative of the Loss *L* with respect to a weight *Wi*. Using the chain rule:
$$
\frac{\partial L}{\partial w_i}=\frac{\partial L}{\partial f}\cdot\frac{\partial f}{\partial z}\cdot x_i
$$


The part before xi is shared by **all** weights in that neuron for a single update, where *xi*: This is the input.

For a layer, if each dimension of the inputs vector x is **positive**, then the sign of the gradient for every single weight is determined entirely by that shared first term.

- If the shared term is positive, **all** gradients are positive.
- If the shared term is negative, **all** gradients are negative.

As a result, You can only move all weights up together, or all weights down together. Image a neuron with only two weights, w1, w2, you cannot move *w*1 up and *w*2 down in the same step.

Assume the "optimal" direction you need to go is Southeast (meaning w1 should increase and w2 should decrease). 

1. **Step 1:** You can't go Southeast directly because that requires mixed signs.
2. **Step 2:** The optimizer has to "compromise." It might go purely South (all negative update) then purely East (all positive update).
3. **Step 3:** By oscillating between these "allowed" quadrants, which forms a zig-zag pattern.

Zig-zag is a waste of time and should be avoided if possible.

## ReLU function

- less computational expensive compared to sigmoid and tanh for its simpler mathematical operations
- not prone to graident vanishing, faster training
- not-zero centered, can cause zig-zag problem. But in practice, it is used with batch normalization, mitigating this problem
- Dying relu problem: a neuron has its weights set to always output negative numbers(could be caused by bad initialization), then it receives zero gradients, and its weights cannot be updated. If too many neuron dies, the learning stopped. Batch normalization can also help avoid this.

## output layer activation function

- multi-class single-label classification: **softmax**
- Multi-class multi-label problem: **sigmoid**
- Binary-classification problem: **sigmoid**
- Regression problem: **linear**

## weight initialization

DO NOT initialize weight symmetrically, namely, using constants, otherwise  all neurons receive the same derivatives for every sample and a layer is as effective as a single neuron.

If layer has the same number of inputs and outputs, then:

- Xavier (Glorot) initialization is recommended if the activation function is  **sigmoid**
- He(Kaiming) is recommended for **Relu**

## regularization techniques

> “Regularization is any modification we make to a learning algorithm that is intended to reduce its generalization error but not its training error.”
>
> Deep learning, 5.2.2, p.117

### L1 / L2 regularization

L1 regularization:
$$
Loss\ =\ Error(y,\ \hat{y})\ +\ \lambda\sum_{i=1}^{N}\left|w_i\right|
$$
L2 regularization:
$$
Loss\ =\ Error(y,\ \hat{y})\ +\ \lambda\sum_{i=1}^{N}w_i^2
$$
Large weights are characteristic of complex models, can be a sign of over-specialized network(overfitting) and make the network unstable (senstivie to noise)

Regluarization penalizes large weight values, but it limits the NN power to model non-linearities. 

- L2 penalizes large weights more, leading to less sparsity
- L1 penalize all weights evenly, leanind to more sparsity

### drop out(hidden/input layer)

for input layer: p = 0 - 0.2

for hidden layer: p = 0.2 - 0.5

The network should not rely too much on specific neurons, encouraging spreading out the weights. Drop out sets the output of a neuron to be zero based on a given probability.

## batch normalization

It is usually done between a linear layer and its activation layer.

For instance, Linear -> BN -> Relu.

Given a input matrix X having n rows, calculate means and variance for each column `c`:
$$
\mu_c = \frac{\sum_{i=1}^{n}x_{i,c}}{n}
$$

$$
\sigma_c=\sqrt{\frac{1}{n}\sum_{i=1}^n (x_{i,c}-\mu_c)^2}
$$
We apply the following transformation for each column:
$$
x_{norm} = \frac{x-\mu}{\sqrt{\sigma^2 + \epsilon}}
$$
Finally, scale the x_norm using two learnable parameters:
$$
x_{bn}=\gamma*x_{norm} + \beta
$$
So, a BN layer has 2 * C learnable parameters, where C stands for the number of columns

## advanced optimizers

### Gradient Momentum

We keep a momentum v and update it every batch
$$
v_{t+1}=\beta*v_{t} + (1-\beta)*g_t
$$
Then we use this updated momentum to update weights:
$$
w_{t+1}=w_{t}-\alpha*v_{t+1}
$$
Empirically, we have $\beta$ = 0.9, the larger beta is, the longer memory the momentum contains. You can think the memory length is:
$$
\frac{1}{1-\beta}
$$

### AdaGrad

Why must we use the same learning rate for each weights?

- Adapts the learning rate for each weight
- Reduces learning rate for high gradients and increase learning rate for low gradients

We keep a summary of squared gradient sum for each weight:
$$
v_t = v_{t-1} + g_t^2
$$
And we use it to counter weights which often receive high gradients:
$$
w_{t+1}=w_t-\frac{\alpha}{\sqrt{v_t+\epsilon}}*g_t
$$
The problem is that, since vt is monotonically increasing, as time goes up, the weight update shrinks to zero

### RMSProp

Fix the monotonically increasing denominator problem of adaGrad:
$$
v_t = \beta * v_{t-1} + (1-\beta) * g_t^2
$$
by introducing a decay factor beta, emprically it is 0.9

### Adam

- it combines momentum and rmsprop
- do not allign well with L2 regularization





