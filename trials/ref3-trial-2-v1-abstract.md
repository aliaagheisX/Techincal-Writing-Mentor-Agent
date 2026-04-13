# Background and Context

Visual loop detection methods play a great role in optimize visual simultaneouse localization and mapping (SLAM) by minimize accumlated errors in camera pose and map using previously detected scenes. However, these methods face two main challenges 1) partial occlusion of the scene by dynamic objects, and 2) perceptual aliasing by similar place structures.

# Aim

To address this challenges, we developed a novel plug-and-play visual loop detection architecture that generate scale-invariant, and semantic-awarness feature representations to avoid distraction caused by dynamic objects.

# Methods
We developed a deep convolutional auto-encoder networks, its encoder incorporates fusion layer 