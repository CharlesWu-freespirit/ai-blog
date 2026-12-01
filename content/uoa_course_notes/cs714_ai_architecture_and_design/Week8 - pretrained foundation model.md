# Pretrained Foundation Model

## LLM

### BERT (Encoder)

**Bidirectional Encoder Representations from Transformer**



It is a language model trained with self-supervised learning on large corpora. It has two training goals:

#### Masked language modeling

The Process is as follows:

$15\%$ of the words in a text corpus are randomly chosen.

- $80\%$ of the time, the word is replaced with a literal [MASK] token.
- $10\%$ of the time, it's replaced with a random incorrect word.
- $10\%$ of the time, it's left unchanged (to keep the representations biased toward the actual words).

#### Next sentence prediction

The model is fed two sentences, Sentence A and Sentence B, joined by a special separation token ([SEP]).

- $50\%$ of the time, Sentence B is the actual consecutive sentence that follows Sentence A in the original text (IsNext).
- $50\%$ of the time, Sentence B is a completely random sentence pulled from somewhere else in the corpus (NotNext).

#### Same encoder + 2 decoder

The model has a shared encoder and two different decoders, one for masked language modeling and the other for next sentence prediction, forming a Y shaped structure. The two tasks are trained at the same time and the loss is back propagated from two branches.



#### Finetune BERT

**sentence pair classification**

The input are two sentences separated by a special token [SEP], the model needs to determine whether they are related. We take the output of CLS to linear layers for classification.



**single sentence classification**

The input is a single sentence and we take the output of CLS to classify it.



**question answering**

The input is a question and a paragraph seperated by [SEP], the model needs to find the answering in paragraph by output a start and an end position.



#### Variants of BERT

RoBERTa: train BERT for longer and remove the next sentence prediction task. The exprience learned in RoBERTa is that more computation and more data can improve pretraining even if no changes are applied to the encoder

### T5 (Encoder + Decoder)

Text-To-Text Transfer Transformer



Its objective: span corruption

- input: a text sequence with ramdom contiguous spans of tokens masked and replaced with a single spcial token.
- output: generate missing spans

The training target encourages long-range understanding and richer representations, is more suitable for sequence-to-sequence tasks.

### GPT (Decoder)

Generative Pre-trained Transformer



Its objective: predict the next word in a sequence.

### Summary

Encoder is good at analyzing of text; encoder-decoder is good at question-answers; GPT is good at generate new content.

## CV

### Some supervised tasks

- classification: ImageNet
- semantic segmentation: Pascal VOC, COCO
- detection: COCO

### Some Self-supervised Learning Tasks

#### Image colorization

- collect millions of colorful images
- convert each of the images to a grey image
- train a model to color the image
- compare the loss (L1/L2) with real image

The intuition is that the model must understand the content, structre and semantics of the image to recover the missing color information.



#### contrastive learning

Identify similarities and differences in data by pulling related instances (positive pairs) closer together in a feature space and pushing unrelated instances (negative pairs) apart.



By rotation, flip, brightness change, decolorize, cropping, blurring, we can generate multiple copied of an image and they should all be considered similar.



The following formula is used as loss in pratice:

InfoNCE Loss
$$
L_1 = -log\frac{exp(\frac{sim(z_1,z_2)}{t})}{\sum_k exp(\frac{sim(z_1,z_k)}{t})}
$$
Here, $z_1$ is the anchor, and the numerator is similarity between positive pair and the denominator are sums over all pairs.$t$ here is the temperature or a magnifier, as $t$ becomes smaller, the value gets enlarged, making esay negative far away from hard negative, in a way punish hard negative more.



#### Masked Image Modeling

Given an image, we cut it into grids and masks a large portion of them, asking the model to recover the masked part.



#### Rotation prediction

Rotate an image and ask the model to predict the rotation angle.



#### Jigasw

given a set of shuffled image patches, the model need to learn the right permutation of them so that they piece together into the original image. This trains the network to recognize spatial relationships and learn high-level semantic features.



### ResNet

It solves the degradation problem and enable the training of very deep networks by adding skip/ residual connections to skip some layer, allowing the graident to flow directly through the network, preventing important import information loss.



### ViT

Compared with CNN, which has the problem of locality, ViT split images into patches and look them at once, making it good at capturing global information



### BEiT

BERT Pre-Training of Image Transformers



BEiT introduces Masked Image Modeling (MIM). It takes an image, cuts it into a grid of patches, blocks out (masks) some of those patches, and asks the model to predict what is missing.



Similar to ViT, we add position encoding for each patch. And the image's embedding 



### CLIP

Contrastive Language-Image Pretraining



We have pairs of <images, description>. We can use a image encoder and a text encoder them into a pair of embedding, so that contrastive learning can be used.

- build on pre-trained foundation CV model (ViT)
- use contrastive learning which pulls related pairs closer and pushing unrelated ones apart
- product: image search; GPT-4o(possibly)

