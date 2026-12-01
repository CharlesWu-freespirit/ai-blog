# Self-Supervised Learning

Supervised learning is expensive because it requires large amount of labeled data. In self-supervised learning, the model is trained to predict some **natural-occurring** singal in the raw data rather than human annotations



Self-supervised learning is performed with two steps:

- pretrain the network on a pretext task which does not require supervision. 
- transfer encoder to downstream tasks via linear classifier, KNN, finetuning. This step only requires small amount of labeled data.

The idea is that the feature learned in pretext task can be used for downstream task. In other words, we are train a feature extractor in the first step.



## Some examples of pretext-tasks

- rotate an image and ask the model to predict the rotation angle
- cut the image into several fragments and ask the model to put them together (output a permutation of the input)
- de-color an image and ask the model to color it. In practice we may use LAB image representations(L is structure, AB is color) because RGB are so hard to separate from each other.
- leave a certain area blank and ask the model to recover it. Under this setting, if we only use pixel-wise loss between the real subimage and generated subimage, the output is usually blurry because the averaging effect of loss function. So in practice, we train a GAN to discriminate between the the loss function is pixel diffrence + GAN loss.
- video coloring: if the model is able to track the color of the image from one frame to another, it has some tracking ability of objects. The setting is: given a refrence frame (colored) and next few decolored frames, ask the model to recolor these frames
- given training data, generate new samples from same distribution
- mask words, fragments in sequences and ask model to recover them

## How to evaluate

We usually care more about the performance of downstream tasks.



In the expriment carried out by Gidaris et al, the model is first pretrained on to find the rotation degree of data from CIFAR10 and then fintuned on the real classification task. The result show that before the number of training examples reaches a degree, self-supervised learning approach outperforms a full-supervisely trained model.



## Masked Autoencoder (MAE)

First, we cut the image into nonverlapping patches and mask a large portion of them, then feed what is left into a  very large ViT encoder to generate embeddings for these patches.



After that, we patch empty embedding to the output so that the number of embedding equals to the number of grids. These embeddings are feed into a small ViT decoder to generate the missing patches.



We don't care about the quality of the generated images, but only focus on the performance of downstream tasks.





### CLIP: Contrastive Language-Image Pretraining

The idea is to learn a shared representation for different modalities of data.



CLIP put multiple images to an encoder to generrate image embeddings; at the same time, their text descriptions are feed into a text encoder to generate another set of embeddings. We use **contrastive loss**, trying to match the image and the description by: 

- bring matching image, text pair closer
- push non-matching image, text pairs apart

#### Zero-shot classification



**The model is never supervised to classify an image to a specific class**

CLIP is never trained on a closed set of classes (like "Class 0 is a cat, Class 1 is a dog"). Instead, it is trained via Contrastive Learning. During pre-training, it looks at millions of random image-caption pairs from the internet. Its only goal during training is to make the embedding of a specific image match the embedding of its actual caption, while pushing it away from the embeddings of all other unrelated captions in that batch. Because it learns the underlying *concepts* of language and vision together, classification becomes an emergent property you can exploit later **without any extra training**.



**Target Label Prompting**

Instead of giving the model a raw list of classes like `['cat', 'dog', 'car']`, you wrap them in natural language prompts (often called a "prompt template").

- *Example:* `"a photo of a cat"`, `"a photo of a dog"`, `"a photo of a car"`.

And feed them into the text encoder to generate embeddings for these sentences. For an image, we generate an embedding using the image encoder, and find the sentence embedding most similar to it, classify this image into that label.



**benefits for embedding matching**

In a traditional setup, if you suddenly need to add a new class, you have to change the final layer of your neural network and completely retrain or fine-tune it. With CLIP, because you are just matching embeddings, you simply append a new sentence to your list, run it through the text encoder once, and your model instantly knows how to look for that new class.
