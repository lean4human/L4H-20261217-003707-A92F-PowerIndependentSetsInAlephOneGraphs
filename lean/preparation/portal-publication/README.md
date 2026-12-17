# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Near-linear independent sets in finite subgraphs of an aleph-one graph

## Original statement

    Is there a graph $G$ with $|V(G)|=\chi(G)=\aleph_1$ such that for every $\varepsilon>0$ there is a positive integer $N$ for which every $n$-vertex subgraph $H$ of $G$ with $n\ge N$ contains an independent set of size strictly greater than $n^{1-\varepsilon}$?

## Source or original work

    Thomas F. Bloom, Erdős Problems, Problem 75, first question. Erdős posed the power-bound fallback in 1995, item 7, page 176. The vertex-cardinality condition follows the 1982 linear question of Erdős, Hajnal and Szemerédi.

## Definitions and assumptions

    All graphs are simple and undirected. Write $\alpha(G[A])$ for the maximum size of an independent set in the subgraph induced by a finite vertex set $A$. A bound for every induced subgraph applies to any subgraph on the same vertices, since deleting edges preserves independent sets. The threshold $N$ can depend on $\varepsilon$. The same graph must work for every $\varepsilon>0$.
