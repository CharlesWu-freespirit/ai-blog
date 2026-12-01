# Week 2 - NN and DNN

## Multiple Layer Perceptrons

**Theorem of the Universla Function Approximators**

a two-layer (1 hidden layer + 1 output layer) network with a sufficient number of neurons can approximate any continous function to any desired accuracy.

## cross entrophy + softmax

In a multi-class classification problem, we often add a softmax layer at the end of the network to generate probability.

<img src="./pics/image-20260315115635085.png" alt="image-20260315115635085" style="zoom:45%;" /> 

This combination is almost always used in a multiclass classification problem. One of the advantages is that it makes gradient computation much easier.

**Conclusion**

For target class, say `i`, the gradient of Zi is: 
$$
\frac{\partial L}{\partial z_i}=\ p_i-1
$$
And for non-target class, say  `j`, the gradient of Zj is:
$$
\frac{\partial L}{\partial z_j}=\ p_j
$$
**Proof**

The loss can be presented as:


$$
L=\ \frac{\operatorname{e}^{\operatorname{z}_i}}{\sum_{\operatorname{k}}\operatorname{e}^{\operatorname{}_k}}
$$

---

For target class:
$$
\frac{\partial L}{\partial\operatorname{z}_i}=\frac{\partial\operatorname{L}}{\partial\operatorname{p}_i}\cdot\frac{\partial\operatorname{p}_i}{\partial\operatorname{z}_i}
$$
where 
$$
\frac{\partial L}{\partial\operatorname{p}_i}=\frac{\partial\log_{\operatorname{p}_i}}{\partial\operatorname{p}_i}=-\frac{1}{\operatorname{p}_i}
$$
and
$$
\frac{\partial\operatorname{p}_i}{\partial\operatorname{z}_i}=\frac{\operatorname{e}^{\operatorname{z}_i}\cdot\Sigma\ -\operatorname{e}^{\operatorname{z}_i}\cdot\operatorname{e}^{\operatorname{z}_i}}{{(\Sigma)}^2}=\frac{\operatorname{e}^{\operatorname{z}_i}}{\Sigma}\cdot\frac{\Sigma-\operatorname{e}^{\operatorname{z}_i}}{\Sigma}=\operatorname{p}_i\cdot(1-\operatorname{p}_i)
$$
Thus, 
$$
\frac{\partial L}{\partial z_i}=-\frac{1}{\operatorname{p}_i}\cdot\operatorname{p}_i\cdot(1-\operatorname{p}_i)=\operatorname{p}_i-1
$$

---

For non-target class:
$$
\frac{\partial\operatorname{p}_i}{\partial\operatorname{z}_i}=\frac{-\operatorname{e}^{\operatorname{z}_i}\cdot\operatorname{e}^{\operatorname{z}_j}}{\Sigma\cdot\Sigma}=-\operatorname{p}_i\cdot\operatorname{p}_j
$$
Combine (3) (4) (5) (8) we have:
$$
\frac{\partial L}{\partial z_j}=\ p_j
$$

## Metrics

### Classification

---

For each binary-class classification problem, we can generate a confusion matrix:

| Predication \ ground truth | Positive | Negative |
| -------------------------- | -------- | -------- |
| Positive                   | TP       | FP       |
| Negative                   | FN       | TN       |

There are four metrics:

**Accuracy **measures the total number of correct classifications over the totla number of instances, and is a global measure of performance

$$
Accuracy = \frac{TP+TN}{TP+TN+FP+FN}
$$

**Recall(sensitivity)** measures how many positive cases are detected
$$
Recall = \frac{TP}{TP+FN}
$$
**Precision** measures the percentage of the correct cases among predicated positive cases
$$
Precision = \frac{TP}{TP+FP}
$$
**F1 Score** is a general metric based on precision and recall
$$
F1 Score = \frac{2*Recall*Precision}{Recall+Precision}
$$

- High precision, low recall - the model is being overcautious, too careful to classify a sample as positive
- Low precision, high recall - the model is being too sensitive, tend to classify too many samples as positive
- Low precision, low recall, high accuracy - data imbalance, too many negative and too few positive samples



---

For multi-class problem, we may:

- Build one confusion matrix per class (one against all)

- Build a multi-class confusion matrix

- Usually, precision and recall are calculated for each individual class.

- They can be aggregated using the average recall and precision over all classes.

But in production, we use cross-entrophy more.

### Regression

`MSE`,  `MAE`, `RMSE` can be used.

MSE is sensitive to outliers as it squares the difference between the predicted and target value

Huber loss function:
$$
a = y_{truth} - y_{pred}
$$

$$
L_{\delta}(a)=
\begin{cases}
\frac{1}{2}a^2, & \text{for } |a|\le \delta,\\[6pt]
\delta\left(|a|-\frac{1}{2}\delta\right), & \text{otherwise.}
\end{cases}
$$
Huber loss combines both MSE and MAE - it uses L1 when the difference of predicted and truth value is small, and use L2 loss otherwise. It is less sensitive compared to MSE

### Classification

binary case:
$$
L(y,p) = -[y*log(p) + (1-y)*log(1-p)]
$$
multiple classes:
$$
L(Y, P) = -\sum_{i=1}^{C} y_i \cdot \log(p_i)
$$
Cross entropy is sensitive to class imbalance