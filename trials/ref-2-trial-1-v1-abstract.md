# Background \& Context
The recent approaches for GUI automation tasks using VLMs showing great potential. However, these approachs are lacking generalization by depending on textual representations of screen or action spaces that associated with certain interfaces, and rely heavy on closed models for reasoning and planning limiting advancnment in planning.

# Aim
To address this challenges, we propose a unified vision framework AUGVIS that works on images only, and unified action space.

# Methods
We collected a large-scale cross-platform dataset with grounding and reasoning annotations. Then, we developed a novel two-staged training pipeline 1) enhance grounding capabilities, and 2) focus on reasoning and planning.

# Results
AUGVIS achieved state-of-the-art results on ScreenSpot, Mind2Web, and Mind2Web-online benchmarks. Makes it the first fully open-source pipeline that outperform all closed-source agents.