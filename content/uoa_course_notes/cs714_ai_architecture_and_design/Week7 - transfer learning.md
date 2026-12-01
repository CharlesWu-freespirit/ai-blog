# Transfer Learning

## what is transfer learning

When humans encounter a new task, we don't have to start from scratch. Instead, we use our previous experience to learn and adapt to that new task faster and more accurately. 



Similarly, Transfer Learning is a technique in which knowledge learned from a task is reused in order to boost performance on a related task.



## Domain & Task

Domain = feature space X and data distribution P(X)

- $X_s \neq X_t$: two sets of documents are described in different language
- $P(X_s) \neq P(X_t)$: two sets of documents of same language focus on different topics (food, movie, sport, news)

Task = labels and label distribution

- $y_s \neq y_t$: two labels become three labels
- $P_s(y|x) \neq P_t(y|x)$: source and target documents are very unbalanced regarding their labels

## Instance-based Transfer Learning

Some source domain labelled data are still useful for target domain. 

For instance, we can train a binary classfier to seperate source data from target data.

## Feature-basd Transfer Learning

learn a pair of mapping functions to map data respectively from the source and target domain to a **common feature space**, where the difference between domains can be reduced.



For instance, suppose you need to devise a model translating Spanish words to English words, and you only have a small dictionary (Spanish-to-English word mapping rules), then you can train embeddings for each language, linearly mapping one embedding to the other, maximing the similarity of pairs for known word mapping $<z_i, x_i>$. In mathematics, we need to find a mapping $W$:
$$
arg\ \underset{W}{min}\| \sum_{i=1}^nWz_i-x_i\|
$$
 Another algorithm is **minimizing the domain discrepancy**.

<img src="./pics/minimizing_domain_discrepancy.png" alt="image-20260622110607572" style="zoom:30%;" />

We use the same feature extractor, namely encoder, to map source domain data and target domain data into a common hyperspace, and try to minimize both the classification loss and MMD loss, where MMD loss is a measure of distributions of two sets. In this way, the classifier can be used to classify target data. 



## Model-based Transfer Learning

Assumption: source task and target task share some common knowledge in model level.



Common pratice is to take the encoder part of a task and attach dense layers to it for different tasks.



---

## model finetuning

If we finetune a model trained on source domain data using limited target domain data, the model is prune to overfitting. There are two ways to mitigate this issue.

### Conservation Learning

Conservation learning is used to avoid this problem by ensuring the difference between the new and the old models is not too large. It proposes several constraints:

- given the the same input data, the outputs of the old and new model should be close
- the parameters of the two models should be close (apply L2 norm)

### Layer Transfer

Copy weights from multiple layers from source model while leave others randomly initialized, and only train these layers.



The question is: which layer can be transferred? Different tasks have different answers:

- speech: copy the lsat few layers: (the first several layers are sensitive to acoustic features such as voice, but the later layers capture language features shared by different people)
- image: copy the first few layers (capture the basic information: edges, patterns, shapes)

## Domain-adversarial training (Different Domain, Same Task)

Same task but different domains and we don't have label for target data. 



First, we train a model on source task. Since there are large quantities of data, the performance should be good.



Then we use the encoder of the model to map target data into the hyperspace. So far, the distribution of these embeddings should be different from that generated from source data.



To make the distributions similar, we train a domain classifier to identify whether the input is from source domain or target domain given its encoded vector.



In a nutshell, in domain-adversarial training, there are three major components:

- feature extractor/ encoder, whose goal is to generate a vector representation of input
- label predictor, aiming to classify an input given its vector representation
- domain classifier, which try to distinguish source data from target data, in a way force the encoder to generate similar representations for these two sources

## Zero-shot learning

Classify images without having seen any samples from those categories during training. The goal is to generalize to new, unseen categories based on learned relationships and features.



The intuition is: if you want to classify a zebra, but the model never sees one, the model may still recognize it. Assume the model have seen a white horse, then it should have some understanding of "horse shape"; the model have seen tigers, so it understand "stripes"; seeing "panda" makes the model aware of "black and white creature"

## Few-shot learning

The model has a very limited number of new samples during the training phase. In other words, there is normal training set containg many samples and a small support setting containing very few samples with labels not presented in training set.



Instead of peredicting the label, the model learns similarity. it trains a similarity or distance function that put close samples of the same class and push away samples from different classes. During inference, we compute the similarity between the input and the samples in support set and classify it to the most similar category.

