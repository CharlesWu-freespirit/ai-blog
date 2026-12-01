# Week 1 - data manipulation

## Validation set vs test test

Although we don’t train directly on the validation set, the model training process is guided by it - we use it to fine-tune hyperparameters and even for model selection. While training a model, we always attempt to achieve a better performance on the validation set. In that sense, validation set serves like a target the model strives for. In other words, the model  **"caters to"** this particular set, causing indirect overfitting.

The test set, one the other hand, is never touched until the very end. We evaluate the model on it once and only once. It is not something we optimize for during development, so it serves as the most objective yardstick for measuring the model’s true performance.

## Data imbalance and how to alleviate it

> Data imbalance happens when one or several classes/category are overrepresented (majority classes) in the data, while some other classes are underrepresented (minority classes).

### before training - stratified sampling

When split dataset into training set and test test, `stratified sampling` should be used to keep the similar data distribution. We usually stratify on the **target variable (label)**, which ensures class proportions stay consistent. In some special cases, we may stratify on an attribute strongly corresponds the label, say, median_income in California housing price dataset.

### during training

**Resample**

We do resampling **only on training set**, not on the validation set nor test set. 

- Upsampling: pick the samples of the minority class multiple times or generate new samples 
- Downsampling: skip some samples of the majority class. (Dangerous, because we may leave out import information)

**Use imbalance-aware metrics** 

such as `precision`, `recall`, `F1`

## Data cleaning procedure

Checklist: https://www.datacamp.com/blog/infographic-data-cleaning-checklist

**missing values / null values**

- Removing data: remove a whole row if too many atrribute values are missing; removing a column when most tuples miss this attribute 
- Imputation: use median, average, most frequent value (categorical data), etc to fill in the blanks. Using median is suggested when the distribution is **skewed**, since it is less sensitive to outliers than the average. Sometimes a model can be trained and used to estimate missing values based on other features

**identifying and removing outliers**

There are methods of detecting outliers, for instance, `Z-score`, `isolation foreset`, `one-class SVM`

**scaling and normalization**

Data nomalization and standardization are used to adjust the scale of numeric features, ensuring that no single variable dominates a machine learning model simply due to **its magnitude**. If features are on very different scales, the model may behave poorly or train very slowly.

Frequently used scalars: `min-max scalar`(normalization) , `standard scalar`(standardization)

Min-max scalar is more sensitive to outliers compared to standard scalar.

**encoding or embedding**

We should convert categorical data into numerics. One-hot encoding is useful when the number of categories is not too large, while embedding is favored for large vocabulary 
