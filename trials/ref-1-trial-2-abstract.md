# Background & Context
Large vision language models (LVLM) are showing great potential in automating graphical user interface (GUI) automation tasks across different platforms. However, this models are suffering from identifying the exact coordinates of interactable components on the screen, and from understanding the semantics around the components. 

# Aim & Objective
To fill this gaps, this paper proposes a framework OMNIPARSER, a reliable screen parsing method to enhance LVLM abilities of grounding requested action to feasible step.

# Methods
We collected a dataset of screens with their icons' coordinates and textual description foeach icon. Then, we fine-tuned two custom models: 1) detect locations of icons and 2) extract textual representation foreach icon. After that we compared LVLM with OMNIPARSER on different benchmarks. 

# Results
The GPT-4V with OMNIPARSER achieved better results than the vanilla GPT-4V on ScreenSpot, Mind2Web, and AITW benchamrks.
