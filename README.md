# Monocular 3D Object Detection with Depth Pre-Training

Can a car find objects in 3D with **a single camera** instead of an expensive LiDAR sensor? This project studied **CenterNet** for monocular 3D object detection, and how **depth pre-training** based on DD3D could help it.

| | |
|---|---|
| **Author** | Nivisha Gandhi |
| **Context** | Master project, M.Sc. Geodetic Engineering (Mobile Sensing & Robotics), University of Bonn |
| **Supervisor** | Federico Magistri |
| **Methods** | CenterNet, DD3D, disentangled loss |
| **Input** | One RGB image and the camera intrinsics |
| **Output** | 3D bounding boxes |

> This repository is a write-up of the concept and the planned experiments. It does not include code or results.

**Contents:** [The problem](#the-problem) · [Three papers, three ideas](#three-papers-three-ideas) · [The approach](#the-approach) · [Experiment plan](#experiment-plan) · [References](#references)

---

## The problem

An autonomous car has to know where objects are in 3D space to avoid collisions. LiDAR measures this accurately, but it is expensive, and relying on it alone is a risk if it fails. Cameras are cheap and already everywhere.

The difficulty is **depth**. Many different 3D scenes can produce the same image, so estimating distance from one picture is an ill-posed problem.

## Three papers, three ideas

| Paper | Main idea | Role in this project |
|---|---|---|
| **Objects as Points** (CenterNet) [1] | Describe each object by its centre point | Base detector |
| **Is Pseudo-LiDAR Needed?** (DD3D) [2] | Learn depth first, then detection | Depth pre-training |
| **Disentangling Monocular 3D Detection** [3] | Separate the parts of the loss from each other | Planned improvement of the loss |

### CenterNet: objects as points

![Street scene with 3D bounding boxes and object centre points](images/centernet_3d_detection.png)

*3D boxes on a street scene. The dots mark object centres. Figure: Zhou et al. [1]*

Most detectors work with a large number of candidate boxes. CenterNet takes a simpler route:

| | One-stage detectors | Two-stage detectors | CenterNet |
|---|---|---|---|
| **An object is** | A box | A box | A point |
| **How it is found** | Slide anchors over all possible positions and sizes, then classify them | Recompute the image features for each candidate box, then classify it | Find the peaks in a heat map |
| **Removing duplicates (NMS)** | Usually needed | Usually needed | Not needed |

How it works:

1. The network turns the image into a heat map.
2. Each peak in the heat map is the centre of an object.
3. Size, depth, 3D dimensions and orientation are predicted directly at that point.

All of this takes a single pass through the network.

### DD3D: do we need pseudo-LiDAR?

Pseudo-LiDAR methods estimate depth from an image, turn it into a point cloud and run a LiDAR detector on it. DD3D combines their main advantage with the simplicity of an end-to-end detector:

| | Pseudo-LiDAR | Simple end-to-end detectors | DD3D |
|---|---|---|---|
| **Stages** | Two | One | One |
| **Benefits from depth pre-training** | Yes | No | Yes |
| **Main weakness** | Depth errors carry over, tends to overfit, more complex | Cannot make use of large amounts of raw data | Depth from one image remains difficult |

![DD3D network with a feature pyramid and heads for classification, 2D and 3D detection](images/dd3d_architecture.png)

*DD3D architecture. Figure: Park et al. [2]*

The network looks at the image at several scales (feature pyramid, FPN). At each scale, the heads predict:

| Head | Output |
|---|---|
| **Classification** | Object class |
| **2D detection** | 2D box and centre-ness |
| **3D detection** | 3D box, dense depth and a confidence score |

The **dense depth** output is what makes the depth pre-training possible. DD3D also uses the camera intrinsics to scale the predicted depth, so it can handle different cameras.

---

## The approach

In CenterNet, depth is one extra output and hard to learn. So the network learns depth **first** and starts the detection training with that knowledge.

```mermaid
flowchart LR
    A[RGB images] --> B[Depth pre-training]
    B --> C[Saved weights]
    C --> D[CenterNet training]
    D --> E[3D bounding boxes]
```

| Step | What the network learns | Starts from | Result |
|---|---|---|---|
| **1. Depth pre-training** (DD3D) | How far away things are | RGB images | Saved weights |
| **2. 3D detection** (CenterNet) | Where objects are in 3D | RGB images and the saved weights | 3D bounding boxes |

**Hypothesis:** with this head start, CenterNet detects objects more accurately and trains faster.

## Experiment plan

1. Train CenterNet **without** depth pre-training as the baseline.
2. Train CenterNet **with** depth pre-training.
3. Compare the two.
4. Add the disentangled loss to CenterNet.
5. Evaluate all versions.

## References

1. X. Zhou, D. Wang and P. Krähenbühl, [Objects as Points](https://arxiv.org/abs/1904.07850), 2019
2. D. Park et al., [Is Pseudo-Lidar Needed for Monocular 3D Object Detection?](https://arxiv.org/abs/2108.06417), ICCV 2021
3. A. Simonelli et al., [Disentangling Monocular 3D Object Detection](https://arxiv.org/abs/1905.12365), ICCV 2019
