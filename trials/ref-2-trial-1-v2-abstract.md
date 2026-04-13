# Background \& Context
The recent approaches for GUI automation tasks using VLMs showing great potential. However, we argue that there are 2 main limitations of current approaches 1) generalization limitation caused by dependence on textual representations of screen and action spaces that are associated with certain interfaces, and 2) reasoning capabilities limitation causedby reliance on closed models for reasoning.

# Aim
To address this challenges, we propose a unified vision framework AGUVIS that operates on sceen images, unified action space and inner model monologue.

# Methods
We collected a large-scale cross-platform dataset with grounding and reasoning annotations. Then, we developed a novel two-stage training pipeline 1) enhance grounding capabilities, and 2) focus on reasoning and planning.

# Results
AGUVIS achieved state-of-the-art results on ScreenSpot, Mind2Web, and Mind2Web-online benchmarks. Makes it the first fully open-source autonomous vision-based GUI agent that outperform all closed-source agents.