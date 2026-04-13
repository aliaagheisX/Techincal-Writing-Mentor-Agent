# Background and Context
Recent visual loop closure detection methods show a great potential in optimizing efficency of visual simultaneous localization and mapping (SLAM), by decreasing the accumulated error of camera pose and the map. However, we identify two challenges in these methods 1) distraction causes by partial occlusion of dynamic objects, and 2) confusion causes by similar place structures.

# Aim
To address these challenges, we propse a novel muli-scale semantic aware model architecture PlaceNet for loop closure detection.

# Methods

To increase semantic awarness, we developed a deep convolution auto-encoder model that has a semantic fusion layer inside the encoder to generate semantic-aware feature representations. Then, we trained PlaceNet to generate grayscale channel that highlights dynamic objects in the scene to avoid distraction. After that, we applied principle component analysis (PCA) to eliminate redundancy in extracted features, and used multiple vairants of scene as input to train the model so it outputs scale-invariant features.

# Results
PlaceNet achieves competitve results compared to state-of-the-art models on both outdoor and indoor benchmarks, demonstrating its generalization ability and robustness.