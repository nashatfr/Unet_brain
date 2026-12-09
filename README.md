# 🧠 Brain Tumor Segmentation with U-Net

A from-scratch implementation of the **U-Net** architecture for segmenting brain tumors in MRI scans, built with TensorFlow/Keras.

## The Problem

Brain tumors must be located and outlined precisely for diagnosis, treatment planning, and monitoring. Doing this by hand, slice by slice, is slow and varies between experts. **Semantic segmentation** automates it: the model labels every pixel of an MRI image as either *tumor* or *background*, producing a mask that outlines the tumor region.

## The U-Net Architecture

U-Net is an encoder–decoder convolutional network designed for biomedical image segmentation. Its name comes from its U-shaped structure:

- **Encoder (contracting path):** repeated blocks of two 3×3 convolutions with ReLU and batch normalization, each followed by 2×2 max pooling. The spatial size shrinks while the number of filters grows (64 → 128 → 256 → 512), capturing *what* is in the image.
- **Bottleneck:** the deepest layer (1024 filters) holds the most abstract features.
- **Decoder (expanding path):** transposed convolutions upsample the feature maps back to the original resolution, recovering *where* things are.
- **Skip connections:** encoder feature maps are concatenated with the matching decoder layers, restoring fine spatial detail lost during downsampling and improving gradient flow.
- **Output:** a 1×1 convolution with a sigmoid activation produces a per-pixel tumor probability, thresholded at 0.5 to get the final mask.

The model has about **31 million parameters** and takes 256×256 RGB images as input.

## Training

| Setting | Value |
|---|---|
| Input size | 256 × 256 × 3 |
| Batch size | 40 |
| Optimizer | Adamax (learning rate 0.001) |
| Loss | Dice loss (negative Dice coefficient) |
| Augmentation | rotation, shifts, shear, zoom, horizontal flip |
| Epochs | **30** |

> **Why only 30 epochs?** Training was limited by Google Colab's GPU usage limits. Training for more epochs should improve the predicted masks and raise the IoU and Dice scores.

## Evaluation Metrics

- **Dice coefficient:** overlap between predicted and true masks (1 = perfect).
- **IoU (Intersection over Union):** a stricter overlap measure.
- **Pixel accuracy:** reported for completeness, but inflated because most pixels are background. Dice and IoU are the meaningful metrics here.

## Results (Test Set)

| Metric | Score |
|---|---|
| Dice coefficient | **0.8142** |
| IoU | **0.6929** |
| Pixel accuracy | 0.9973 |
| Loss (Dice loss) | -0.8141 |

*The loss is negative because it is defined as the negative Dice coefficient, so lower is better.*

created 1-7-2026
