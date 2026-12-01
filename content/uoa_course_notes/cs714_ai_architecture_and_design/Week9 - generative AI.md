# Week 9 - Generative AI

## Discriminative and Generative Model

There are two types of models in deep learning:

- Discriminative models: model the decision boundary between classes
- Generative models: model how the data is generated

## BART

### Description

BART stands for **Bidirectional and Auto-Regressive Transformers**. It is a foundational AI model developed by Meta AI in 2019.



Similar to Google's T5, BART is also an encoder-decoder model.

### Training Process

The training team used several noise functions to mess up the training data:

- **Token Masking:** Replacing random words with a blank `[MASK]` token (like BERT).
- **Token Deletion:** Completely deleting random words so the model had to figure out what was missing.
- **Text Infilling:** Replacing a whole chunk of words with a single `[MASK]` token, forcing the model to guess *how many* words were missing and what they were.
- **Sentence Permutation:** Chopping a document up into sentences and shuffling them into a random order, forcing BART to figure out the logical flow of the narrative.

## Autoencoder (AE)

At its core, an Autoencoder is a type of neural network designed to learn efficient, compressed representations of data without needing any labels. It is an unsupervised learning technique where the network's goal is to take an input, compress it, and then reconstruct that exact same input as closely as possible.



An autoencoder consists of three parts:

- Encoder: take the high-dimensional input data in the input and compresse the input into a much lower dimension.
- Bottleneck: the feature extracted by encoder. This compressed representation is called the **latent space representation** or the **code**. It contains only the vital "essence" of the input data.
- Decoder: take the compressed code from the bottleneck and reconstruct the original high-dimensional data as accurately as possible

### Training

Because there are no external labels (like "dog" or "cat"), the network uses the input data itself as the ground truth.



**Reconstruction Loss**:

The autoencoder measures its success using **Reconstruction Loss** (typically Mean Squared Error between the original input ‭$x$‬ and the reconstructed output ‭$\hat{x}$‬). The network uses backpropagation to adjust its weights so that ‭$x \approx \hat{x}$‬‭‬.



**Cautious**:

If the bottleneck layer was the same size as the input, the network would cheat by just memorizing the data and passing it through unchanged. By making the bottleneck intentionally small, we *force* the network to prioritize and learn meaningful patterns while discarding noise.

### Some Applications

- **Dimensionality Reduction:** Like a non-linear version of PCA (Principal Component Analysis). It captures complex, curved relationships in data that linear methods miss.
- **Image Denoising:** If you train an autoencoder by feeding it blurry or noisy images but calculate the loss against the clean original images, the network learns to strip away grain, static, or blur.

### Limitation

An autoencoder maps each input to a specific point in latent space. Because the standard network is only trained to minimize reconstruction error, it doesn't enforce meaningful latent distributions. This leads to two massive issues:

- **Discontinuity (Sparcity):** The latent space becomes highly fragmented. If you encode a picture of a cat, it maps to a specific point. A picture of a dog maps to another distant point. The space *between* them is completely unmapped and empty.
- **Poor Generative Ability**: If you pick a random point from one of the empty spaces in the latent space and feed it to the decoder, the network has no idea what to do. The output will look like absolute gibberish rather than a smooth blend of a cat and a dog.

## Variational Autoencoder (VAE)

A Variational Autoencoder transforms the latent space from a fragmented, discrete map into a continuous, smooth, and predictable probability distribution.



Instead of encoding an input as a single point, it encodes it as a distribution:
$$
z \sim \mathcal{N}(\mu, \sigma^2)
$$
The encoder outputs:

- a mean vector $\mu$
- a variance vector $\sigma^2$

The model then samples a random point ‭$z$‬ from this distribution. Then decoder takes this sampled point ‭$z$‬ and attempts to reconstruct the input.

### Loss function

$$
‭\text{Total Loss} = \text{Reconstruction Loss} + \text{KL Divergence}‬
$$

Kullback-Leibler (KL) Divergence: It measures how one probability

distribution diverges from a second, expected probability distribution. Here, it measures how much the latent distributions deviate from a standard normal distribution (‭$\mathcal{N}(0, 1)$‬‭‬‭‬‭‬ ‭‬‭‬).

### Improvements

By forcing the distributions to overlap and center around zero, the KL divergence ensures the latent space achieves two critical properties:

- **Continuity:** Points that are close together in the latent space result in highly similar decodings.
- **Completeness:** Since the entire space is forced to behave like a standard normal distribution, you can confidently pick *any* random point from the center of the space, feed it to the decoder, and it will generate a completely new, realistic data point.

### Limitation

VAEs often produce blurry outputs because they are typically trained with reconstruction losses like MSE, which encourage the decoder to predict the average of all plausible outputs. When the model is uncertain about fine details, averaging smooths textures and edges, leading to blur. Furthermore, because the encoder introduces random noise into the latent space during sampling, the decoder is forced to reconstruct a single sharp image from slightly different starting points