# Heart Attack Detection

[Português and project credits](README.md) · [UMC Summit poster](poster/poster_preview.jpg)

This team project compares support vector machines on 1,319 records. The authors presented it at the fourth UMC Summit. It is a classroom experiment and has no clinical validation.

## Method

The stratified split reserves 264 records for testing and 1,055 for training. A pipeline standardizes the features. Compare the original RBF model with the linear kernel selected through five-fold cross-validation.

## Reproduce

Install the Python dependencies with pip install -r requirements.txt. In Jupyter, open [the notebook](notebooks/heart_attack_svm.ipynb) and run the cells in order. See [the data dictionary](data/README.md) for input fields. Refer to the Portuguese README for the original dataset citation, licensing and limitations.
