## Diffusion

$$
z_1 = \sqrt{1-\beta_1}\cdot x+\sqrt{\beta_1}\cdot \epsilon_1\\
z_t = \sqrt{1-\beta_t}\cdot z_{t-1}+\sqrt{\beta_t}\cdot \epsilon_t\\
$$

Generalize to:
$$
z_t=\sqrt{\alpha_t}\cdot x+\sqrt{1-\alpha_t}\cdot \epsilon
$$
where
$$
\alpha_t=\prod_{s=1}^t1-\beta_s
$$



Sampling is time-consuming because of the multiple denoising step 



## Normalizing flow

Learn a complex data distribution by transforming a simple probability distribution through a sequence of **invertible** functions.



Stack a sequence of these functions.



Process:

- task a sample data $x^*$

- apply the inverse transformation $z^*=f^{-1}[x^*,\phi]$

- find $\phi$ maximizing the **exact** log likelihood (compared with VAE and diffusion, both of which maximize the ELBO)
  $$
  \hat{\phi}=\underset{\phi}{\text{argmax}}\left[\sum_{i=1}^I\text{log}[Pr(x_i|\phi)]\right]
  $$
  

Requirement for the network to be practical:

- layers must be expressive to learn the mapping
- layers must be invertible, use bijective function
- inverse computation is efficient
- computation of determinant of the Jacobian should be efficient



## Continous normalizing flow

instead of applying many discrete transformations, define a continous trajectory called velocity field, describing how point move over time





## Flow matching

- sample pairs of noise and data points
- sample a intermediate points on the path from noise to data points
- train to network to predict the velocity towards that point

Rectified flows further make the trajectories as straight as possible, nearly linear between the noise and data, making training easier.



## GAN

Discriminator loss: binary cross-entropy loss, minimize this

Generator: maximize the discriminator's loss



JSD loss: Quality + Coverage



Hard to train:

- instable and slow training
- mode collapse/ dropping
- vanishing gradients: if the discriminator becomes too good too quickly, the gradient will be small to generator, slowing down learning. Or the generator becomes too good, leading to inaccurate updates to discriminator.



### Improvements

- JSD does not provide a smooth and continous measure for disjoint distributions.Wassersterin distance gives more signal for distribution shifts.
- progressive growing: generate small images and then add more layers to generate larger ones. Good at producing high resolution realistic images.
- mini-batch discrimination: compute feature statistics across mini-bathes of synthesized and real data, added as a feature map in the discriminator. This helps preventing model collapse.
- truncation: reduce converage to imporve quality





