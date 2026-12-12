
Notes following Lawler, Limic.

"Random Walk: A Modern Introduction"


## Ch. 1 Definitions

Problem Formulation & assumptions made in the development of theory.

any lattice we consider msut be irreducible, 

$$G = (V,E) \text{ irreducible}\iff \forall x,y \in V p(x,y) > 0$$

where the probability is within some finite elapsed time. 

In $\mathbb{Z}^d$, the transition probability is $\frac{1}{2d}$ for any of the standard basis directions $\pm e_j$.

The _prototypical example_ of a RW is a discrete time simple random walk on $\mathbb{Z}^d$ starting at $x \in \mathbb{Z}^d$. Then, $\{S_{i}\}_{i = 1}^n$ is a random walk, $S_{i} = x+\sum_{j = 1}^i X_{j}$, where $X \sim{\pm e_{j}}$ with equal probability  $\frac{1}{2d}$.


An equivalent formulation of a discrete time SRW is one of a __Markov Process__, leveraging the fact that X are iid uniformly distributed random variables. 

Endowed with a Markov process is a prob operator...