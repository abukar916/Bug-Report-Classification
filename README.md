# Bug Report Classification: LR vs. NB

**Project Overview**
This tool automates the classification of GitHub issues into "Bug" or "Non-Bug" categories.
It compares a Logistic Regression (LR) solution against a Naive Bayes (NB) baseline using TF-IDF feature extraction.

**Dataset Details**
The experiment evaluates five major deep-learning frameworks:
* PyTorch
* TensorFlow
* Keras
* icubator-mxnet
* Caffe

  
**Project Artifacts**
* `lr_classification.py`: Proposed solution using Logistic Regression.
* `br_classification.py`: Lab baseline using Naive Bayes.
* `requirements.pdf`: Dependency specifications.
* `manual.pdf`: Execution instructions.
* `replication.pdf`: Step-by-step experimental reproduction guide.

**Statistical Analysis**
Performance is validated using the **Wilcoxon signed-rank test** ($p < 0.05$) across 10 repeated runs to ensure results are statistically significant.
