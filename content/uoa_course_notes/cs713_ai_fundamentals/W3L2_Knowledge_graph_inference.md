# Knowledge graph building and inference

## Ontology

**conponents**:

- Concepts (classes)
- Instances (individuals)
- Relationship (properties): it can be **concept-leveled** or **instance-leveled**
- Constraints or rules: restrictions on relationship, for instance, a treatment must be associated with at least one disease

The key difference between knowledge graph and ontology is: 

- Ontology can build relationships among both **concepts** and **instances** 

- KG(RDF) can only build relationships among **instances**

## Knowledge Graph (OWL)

Combining **RDF-based KG** and **ontology**, we have **OWL-based KG**(web ontology language)

You may consider **RDF-based KG** is the storage system, which records instance-leveled, concrete relationships in triples such as
$$
(Charles,hate,assignments)\\
(Charles,speak,English)
$$
**OWL** is an extra layer built upon RDF, introducing concept-level relationships, constraints and instance-belong-to-class relationships. 

For example, OWL enable us to add

 **instance-belong-to-class relationship**:

>  Charles is an instance of student.

where 

- Charles is the concrete instance and student is the class

**subclass relationship** (a special kind of concept-to-concept relationship):

> Student is subclass of Person

where

- Students is a derived class(concept) and Person is its super class(concept)

**concept-to-concept relationship**

> Person need Food

where 

- Person and Food are two concepts

Combing all these we can derive:

> Charles need Food

## construct KG

1. Apart from stuctured and semi-structured data, we may apply:

- Named Entity Recognition (NER)
- Relation Extraction (RE)

over unstructured data such as text to obtain information.

2. merge duplicates
3. store data in graph database

## KG Inference

Generating new relationships.

## KG embedding

KG embedding is the process of converting entities and relations into continous vector representations. It converts symbolic knowledge to numbers that can be used in machine learning. 

Through training(**representation learning**), the embedded vectors get modified and eventually can be used to predict missing links, validate facts, and reason over structured knowledge.

### Translational models

#### TransE

Given a triple $(h,r,t)$, we aim to learn an embedding such that:
$$
e(h)+e(r)=e(t)
$$
In other words, we hope the sum of the vector for $h$ and $r$ is close to the vector for $t$

We define **scoring function or energy function** $f$:
$$
f(h,r,t)=||h+r-t||_{L1/L2}
$$
where
$$
||x||_{L1}=\sum_{i=1}^{d} |x_i|\ \\
||x||_{L2}=\sqrt{\sum_{i=1}^{d} x_i^2}\
$$
This value indicates the unlikeliness of a triple - we hope to:

- minimize the score for a right relation $(h,r,t)$
- maximize the score for a wrong relation $(h',r,t')$

Combining these two, we define our loss function:
$$
\sum_{(h,r,t) \in S} \sum_{(h',r,t') \in S'} relu \left(\gamma + f(h, r, t) - f(h', r, t') \right)
$$
Where $\gamma$ is a hyperparameter.

#### Problem of TransE

Fail to hanle 1-to-N, N-to-1, N-to-N relationship

For instance, 
$$
(Charles,like,chocolate)\\
(Charles,like,steak)
$$
according to the terminology of TransE
$$
e(chocolate)=e(Charles) + e(like)=e(steak)
$$
It forces chocolate to have the same embedding as steak, this is a loss of distinctiveness among entities.



#### TransH

To fix the problem in TransE, TransH add a norm vector $n_r$ to every relation. This vector projects head and tail to a hyperplane:
$$
h_{\perp} = h - n_r^\top h n_r \\
t_{\perp} = t - n_r^\top t n_r
$$
so the scoring function becomes:
$$
f(h,r,t)=||h_{\perp}+r-t_{\perp}||_{L1/L2}
$$
This solves the 1-to-N, N-to-1, N-to-N relation problem.

Other version of embeding includes: TransR and ComplEx.
