# Week 4

## Trustworthiness

definition from Cristoph Kelp and Mona Simion:

> a disposition to fulfill one's obligations

According to AI Forum, Trustworthy AI means:

- Fairness, justice
- Reliability, security, privacy
- Transparency
- Human oversight, accountability
- Wellbeing

Combining these two notions, truthworthy AI is AI that can always fullfill its obligations of fairness, justice...



## Discrimination and Bias

### harms caused by discriminatory AI

- exclusionary practices and exclusionary experiences for minority groups: handsoap dispensers cannot recognize hands with dark skin
- misrepresentation and misdenification of individuals: the system categorize people in incorrect or discriminatory  categories (old system)
- diminishment of autonomy: AI manipulates behaviors
- discriminatory bias in model
- lack of meaningful consent for participation in these systems:  sometimes people are coerced to accept certain terms of service

## Cathy O'Neil's opinion towards algorithms

Cathy O'Neil: 

> An algorithm is an opinion embedded in math... algorithms make things work for builders of the algorithms.

She proposes three criteria to evalute if a model is problematic:

- opacity: is the model opaque or even invisible (blackbox)
- damage: does the model work against the subject's interests? is it intentionlly or unintentionally unfair? does it damage or destroy lives?
- scale: does the model have the capacity to grow exponentially? can it scale?

### What is "bias" in the context of data science ethics

A model is **biased** when one or more groups are systematically harmed by the predictions made by the model. This can occur if groups are differentiated unjustly.



One of the most common cause of bias is that the training dat is unbalanced - some groups or categories are underrepresented 



### An interesting idea: algorithm sometimes need to discriminate between groups to be fair

Historically, engineers tried to achieve fairness by simply deleting sensitive attributes(difference-blindness). In contrast, Angelina Wang mentioned in paper "Fairness through Difference Awareness: Measuring Desired Group Discrimination in LLMs" that sometimes, "group difference awareness matters", particularly to identify harmful stereotypes to act objectively. (difference-awareness)

> making assumptions which align with stereotypes is more harmful than making assumptions which do not

### What is the model focusing

During covid-19, a model is trained to recognize affected people from healthy people using chest X-ray scan. The scientist found that the model is focusing the ratio or scale of the scan, which is an indication of a certain X-ray machine used in a certain area, where the affecting rate is high.