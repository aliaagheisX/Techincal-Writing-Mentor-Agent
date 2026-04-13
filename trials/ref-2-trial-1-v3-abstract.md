# Background  Context

R approaches for GUI automation tasks using VLMs show great potential. However, we identify two main limitations of current approaches 1) generalization limitation caused by dependence on textual representations of screen and action spaces that are associated with certain interfaces, and 2) reasoning capabilities limitation caused by reliance on closed models for reasoning.

# Aim

To address these challenges, we propose a unified vision framework AGUVIS that operates on screen images, unifies action space and incorporates structured reasoning via inner monologue.

# Methods

We collected a large-scale cross-platform dataset with grounding and reasoning annotations. Then, we developed a novel two-stage training pipeline first stage to enhance grounding capabilities, and second stage focuses on reasoning and planning.

# Results

AGUVIS achieves state-of-the-art results on ScreenSpot, Mind2Web, and Mind2Web-online benchmarks, making it the first fully autonomous vision-based GUI agent that operates without closed-source models.