# PSD-SSM

**Position–Scale Decoupled State-Space Motion Prediction for Multi-Object Tracking in UAV Videos**

PSD-SSM predicts a track's next bounding box from its recent history. Separate state-space streams model center displacement and changes in width and height. Their combined prediction provides the motion prior for two-stage association.

## Code availability

We are organizing the source files and preparing the documentation. We will release the full implementation in this repository upon acceptance of the paper.

## Datasets

The study uses [VisDrone](https://github.com/VisDrone/VisDrone-Dataset) and [UAVDT](https://sites.google.com/view/grli-uavdt/). Please obtain the videos and annotations from the dataset providers under their respective terms of use.
