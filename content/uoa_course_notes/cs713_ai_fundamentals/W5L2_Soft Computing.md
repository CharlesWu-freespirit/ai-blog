# Reading Notes 9: Soft Computing

## soft computing

Definition: A family of methods explictly deal with uncertainty, paritial truth, inaccuracy and approximation.

Classic examples:

- Fuzzy Logic
- Bayesian Methods
- Neural Networks
- Genetic / Evolutionary Algorithms
- Decision Trees / Random Forest

## Fuzzy Logic

The concept itself is vague, such as the definition of hot, high, heavy. It concerns **degree of membership**, or **intensities** of the concepts which are usually **subjective**.

### Membership function

Unlike 0-1 function, which gives a definite True-False answer, a membership function describes the degree or intensity of the concept: how tall a man is, how hot the water is. For instance:
$$
\mu_{Tall}(183) = 0.6
$$

### Computation rules

$$
A \land B = min(A,B)
$$

$$
A \lor B = max(A,B)
$$

Implication:
$$
A \to B = max(1-A,B)
$$
This definition of implication yields:
$$
0.5 \to 0 = 0.5
$$
which is problematic.

**Godel implication**
$$
A \to B =
\begin{cases}
1 & \text{if } A \le B \\
B & \text{otherwise}
\end{cases}
$$

### Application

- control system: antopilot for airplanes, ships, auto-transmissions, ABS (anti-lock braking systems)
- conusmer devices: washing machines, vacuum cleaners, refrigerators
- decision support: combining **expert rules with imprecise concepts**

## Bayesian Reasoning

Basic theorem:
$$
P(H \mid e) = \frac{P(e \mid H)P(H)}{P(e)}
$$
**H**: hypothesis, **e**: observation (sample)

In a classification problem, given an input x with n features (dimensions)
$$
x = (x_1, x_2, ..., x_n)
$$
according to Bayes' theorem, we need to find a class c that maximizes:
$$
P(C=c \mid x) = \frac{P(C=c)P(x\mid C=c)}{P(x)}
$$
Since P(x) stays the same for all categories in C, we only need to focus on the numerator.

**naive Bayes assumption** 

all features are **conditionally independent given the class**, which means:
$$
P(x \mid C=c) = \prod_i P(x_i \mid C = c)
$$
where xi is the feature at position i.

Since maximizing the numerator is equivalent to maximizing log(numerator), our target becomes:
$$
argmax_{c}{\{\log P(C=c) + \sum_{i=1}^{n} \log P(x_i \mid C=c)\}}
$$
Log-score avoids numerical underflow caused by multiplication, making each feature's contribution easier to interpret. It also simplifies the computation, making it scalable and serving as a baseline for text tasks.

**why it works despite of its naiveness**

- Classification is about Ranking, not Probability
-   Dependencies Can Cancel Out

**drawbacks of naive Bayes**

In real life, features are almost never independent. For instance, in a spam detection system, “free” and “win” are highly correlated, but naive Bayes counts them separately, **double-counting evidence** for spam.

## Fuzzy Logic VS Naive Bayes

- fuzzy logic deals with **vague and concepts** and the output is **a degree**, while naive bayes deals with **uncertainty over discrete classes** and output is **probability distribution**.
- fuzzy logic typically takes in expert rules or liguistic variables, while naive bayes takes in labelled data and feature counts.