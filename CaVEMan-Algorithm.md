At each site of the genome CaVEMan calculates the probability of there
being a somatic mutation given a pre-specified normal contamination,
![c](http://latex.codecogs.com/gif.latex?c), of the tumour sample, a site specific copy number for both
germline, ![N_g](http://latex.codecogs.com/gif.latex?N_g), and tumour, ![N_t](http://latex.codecogs.com/gif.latex?N_t), and also prior probabilities
that the site has a somatic variant, ![P(Som)](http://latex.codecogs.com/gif.latex?P(Som)), or germline variant,
![P(SNP)](http://latex.codecogs.com/gif.latex?P(SNP)).

At each of these sites the model considers the set of
possible germline, ![G_g](http://latex.codecogs.com/gif.latex?G_g), and tumour genotypes, ![G_t](http://latex.codecogs.com/gif.latex?G_t), constructed
from the reference allele ![A](http://latex.codecogs.com/gif.latex?A) and a single variant allele ![B](http://latex.codecogs.com/gif.latex?B). We
have three disjoint sets of joint
genotypes:

![${\Omega_s = \{ (G_g, G_t) : G_g=\underbrace{A \ldots A}_{\text{$N_g$ copies.}},G_t\in\{\underbrace{A \ldots A}_{\text{$N_t-k$}}\underbrace{B \ldots B}_{\text{$k$}}:N_t\geq k > 0\}\} {Somatic Genotypes}}$ ](https://latex.codecogs.com/gif.latex?%5Cinline&space;%7B%5COmega_s&space;=&space;%5C%7B&space;(G_g,&space;G_t)&space;:&space;G_g=%5Cunderbrace%7BA&space;%5Cldots&space;A%7D_%7B%5Ctext%7B$N_g$&space;copies.%7D%7D,G_t%5Cin%5C%7B%5Cunderbrace%7BA&space;%5Cldots&space;A%7D_%7B%5Ctext%7B$N_t-k$%7D%7D%5Cunderbrace%7BB&space;%5Cldots&space;B%7D_%7B%5Ctext%7B$k$%7D%7D:N_t%5Cgeq&space;k&space;%3E&space;0%5C%7D%5C%7D&space;%7BSomatic&space;Genotypes%7D%7D)

![${\Omega_g = \{ (G_g, G_t) : G_g\in\{\underbrace{A \ldots A}_{\text{$N_g-k$}}\underbrace{B \ldots B}_{\text{$k$}}:N_g\geq k > 0\},G_t\in\{\underbrace{A \ldots A}_{\text{$N_t-k$}}\underbrace{B \ldots B}_{\text{$k$}}:N_t\geq k \geq 0\}\} {SNP Genotypes}}$](https://latex.codecogs.com/gif.latex?%5Cinline&space;%7B%5COmega_g&space;=&space;%5C%7B&space;(G_g,&space;G_t)&space;:&space;G_g%5Cin%5C%7B%5Cunderbrace%7BA&space;%5Cldots&space;A%7D_%7B%5Ctext%7B$N_g-k$%7D%7D%5Cunderbrace%7BB&space;%5Cldots&space;B%7D_%7B%5Ctext%7B$k$%7D%7D:N_g%5Cgeq&space;k&space;%3E&space;0%5C%7D,G_t%5Cin%5C%7B%5Cunderbrace%7BA&space;%5Cldots&space;A%7D_%7B%5Ctext%7B$N_t-k$%7D%7D%5Cunderbrace%7BB&space;%5Cldots&space;B%7D_%7B%5Ctext%7B$k$%7D%7D:N_t%5Cgeq&space;k&space;%5Cgeq&space;0%5C%7D%5C%7D&space;%7BSNP&space;Genotypes%7D%7D)

![{\Omega_r = \{ (G_g, G_t) : G_g=\underbrace{A \ldots A}_{\text{$N_g$ copies.}},G_g=\underbrace{A \ldots A}_{\text{$N_t$ copies.}}\} {Reference Genotype}}](https://latex.codecogs.com/gif.latex?%5Cinline&space;%7B%5COmega_r&space;=&space;%5C%7B&space;(G_g,&space;G_t)&space;:&space;G_g=%5Cunderbrace%7BA&space;%5Cldots&space;A%7D_%7B%5Ctext%7B$N_g$&space;copies.%7D%7D,G_g=%5Cunderbrace%7BA&space;%5Cldots&space;A%7D_%7B%5Ctext%7B$N_t$&space;copies.%7D%7D%5C%7D&space;%7BReference&space;Genotype%7D%7D)


The union of the above 3 sets, ![Omega](http://latex.codecogs.com/gif.latex?Omega), gives the set of possible genotypes considered by the model. We can then express prior probability of set membership probabilities in terms of our priors:

![P((G_g,G_t)\in\Omega_s)=P(Som)(1-P(SNP))](https://latex.codecogs.com/gif.latex?\inline&space;P((G_g,G_t)\in\Omega_s)=P(Som)(1-P(SNP)))

![P((G_g,G_t)\in \Omega_g)=P(SNP)](https://latex.codecogs.com/gif.latex?\inline&space;P((G_g,G_t)\in&space;\Omega_g)=P(SNP))

![P((G_g,G_t)\in\Omega_s)=(1-P(Som))(1-P(SNP))](https://latex.codecogs.com/gif.latex?\inline&space;P((G_g,G_t)\in\Omega_s)=(1-P(Som))(1-P(SNP)))

![P(G_g,G_t)&=&P(\Omega(G_g,G_t))P((G_g,G_t)|(G_g,G_t)\in \Omega(G_g,G_t))](https://latex.codecogs.com/gif.latex?\inline&space;P(G_g,G_t)=P(\Omega(G_g,G_t))P((G_g,G_t)|(G_g,G_t)\in&space;\Omega(G_g,G_t)))

![\[ = \frac{P(\Omega(G_g,G_t))}{\left | \Omega(G_g,G_t) \right |}\]](https://latex.codecogs.com/gif.latex?&space;=&space;\frac{P(\Omega(G_g,G_t))}{\left&space;|&space;\Omega(G_g,G_t)&space;\right&space;|})

The central equation in the Caveman algorithm represents the probability of each joint genotype given the data ![(D)](http://latex.codecogs.com/gif.latex?(D)) and is calculated using the Bayes’ rule:

![\[$P(G_g,G_t|D)=\frac{P(D|G_g,G_t)P(G_g,G_t)}{\sum_{(G_g,G_t)\in\Omega}P(D|G_g,G_t)P(G_g,G_t)}$\]
](https://latex.codecogs.com/gif.latex?P(G_g,G_t|D)=\frac{P(D|G_g,G_t)P(G_g,G_t)}{\sum_{(G_g,G_t)\in\Omega}P(D|G_g,G_t)P(G_g,G_t)}) (1)

We have already discussed how the prior is calculated, it now remains to calculate ![\[P(D|G_g,G_t)\]](https://latex.codecogs.com/gif.latex?P(D|G_g,G_t)). We assume that for a given mapped read at position ![(p)](http://latex.codecogs.com/gif.latex?(p)) the true base ![\[\hat{R}_p=x\]
](https://latex.codecogs.com/gif.latex?\hat{R}_p=x) is called as base ![(C)](http://latex.codecogs.com/gif.latex?(C)) with probability ![\[$P(R_p=C|\hat{R}_p=x,\theta)$\]](https://latex.codecogs.com/gif.latex?P(R_p=C|\hat{R}_p=x,\theta)) given covariates ![(\theta)](http://latex.codecogs.com/gif.latex?\(\theta\)). Caveman considers the following covariates:

1.  lane/read group
1.  read order
1.  strand
1.  mapping quality
1.  base quality
1.  read position (position within read)

It is worth noting that the first 4 covariates are defined at the level
of the read and the last 2 covariates at the base call level.

The relevant data, ![(D)](http://latex.codecogs.com/gif.latex?\(D\)), is assumed to be the pileup of reads at the specified genomic position for both the normal sample ![\[$D_{p}^{(n)}$\]](https://latex.codecogs.com/gif.latex?D_{p}^{(n)}) and the tumour sample ![\[$D_{p}^{(t)}$\]](https://latex.codecogs.com/gif.latex?D_{p}^{(t)}). If we assume that errors in the called base are conditionally independent given the covariates then we can write:

![\[P(D|G_g,G_t)=\prod_{R\in D_{p}^{(n)}}P^{(n)}(R_p=C|\hat{R}_p,\theta)\prod_{R\in D_{p}^{(t)}}P^{(t)}(R_p=C|\hat{R}_p,\theta)\]](https://latex.codecogs.com/gif.latex?P(D|G_g,G_t)=\prod_{R\in&space;D_{p}^{(n)}}P^{(n)}(R_p=C|\hat{R}_p,\theta)\prod_{R\in&space;D_{p}^{(t)}}P^{(t)}(R_p=C|\hat{R}_p,\theta)) (2)

For genotype, ![(G)](http://latex.codecogs.com/gif.latex?\(G\)), let ![\[$\Psi(G)=\frac{B(G)}{A(G)+B(G)}=P(\hat{R}_p=B|G)$\]](https://latex.codecogs.com/gif.latex?\Psi(G)=\frac{B(G)}{A(G)&plus;B(G)}=P(\hat{R}_p=B|G)) then:

![\[{P^{(n)}(R_p=C|\hat{R}_p,\theta,G_g,G_t)&=&P(R_p=C|\hat{R}_p=A,\theta)P(\hat{R}_p=A|G_g)+P(R_p=C|\hat{R}_p=B,\theta)P(\hat{R}_p=B|G_g)}\]
](https://latex.codecogs.com/gif.latex?\{P^{(n)}(R_p=C|\hat{R}_p,\theta,G_g,G_t)=P(R_p=C|\hat{R}_p=A,\theta)P(\hat{R}_p=A|G_g)&plus;P(R_p=C|\hat{R}_p=B,\theta)P(\hat{R}_p=B|G_g)\})

![\[{\nonumber\\ &=&P(R_p=C|\hat{R}_p=A,\theta)(1-\Psi(G_g))+P(R_p=C|\hat{R}_p=B,\theta)\Psi(G_g)\nonumber }\]](https://latex.codecogs.com/gif.latex?{\nonumber\\&space;=P(R_p=C|\hat{R}_p=A,\theta)(1-\Psi(G_g))&plus;P(R_p=C|\hat{R}_p=B,\theta)\Psi(G_g)\nonumber&space;})

We can calculate the ![\[$P^{(t)}$\]](https://latex.codecogs.com/gif.latex?P^{(t)}) similarly, but need to take into account contamination of the tumour with normal cells.

![\[{P^{(t)}(R_p=C|\hat{R}_p,\theta,G_g,G_t)&=&P(R_p=C|\hat{R}_p=A,\theta)P(\hat{R}_p=A|G_g,G_t)+P(R_p=C|\hat{R}_p=B,\theta)P(\hat{R}_p=B|G_g,G_t)}\]](https://latex.codecogs.com/gif.latex?{P^{(t)}(R_p=C|\hat{R}_p,\theta,G_g,G_t)=P(R_p=C|\hat{R}_p=A,\theta)P(\hat{R}_p=A|G_g,G_t)&plus;P(R_p=C|\hat{R}_p=B,\theta)P(\hat{R}_p=B|G_g,G_t)})  (3)

Now the adjusted contamination, ![\[$\hat{c}=\frac{c N_g}{c N_g +(1-c) N_t}$\]
](https://latex.codecogs.com/gif.latex?\hat{c}=\frac{c&space;N_g}{c&space;N_g&space;&plus;(1-c)&space;N_t}), represents the probability that a read from the tumour sample comes from a normal cell. So, for the reads ![(R)](https://latex.codecogs.com/gif.latex?\(R\)) coming from the tumour sample we have:

![\[{P(\hat{R}_p=A|G_g,G_t)&=&P(\hat{R}_p=A| R\in Normal,G_g)P(R \in Normal)+P(\hat{R}_p=A| R\in Tumour)P(R \in Tumour,G_t)}\]](https://latex.codecogs.com/gif.latex?{P(\hat{R}_p=A|G_g,G_t)=P(\hat{R}_p=A|&space;R\in&space;Normal,G_g)P(R&space;\in&space;Normal)&plus;P(\hat{R}_p=A|&space;R\in&space;Tumour)P(R&space;\in&space;Tumour,G_t)})

![\[&=&\hat{c}P(\hat{R}_p=A| R\in Normal,G_g)+(1-\hat{c})P(\hat{R}_p=A| R\in Tumour,G_t)\]](https://latex.codecogs.com/gif.latex?=\hat{c}P(\hat{R}_p=A|&space;R\in&space;Normal,G_g)&plus;(1-\hat{c})P(\hat{R}_p=A|&space;R\in&space;Tumour,G_t))

![\[&=&\hat{c}(1-\Psi(G_g))+(1-\hat{c})(1-\Psi(G_t))\]](https://latex.codecogs.com/gif.latex?=\hat{c}(1-\Psi(G_g))&plus;(1-\hat{c})(1-\Psi(G_t)))

and similarly:

![\[P(\hat{R}_p=B|G_g,G_t)&=&\hat{c}\Psi(G_g)+(1-\hat{c})\Psi(G_t)\nonumber\]](https://latex.codecogs.com/gif.latex?P(\hat{R}_p=B|G_g,G_t)=\hat{c}\Psi(G_g)&plus;(1-\hat{c})\Psi(G_t)\nonumber)

Substituting this into (3) and rearranging we have:

![\[{P^{(t)}(R_p=C|\hat{R}_p,\theta,G_g,G_t)&=&\hat{c}P^{(n)}(R_p=C|\hat{R}_p,\theta,G_g,G_t)+ \nonumber \\ & &(1-\hat{c})((1-\Psi(G_t))P(R_p=C|\hat{R}_p=A,\theta)+\Psi(G_t)P(R_p=C|\hat{R}_p=B,\theta))}\]](https://latex.codecogs.com/gif.latex?{P^{(t)}(R_p=C|\hat{R}_p,\theta,G_g,G_t)=\hat{c}P^{(n)}(R_p=C|\hat{R}_p,\theta,G_g,G_t)&plus;&space;\nonumber&space;\\&space;&space;(1-\hat{c})((1-\Psi(G_t))P(R_p=C|\hat{R}_p=A,\theta)&plus;\Psi(G_t)P(R_p=C|\hat{R}_p=B,\theta))})

We now have all the information required to calculate (2) and therefore (1) except we still need an expression for the so called profile probabilities ![\[$P(R_p=C|\hat{R}_p=x,\theta)$\]](https://latex.codecogs.com/gif.latex?P(R_p=C|\hat{R}_p=x,\theta)).

Recall that at each position ![(p)](https://latex.codecogs.com/gif.latex?\(p\)) in the genome we have a set of overlapping reads ![\[D_{p}^{(n)}\]](https://latex.codecogs.com/gif.latex?D_{p}^{(n)}) and ![\[D_{p}^{(t)}\]](https://latex.codecogs.com/gif.latex?D_{p}^{(t)}) for normal and tumour respectively. Now each read ![(R)](https://latex.codecogs.com/gif.latex?\(R\)) at position ![(p)](https://latex.codecogs.com/gif.latex?\(p\)) has covariates ![\[\theta(R,p)\]
](https://latex.codecogs.com/gif.latex?\theta(R,p)) and we form an overall count ![\chi](https://latex.codecogs.com/gif.latex?\chi) of the number of times that each covariate appears across the genome:

![\[\chi(R_p=C,\hat{R}_p=R,\theta)=\sum_{p\in Genome}\{(\sum_{R\in D_{p}^{(n)}}|{R:\theta(R,p)=\theta}|)+(\sum_{R\in D_{p}^{(t)}}|{R:\theta(R,p)=\theta}|)\}\]](https://latex.codecogs.com/gif.latex?\chi(R_p=C,\hat{R}_p=R,\theta)=\sum_{p\in&space;Genome}\{(\sum_{R\in&space;D_{p}^{(n)}}|{R:\theta(R,p)=\theta}|)&plus;(\sum_{R\in&space;D_{p}^{(t)}}|{R:\theta(R,p)=\theta}|)\})

This counts matrix is then converted into an empirical estimate of the profile probabilities:

![\[P(R_p=C|\hat{R}_p=x,\theta)=\frac{\chi(R_p=C,\hat{R}_p=x,\theta)}{\sum_{C\in {a,c,g,t}}\chi(R_p=C,\hat{R}_p=x,\theta)}\]](https://latex.codecogs.com/gif.latex?P(R_p=C|\hat{R}_p=x,\theta)=\frac{\chi(R_p=C,\hat{R}_p=x,\theta)}{\sum_{C\in&space;{a,c,g,t}}\chi(R_p=C,\hat{R}_p=x,\theta)})


Credit for this statistical writeup goes to Nick Williams