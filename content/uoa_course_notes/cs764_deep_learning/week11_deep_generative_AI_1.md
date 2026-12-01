# Deep Generative AI 1

## Difference between generative model and discriminative models

The task of discriminative models is to maximize $P(Y|X)$, focusing on distinuishing different classes, not on generating new data. But generative models focuses on learning the underlying distribution of the data by estimating $P(X)$ or $P(X,Y)$



## Two approaches for generative modelling

- GAN
- probalistic generative models: learns a distribution over the data such that the likelihood of the real samples under this distrbution is maximised.



## Decompose P(X)

Since $x$ usually is of high dimension, what is done is to learn simpler representations using latent variables $z$.



Consider each dimension of the latent $z$ a decompose of the original data distribution. Then $Pr(x)$ becomes the marginal distribution of $z$:
$$
Pr(x)=\int Pr(x|z)Pr(z)dz
$$
We usually use normal distribution to simulate $Pr(z)$, called prior distribution. So the process is like decompose the real data distribution into multiple normalize distribution. 



In practice, we also use normal distribution to represent $Pr(x|z)$, adding learnable parameters $\phi$, we have:
$$
Pr(x|\phi)=\int Pr(x|z)Pr(z)dz=\int N_x[f[z, \phi], \sigma^2I]\cdot N_z[0,I]dz
$$
where $\phi$ is parameters and $f[z,\phi]$ gives the center(mean) of the normal distribution given a specific $z$. 



We try to find the $\phi$ to maximize the likelihood of all samples in training set:
$$
\phi=\underset{\phi}{\text{argmax}} \sum_i \text{log}\ Pr(x_i|\phi)
$$
However, since the orignal $Pr(x|\phi)$ contains intergration over all possible $z$, which is impossible, in practice, we maximize ELBO, a lower bound of it:
$$
ELBO<\text{log }Pr(x|\phi)
$$

$$
ELBO[\theta,\phi]=\int q(z|\theta)log\left[\frac{Pr(x,z|\phi)}{q(z|\theta)}\right]dz \\
= log[Pr(x|\phi)] - D_{KL}[q(z|\theta)||Pr(z|x,\phi)]
$$

$\theta$ is the parameter of the encoder

$\phi$ is the parameter of the decoder



The smaller the KL divergence, the tighter the bound between true log distribution and the decoder's output distribution



## VAE

$$
ELBO[\theta,\phi]== \int q(z|x,\theta)log[Pr(x|z,\phi)]dz - D_{KL}[q(z|x,\theta)||Pr(z)]
$$



ELBO=reconstruction loss - KL divergence

The second term keeps latent space following a normal distribution, which is for efficient sampling.



The process is like:

- given an image, generate a latent distribution
- sample one from the latent distribution and send it to decoder
- the decoder also gives a distribution
- sample one from that distribution

 
