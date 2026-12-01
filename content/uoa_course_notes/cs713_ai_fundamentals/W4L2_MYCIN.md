# MYCIN

$$
CF(conclusion) = CF(premise)*CF(rule)
$$

If $A\land B\land C \rightarrow D$, then premise is:
$$
CF(premise) = min(CF(A),CF(B),CF(C))
$$
**sufficient and necessary condition**
$$
P\rightarrow Q
$$
$P$ is called sufficient condition and $Q$ is called necessary condition.

## instructions

- WHY: goal-driven, backward chaining, why is the system asking for this extra information
- HOW: data driven, forward chaining, from what premises and rules does the system draw this conclusion

## Limitation

- impractical to encode all expert knowledge into system
- knowledge is changing so the system requires constant updates
- system containing large number of rules is difficult to debug

