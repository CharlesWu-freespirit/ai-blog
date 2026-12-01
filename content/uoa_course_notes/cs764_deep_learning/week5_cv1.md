# Deep Learning - Computer Vision 1

## CV metrics

### IoU

intersection over union: the area of the intersection of the predicted bounding box with the truth bound box divide by area covered by both of them. The range is within $[0, 1]$, when the IoU is larger than some predefined threshold, we consider it a correct prediction,



### Average Precision(AP)

- **TP**(hit): a predicted box having high enough IoU with ground truth box and have the right class

- **FP**(illusion): a predicted box with no ground truth box(the same class) overlapping with it

- **FN**(miss): failing to have a predicted box (of the right class) overlapping with the truth box
  $$
  \text{Precision}=\frac{TP}{TP+FP}\\
  \text{Recall}=\frac{TP}{TP+FN}
  $$
  

Given a certain class and a threshold, we can have compute the precision and recall, and naturallly, higher threshold gives higher precision but lower recall - the model is becoming more strict and careful.



Sample multiple thresholds so we can have multiple pairs of (precision, recall), mark them on a precision-recall curve, and we define average precision the area below the curve.



![image-20260909135654542](./pics/cv1_1.png)

This curve is for one class, and if you have mulitple, you just average their AP, and this is exactly Mean Average Precision.

### IoU (Segmentation)

Counting the pixels for TP, FP, FN:
$$
IoU_c=\frac{TP_c}{TP_c+FP_c+FN_c}
$$
Similarly, mIoU is averaging over all classes.



### Dice (F1 for segmentation)

Just count the overlap twice in count IoU, focusing more on foreground pixels. Used in medical research
$$
Dice = \frac{2TP_c}{2TP_c+FP_c+FN_c}
$$

### Panoptic Quality

$$
PQ = \frac{\sum_{(p,g)\in TP}IoU(p,g)}{|TP|}\times Dice
$$

The former emphasizes on: were the objects segmented correctly

The later focuses on: were individual objects detected correctly

## Object Detection (Two-stage)

common challenges: 

- occlusion
- multiple objects
- different scale
- different viewpoints

### R-CNN: Regions with CNN features

The idea is simple, given an image, around 2k regions of interest(RoI) are proposed by some models, each of which go through AlexNet to classify if there is a certain object.



Problem: too many regions are proposed, making the algorithm too slow!



### Fast R-CNN

Use CNN to convert the image into a feature map, and the region proposals are projected to areas in the feature map, each of which get feed into subsequent layers (RoI pooling and linear layers) to generate class distribution and object position inside the region.



Since the image get through CNN only once, the model is much faster than R-CNN.



### Faster R-CNN

Rather than using external algorithm to propose region of interst and then projecting them to the feature map, Faster R-CNN have an internal **Region Proposal Network** that directly propose RoI on the feature map. 



The Region Proposal Network have several human-predefined "anchor boxes", and RPN shares the low-level convolution layers with the main object detection network.



How RPN Works?

- Feature Extraction: The input image is passed through a base convolutional neural network (like ResNet or VGG) to create a multi-dimensional feature map.
- Sliding Window: The RPN slides a small spatial window (typically 3x3) across this generated feature map.
- Classification: For each window, a classification layer estimates the probability that the region contains an object (foreground) versus background (a binary output).
- Regression: A parallel regression layer outputs coordinate adjustments (deltas) to shift and resize the bounding box to fit the object perfectly.



Thanks to the RPN, the faster R-CNN becomes an end--to-end model.

## Object Detection (One-stage)

Why must we include RoI? Why not just ask the model to output the bounding box coordinates.



### YOLO family

#### output

The position of a bounding box is represented as: (center x, center y, box width, box height).

And the output for a single object looks like:
$$
\begin{bmatrix}
p_c\\
b_x\\
b_y\\
b_w\\
b_h\\
c_1\\
c_2\\
c_3\\
\end{bmatrix}
$$
where $b_w$ and $b_h$ can be larger than 1 if the object is overflows a grid. $p_c$ represent the confidence of an object appear in the box, and $c_1, c_2,c_3$ are class labels.



#### algorithm

Divide the images into patches and run algo for each of them



#### multiple different objects in a single grid

Predefine multiple anchor boxes, each of which correspond to a 8-element tuple. So the label for two anchor box looks like:
$$
\begin{bmatrix}
p_c\\
b_x\\
b_y\\
b_w\\
b_h\\
c_1\\
c_2\\
c_3\\
p_c\\
b_x\\
b_y\\
b_w\\
b_h\\
c_1\\
c_2\\
c_3\\
\end{bmatrix}
$$
So, assume there are $b$ anchor box, $k$ classes, and in total $g$ grids, then the model output $g\times b\times (5+k)$ numbers

#### loss function

For each 8-tuples, if the ground truth $p_c=0$, meaning there is in fact no object, then the loss is $(\hat{y_1}-y_1)^2$, otherwise, it is the sum of all dimensions' squared difference. 

#### non-max suppression

1. remove boxes with confidence lower than a certain threshold
2. choose the box with largest confidence, eliminate any boxes having IoU larger than a another threshold

### Focal Loss

$$
FL(p_t) = -(1-p_t)^{\gamma}log(p_t)
$$

The $\gamma$ makes this loss focus more on hard examples, namely when the model outputs a low confidence for a real object. Although $(1-p_t)$ is always within [0, 1], high $\gamma$ shrinks values more closer to 0. Easy examples have $(1-p_t)$ closer to 0, so it shrinks more severely than difficult cases, making the latter more stand out. This can solve the focus-on-background problem.

## Detection Transformer

The previous mentioned model still require manual design choices: anchor boxes, non-maximum suppression. Detection transformer is a fully end-to-end model. It combines CNN and transformer:

- use CNN to process the image into multiple feature map (multiple channels)

- group values at each position (i,j) across all channels into a vector, and add positional encoding to it. In this way, the image gets converted into a squence vector, each of which is a cross-channel summary at a certain position

- the series of vector gets feed into the tranformer encoder, whose output is then fed into the transformer encoder as key and value to cross attention with the query.

- the query of the decoder is a fixed lengthed series, called "object query". Each of the query is initially a random vector. We expect each of the to be a query attending to a specific item after training. The output of the decoder is fed into FFN to be converted into (class, box) or no-object.

- Since the output is unordered, we use **bipartite matching** to determine which output corresponds to which label. 

  - The matching cost between a pair of prediction and ground truth is
    $$
    Cost=\lambda_{cls}L_{cls}+\lambda_{box}L_{box}+\lambda_{IoU}L_{IoU}
    $$
    Why do we need $L_{box}$ if we already have $L_{IoU}$? becuase the latter cannot give directional information when the IoU is zero, while the former, which uses L1 loss, does.

