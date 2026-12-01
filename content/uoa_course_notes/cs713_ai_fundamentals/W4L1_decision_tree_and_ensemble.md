# Decision Tree and Ensemble

## Two kinds

- **classification tree** ouptuts descrete values and leaf value is typically set to the most common class in it
- **regression tree** outputs continous values and leaf value is set to mean of the values in it

## construct a decision tree

### general process

Use different strategy to split a node into two and check if the new nodes meet certain criteria, if not, we recursively split them until no split is required.

### split strategy

#### entropy

$$
H(X)=-\sum_{x_i\in X} p(x_i) log_2{p(x_i)}\
$$

entrophy measures the level of chaos or average uncertainty in a set. Higher entropy indicates a greater degree of randomness or disorder within a dataset. Conversely, lower entropy signifies a more ordered system, suggesting that the data follows a predictable structure or contains discernible patterns.

Intuitively, higher entropy indicates a balanced or uniform distribution across classes in a set, while low entropy indicates an unbalanced or skewed data distribution.

#### conditional entropy

The lower the conditional entropy, the higher correspondance the condition have over label.

- $H(Y|X)=0$ indicates $X\ is\ Y$

- $H(Y|X)=H(Y)$ indicates $X$ is competely useless as a dividing condition

<img src="./pics/conditional_entropy.png" alt="image-20260426104535942" style="zoom:100%;" />

To compute $H(Y|X)$:
$$
\begin{align*}
H(Y|X=raining)
& = -P(cloudy|raining)log_2 P(cloudy|raining) \\
& -P(not\_cloudy|raining)log_2 P(not\_cloudy|raining) \\
& = \frac{24}{25}log_2 \frac{24}{25}-\frac{1}{25}log_2 \frac{1}{25} \\
& =0.242
\end{align*}
$$

$$
\begin{align*}
H(Y|X=not\_raining)
& = -P(cloudy|not\_raining)log_2 P(cloudy|not\_raining) \\
& -P(not\_cloudy|not\_raining)log_2 P(not\_cloudy|not\_raining) \\
& = \frac{25}{75}log_2 \frac{25}{75}-\frac{50}{75}log_2 \frac{50}{75} \\
& =0.918
\end{align*}
$$

$$
\begin{align*}
H(Y|X)
& =p(raining)H(Y|X=raining)\\
& +p(not\_raining)H(Y|X=not\_raining)\\
& = \frac{25}{100}*0.242+\frac{75}{100}*0.918 \\
& = 0.749

\end{align*}
$$

#### useful property

$$
H(X,Y)=H(X|Y)+H(Y)=H(Y|X)+H(X)\\
H(Y|X)\le H(Y)
$$



#### information gain

Assume the target is $Y$, after a split according to some condition $X$, we can compute information gain with:
$$
IG(Y|X)=H(Y)-H(Y|X)
$$
The larger the value, the more meainingful the cut is, the extreme cases are:

- If $IG(Y|X)=0$, then $X$ is completely independent of $Y$ and such cut is meaningless
- If $IG(Y|X)=H(Y)$, then $H(Y|X)=0$, meaning $X\ is\ Y$

#### Other Algorithms

ID3: multiway-tree, greedy split using information gain, pruning 

C4.5: multiway-tree, updated ID3, allow features to be numerics (numerics are partitioned into intervals and therefore converted to categories). Convert a decision tree into if-then rules, based on which pruning is performed.

#### CART

Instead of computing cross entropy for each node and subnodes, **Gini Impurity** is calculated. **Cini Impurity**, as its name suggests, is similar to cross entropy, descirbing the level of randomness of a dataset. The higher the value is, the more chaos the dataset is.

For a single node:
$$
Gini(N)=1-\sum_{i=1}^k p_i^2
$$
 Similar to maximizing **information gain**, in CART, we maximizing **Gini reduction**:
$$
\Delta Gini= Gini_{root} - Gini_{split} \\
Gini_{split}= \frac{n_1}{n} Gini_{D1} + \frac{n_2}{n}Gini_{D2}
$$
In fact, the only difference between the cross-entropy approach and Gini is the formula to compute the chaos level of a node, other steps are identical. 

In practice, Gini and Entropy usually lead to the same tree structure, but since Gini does not contain log calculation, it is computational less expensive.

#### limitation of a single tree

- exponentially less data at lower levels
- large tree can overfit
- greedy algorithm may not find the global optimum

## Ensembles

Use multiple predictors and combine their predictions to achieve better performance. These models must differ from each other: using different algorithm, different hyperparameters, trained on different sets, etc.

### Bagging

Split the training set into several random subsets, based on each of which a model is trained. When predicting, all models generate their own outputs, which are combined to get a final verdict. 

Since dividing the training set into non-overlapping subsets is too demanding, and is a waste of data, we employ **boostrap aggregation**.

Boostrap aggregation generates subsets **with replacement**, so in a single set, there might be duplicates and between two sets, there might be overlaps.

### Random forest

With bagging, we may train several decision trees on multiple datasets, but these trees can be highly similar in that the **dominant features** can be the same in different sub-datasets and that we use **greedy approach** to train a tree. A solution to this problem is to use **feature bagging**, that is: a random subset of the features would be sampled for any given tree in the random forest, and a tree can only used the features provided. This reduces correlations among trees.



Random forest's advantages and weakness:

- **reduce variance**(overfitting) because it averages multiple predications 
- **increases bias** for each tree only sees a subset of the datasets and features.

### Boosting

Train classifiers **sequentially**, the next iteration focusing on misclassified samples in previous iterations, granting them more weights.

#### adaboost

1. initialize weights to all samples equally

2. train a weak classifier(decision stump) $h(x)$ to minimize the weighted error

3. compute coefficient for this classifier
   $$
   \alpha=\frac{1}{2}ln\frac{1-\epsilon}{\epsilon}
   $$

4. add the classifier weighted with $\alpha$ to current emsembled model
   $$
   H(x) \leftarrow H(x) + \alpha h(x)
   $$

5. update weights based on $\alpha$ and whether a sample has been correctly classified

For missclassified samples, their weights get larger:
$$
w_{new\_raw} = w_{old}*e^{\alpha}\\
= w_{old}*\sqrt{\frac{1-\epsilon}{\epsilon}}
$$
For correctly classified samples, their weights get smaller:
$$
w_{new\_raw} = w_{old}*e^{-\alpha}\\
= w_{old}*\sqrt{\frac{\epsilon}{1-\epsilon}}
$$

6. normalize all the weights so that they add up to 1:

$$
w_{new\_i}=\frac{w_{new\_raw\_i}}{\sum_i w_{new\_raw\_i}\ }
$$

7. check the stop criteria, if not meet, go to 2; otherwise output $sign(H(x))$

#### gradient boost

Core idea: **fit new models to the residual errors of previous models**

- Start with a simple model (e.g., predict the mean)
- Compute errors (residuals)
- Train a new tree to predict those residuals
- Add it to the model (with a learning rate)
- Repeat

Mathematically, it’s doing **gradient descent in function space**, minimizing a loss function.
