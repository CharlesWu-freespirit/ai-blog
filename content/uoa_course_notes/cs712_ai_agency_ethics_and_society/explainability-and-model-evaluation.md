# Week 5

## Transparency and Explainability

### What is an explanation?

#### Deductive-nomological model

under this explaining model, three steps are involved:

- identify relevant laws of nature
- identify the the laws apply to the current conditions
- deduce 

#### Rejection to deductive-nomonlogical model

Scientists reject that there was a single respectable form of explanation. 



Firstly, when we are asking for an explanation, we are seeking for different aspects: who, what, when, where, not just why. For instance, mechanistic explanations answer "How does it work" questions. 



Secondly, explanations work at different levels. The needs for explanation depends on the context and the user. For example, when we ask: why is the bird black? The answer can be: it is a raven and ravens are black. We may dive deeper and talk why ravens are black from multiple angles: evolutionary explanation, genetic composisition, protein and pigments on features...



Thirdly, uncertainty and probability break the model. The model cannot account for the fuzzy logic or probable outcome.

 

#### There is no single satisfactory definition of explanation

There is a near consensus that AI has to be explainable, such as EU's _GDPR_, NZ's _Alkgorithm Charter_, but it’s not clear what an explanation is, and there probably isn’t a single satisfactory account.



### Why do we need an explanation?

 From technical perspective, we need to improve usability:

- calibrate trust: helping users know when to rely on the model
- debugging & validation: check if the model focuses on the right aspects of the input 
- review flawed decisions

From moral persepective

- To **recoginize moral agency of data subject(stakeholders)**: Explanations are central to the practice of giving reasons to one another; to recognising the moral agency of those with whom we engage.



## What an explanation looks like

- **Feature-based explanations** (e.g., highlighting pixels or tabular weights).
- **Example-based explanations** (counterfactuals, adversarial examples, and prototypes).
- **Feature visualization** (opening the black box layer-by-layer).

However, these are all technical explanations of the models. Are they really what users need? 



### Reliabilist epistemology

In philosophy, reliabilism roughly says:

> A belief counts as knowledge if it is produced by a reliable process.

In ordinary living, a physican trust the accuracy of a mercury thermometer not because he knows its internal mechanism but its reliability.



Recall that one reason for explanation is to respect the **moral agency** of the people affected by AI decisions. The traditional view is Respecting people requires explaining decisions. While Dare’s proposal is perhaps evidence of reliability is itself a form of respect.

And affected people may not actually need a mechanistic explanation. What they may really need is evidence that the system is **reliable**.



## Explainable AI (XAI)

### LIME - Local Interpretable Model-agnostic Explanations

The process is:

1. Start with the instance x you want to explain.
2. Generate many perturbed samples around x (often using random perturbations; for continuous features this may resemble Gaussian noise, but the exact method depends on the data type).
3. Use the original black-box model to obtain predictions for these perturbed samples.
4. Assign each sample a weight based on its similarity to x (closer samples receive higher weights).
5. Fit a simple interpretable model (typically sparse linear regression) to these weighted samples and their predicted labels.
6. Interpret the coefficients of the simple model as the explanation of why the black-box model made its prediction for x.

The interpretable simple model can be linear regression, logistic regression



### Aspects of Explainable AI

#### explainable models

liner regression, logistic regression, random forest

#### dimension reduction

Fewer features increase the interpretability of the model, especially when your selected features make sense to your audience. Some methods of reducing dimensions:

- Lasso regression
- correlation matrix
- greedy forward selection

#### data quality

knowning your data: 

- what fields are imputed, what imputation methods are used
- is the data outdated



### Performance Evaluation for AI

In a binary classification problem we have TP, TN, FP, FN:
$$
recall = sensitivity= \frac{TP}{TP+FN} \\
specificity = \frac{TN}{TN+FP} \\
positive\ predictive\ value = precision = \frac{TP}{TP+FP} \\
negative\ predictive\ value = \frac{TN}{TN+FN}
$$
We may use AUROC as a metric, but in reality, the area of interest is in the middle of the curve. An AI model owning a higher AUROC does not necessarily performs better in practice.





### metric is not everything

When training an AI model, we typically frame the objective as a mathematical optimization problem aimed at maximizing a metric or minimizing a loss. However, any single metric captures only a narrow dimension of performance, offering a one-sided perspective. Even when aggregating multiple metrics, the mathematical objective shifts toward optimizing for the best 'average' outcome. This frequently results in models that boast high theoretical scores but suffer from poor practical utility. For instance, in binary classification, we often rely on AUROC to evaluate performance, yet practical applications may only care about a specific region of the curve.



### report from vendor can be misleading

vendors will be very motivated to say their AI product works great and there are many tricks available:

- report accuracy when sensitivity and precision matter
- report result on training set
- report result on test set but the test set has different distribution from real practice
- avoid question of whether it improves things in the field
- demonstrate partial result
