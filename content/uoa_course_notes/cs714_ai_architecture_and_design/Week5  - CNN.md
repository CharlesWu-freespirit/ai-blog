# Week 5 - CNN

Flattening the image into a single vector and using MLP is not a good practice because:

- the first layer contains too many parameters 
- the model is prone to overfitting
- model does not consider spatial and temporal pixel dependencies, performing poorly on complex images

CNN is different in that the number of parameters are not determined by image sizes. 

## bias

in tranditional CNN settings, one filter set has a scalar bias, for instance, 64 filters sets would have 64 biases.

## equations

Assume the input of a CNN layer is of shape $(c_{in},h_{in},w_{in})$, we have $c_{out}$ filters of size $(f,f,c_{in})$. We use $p$ to represent padding on one side, and $s$ stands for stride, the output has shape:
$$
(c_{out}, \frac{h_{in}+2p-f}{s}+1, \frac{w_{in}+2p-f}{s}+1)
$$
The total number of parameters is:
$$
c_{out}*f^2*c_{in} + c_{out}
$$

 ## padding

valid padding: no padding

same padding: the width and height do not change after convolution, $p=\frac{f-1}{2}$

## receptive field

means region of the input infludencing a neuron.

layers behind have more receptive fields and capture global structures, while layers closer to the input extra low level features such as edges and textures

## pooling

**advantages**

- reduce the number of parameters
- reducing overfitting and increasing generalization
- dimensionality is reduced, computation is more manageable

In practice, **max pooling** is used more. window size = 2.

## 1 * 1 filter

weighted sum of channels; aggregating channels

## famous CNN framwork

- LeNet-5 1998: invention of CNN
- AlexNet 2012: training can be done in parallel
- VGGNet 2014: small filters can achieve the same preformance as larger ones
- GoogLeNet 2014: 1*1 filter; fewer parameters; auxiliary classification output branches to increase gradient signal
- ResNet 2015: residual connections enable gradient to skip some connections

## Vision Transformer (ViT)

- proposed by google brain in 2020
- only use encoder of transformer to extra features that are fed to MLP

1. The image is split into small patches, such as **16 × 16**.
2. Each patch is **flattened into a vector**. Its dimension is not always 256 — it is **16 × 16 × channels**, so for an RGB image it would be **16 × 16 × 3 = 768**.
3. Each flattened patch is passed through a **linear projection** to produce an embedding.
4. These patch embeddings are treated as a **sequence** (do position embedding) and fed into a **Transformer encoder** to capture relationships among patches.
5. The resulting feature representation is then passed to a **classification head** such as a linear layer to predict the image class.

The **CLS token** is a special learnable vector added to the input sequence of a Transformer. In Vision Transformer, it is placed before all image patch embeddings and is used to collect information from the whole image through self-attention. Although it is not derived directly from any image patch, it interacts with all patch tokens during encoding and gradually becomes a global representation of the image. The final output of the CLS token is then typically used for classification.