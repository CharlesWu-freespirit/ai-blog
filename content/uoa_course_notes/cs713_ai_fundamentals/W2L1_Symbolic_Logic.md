# W2L1_Symbolic Logic

## propositional logic

### Atomic propositions (atoms)

Similar to **terminals** in a parser, a atom is the smallest, not divisible element of propositional logic. Each atom can be mapped to either True or False through an **interpretation**.

### Interpretation

An interpretation $\pi$ is a function mapping **propositional formulas (sentence)** to ${True, False}$.

### material implication VS logical implication

Material implication is denoted as $\rightarrow$, and is a **logical connective (aka operators)** just like $\land, \lor, \lnot$ . It connects two formulae to create a new formula, which can be mapped to T or F under certain interpretation.

If formula $A\rightarrow B$ is a tautology, that is, any interpretation maps it to $True$, then we can say $A$ **logically implies ** $B$, denoted as $A\Rightarrow B$.

 

## First-order logic

### Relation

A relation can be viewed either as:

- a set containing tuples satifying some certain conditions. Suppose $R$ is an n-ary relation, then $R(x_1,x_2,...,x_n)$ is true if and only if the tuple $(x_1,x_2,...,x_n)$ is in such set.
- or a special function taking in a tuple and outputing $True$ or $False$

### function 

A function takes several **terms** and output a single term.

### term

Defined in context free gramma, a term $T$ is:
$$
\begin{align*}
& T\rightarrow variable\\
& T\rightarrow constants \\
& T\rightarrow function(T,T,...)
\end{align*}
$$
A **ground term** is a term containing no variables.

### formula

Defined in context free gramma, a formula $F$ is:
$$
\begin{align*}
& T\rightarrow term \\
& R\rightarrow relation \\
& F\rightarrow T_1=T_2 \\
& F\rightarrow R(T_1,T_2,...,T_n)\\
& F\rightarrow \lnot F \\
& F\rightarrow (F_1\land F_2), (F_1\lor F_2), (F_1 \rightarrow F_2), (F_1 \leftrightarrow F_2) \\
& F\rightarrow \forall x:F \\
& F\rightarrow \exists x:F
\end{align*}
$$

### sentence

A sentence is a formula that does not contain unbounded variables. If a sentence does not contain any variable, it is called a ground sentence.

### interpretation

In FOL, an interpretation is a setting of four main parts:

- domain
- assignment of constant symbols
- Relations 
- Functions

An interpretation acts as the 'environment' or 'world' in which a formula is tested for truth.

When an interpretation $I$ makes a sentence $\varphi$ true, we say $I$ **satisfies** $\varphi$, denoted as:
$$
I \vDash \varphi
$$

### logical equivalance

For two sentences $\varphi_1$ and $\varphi_2$ of the same signature, if they have the same truth values for any interpretations, we say they are logically equivalent.

### logical inference

#### Modus ponens

$$
((P\rightarrow Q)\land P)\Rightarrow Q
$$

#### Modus Tollens

$$
((P\rightarrow Q)\land \lnot Q)\Rightarrow \lnot P
$$

#### Syllogism

$$
((A\rightarrow B)\land (B\rightarrow C))\Rightarrow (A\rightarrow C)
$$

