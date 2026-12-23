# Advanced Analysis of Brain and Behavior Project
## Predicting traits and disorders using neural patterns during gaming
Using an EEG dataset fetched from OpenNeuro (Markiewicz et al., 2021), we created an interactive paper as a jupyter notebook, which investigates whether Barrat Impulsivity Scale (BIS-11), Difficulty in Emotional Regulation Scale (DERS) and Internet Gaming Disorder (IGD20) can be predicted as being high or low using neurophysiological markers. The dataset used in this study contained 64 channel EEG recordings of 23 participants collected while they played six matches of Honour of Kings during which kill, death, game victory and game loss events were marked. Along with these recordings came eyes open and eyes closed EEG resting states for each participant, as well as their demographic information and scores related to gaming addiction, impulsivity, and emotional regulation (the aforementioned questionaires) (Li et al., 2025).

Dataset can be found at: https://openneuro.org/datasets/ds005520/versions/1.0.1

The Notebook contains the full preprocessing pipeline of EEG recordings, the feature extraction process, the machine/deep learning pipelines and SHAP values for explainability.

## References
Markiewicz, C. J., Gorgolewski, K. J., Feingold, F., Blair, R., Halchenko, Y. O., Miller, E., Hardcastle, N., Wexler, J., Esteban, O., Goncalves, M., Jwa, A., & Poldrack, R. (2021). The OpenNeuro resource for sharing of neuroscience data. eLife, 10, e71774. https://doi.org/10.7554/eLife.71774
Li, H., Yang, J., Lv, Z., Wan, L., Wang, W., Li, D., Zhou, D., & Kuang, L. (2025). EEG dataset from playing Multiplayer Online Battle Arena games in natural settings. Scientific Data, 12(1), 1129. https://doi.org/10.1038/s41597-025-05435-5
