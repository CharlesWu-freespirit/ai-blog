# Deep Learning - Computer Vision 2

Detection: what objects are present and where?

Segmentation: what label should every pixel receive

Three segmentation problems:

- semantic segmentation: classify each pixel, the same kind of entity should have the same label
- instance segmentation: separate each foreground identity, even if they are of the same kind, usually ignore background
- panoptic segmentation: instance segmentation with background included

## U-Net

U shaped network generating a mask per channel (class), for instance: one for cars, one for people.



The whole model has a encoder-decoder structure. On the encoder side, max pooling is used to shrink the feature map, while on the decoder side, up-convolution upscales them back. Each max pooling corresponds to one up-convolution and the intermediate result of each layer(part of) in encoder is added to the its corresponding decoder layer through residual connections.



The intuition is that when you compress the model, you only **focus on the semantic information while losing spatial information** of the image



![image-20260910170402882](./pics/cv1_3.png)

This model is suitable for small to medium datasets.

## Mask R-CNN

Build on top of Faster R-CNN(the R-CNN with internal Region Proposal Network). It add an extra prediction head(decoder) to generate the mask with **deconvolution(up-conv in U-Net) to upscale the mask**.



Naturally, due to the two prediction heads, the model output both a bounding box, the class and the pixels level label.



## open-set V.S. closed-set detection / segmentation

**Closed set (closed vocabulary) detection** only detects a fixed, predefined list of categories that the model was trained on. 



**Open set (open vocabulary) detection** can detect arbitrary categories specified by the user at inference time, even ones it never saw during training. 

## Vision foundation models

From one-model-one-task to one-model-multiple-downstream-tasks.



A general idea is to have foundation model that extract features from image, we can then add different decoder for different downstream tasks.

### CLIP

It's trained with contrastive learning. Given multiple classes, we can feed create prompts with "A photo of [placeholder]" and feed them into the text encoder to generate vector representations. Given a photo, we can feed it to image encoder and find the vector closest to it, and that is the prediction.

### Masked Auto Encoder

In Masked Auto Encoder, a picture is divided into grids and some of them is masked. What is left is feed into a large ViT encoder, whose output goes into a small decoder to recover the picture. The task is not aiming to do perfect generation, but to ask the encoder to learn the general feature image.

### DINO

This model use self-distillation:

- a student model and a teacher model of the same architecture and parameter size. 
- An image is processed to generate two different views, and are fed into those two models. 
- The gradient follow is cut on the teacher side, meaning the teacher does not accept gradient from the loss. 
- the loss is based on how similar student and teacher's outputs are
- teacher use EMA to gradually merge weights of student, so is actually a delayed model
- Eventually the student model is a foundation model for downstream task

## Promptable vision

Foundation vision models like MAE, DINO, DINOv2 learn rich general-purpose visual representations, while cannot be prompted to identify or segment user-specified objects. CLIP is a vison-langage model, sharing vision and langugage features, but does not have pixel-level understanding, therefore not suitable for segmentation masks.



### SAM

Segment anything: give an image and a segmentation prompt(be it points, bounding box, languages, mask) 



The pipeline is: feed the image to a large pretrained ViT to generate image embeddings, 
