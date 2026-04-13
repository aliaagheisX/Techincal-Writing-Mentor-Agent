# Divide Original Abstract
## 1. Background \& Context
The recent success of large vision language models shows great potential in driving the agent system operating on user interfaces. 
However, we argue that the power multimodal models like GPT-4V as a general agent on multiple operating systems across different applications is largely underestimated due to the lack of a robust screen parsing technique capable of: 
1) reliably identifying interactable icons within the user interface, and 
2) understanding the semantics of various elements in a screenshot and accurately associate the intended action with the corresponding region on the screen. 
## 2. Object \& Aim
To fill these gaps, we introduce OMNIPARSER, a comprehensive method for parsing user interface screenshots into structured elements, 
which significantly enhances the ability of GPT-4V to generate actions that can be accurately grounded in the corresponding regions of the interface. 
## 3. Methods
We first curated an interactable icon detection dataset using popular webpages and an icon description dataset. 
These datasets were utilized to fine-tune specialized models: 
a detection model to parse interactable regions on the screen and a caption model to extract the functional semantics of the detected elements. 
## 4. Results
OMNIPARSER significantly improves GPT-4V’s performance on ScreenSpot benchmark. 
And on Mind2Web and AITW benchmark, OMNIPARSER with screenshot only input outperforms the GPT-4V baselines requiring additional information outside of  screenshot.


# My writing
## 1. Background \& Context
Large vision language models are showing great potential on graphical user interface (GUI) automation tasks. Yet, we noticed that models are suffering from: 
1) Identify location of interactable componenets on screen.
2) Identify semantics of ui components and connect them to the task.

## 2. Object \& Aim
This paper introduce OMNIParser, a framework to enhance models capabilities of grounding screen areas to the requested task.

## 3. Methods
We first collected an icon detection dataset from popular websites and an icon description dataset. 
Then, finetuned two custom models: a detection model to parse screen into interactale components, and caption model to write functional description of each componenet.

## 4. Results
The proposed frawework improved GPT-4V's performance on ScreenSpot, Mind2Web and ATIW benchmark. OMNIParser with screenshot only as input outperforms the GPT-4V baseline using additional inputs.