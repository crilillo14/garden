KL divergence penalization as formulated in supervised learning settings. 

A semantic interpretation is the expected excess [Shannon information](https://en.wikipedia.org/wiki/Information_content) when using the approximation measure $Q \sim P$ when the true distribution is $P$. 

> Seen in VAEs with ELBO

_def_. 


$$
D_{KL}(P\;\|\;Q) = \sum_{x \in \chi}P(x)\log{\frac{P(x)}{Q(x)}}
$$
the analogous definition for continuous variables is self explanatory