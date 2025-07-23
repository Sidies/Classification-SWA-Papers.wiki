This wiki serves as a comprehensive guide to the project which is focused on training a Natural Language Processing (NLP) model for automatic annotation of scientific paper abstracts. It provides detailed information about the project, including its motivation, the problem it seeks to solve, its benefits, and the steps to replicate the work. The structure of this wiki aims to guide users through the process, from installing the required dependencies to creating a classification model for personal use. It also includes resources documenting the project's approach, from data exploration and preprocessing to model training and evaluation, as well as result analysis and troubleshooting. This wiki is designed to be a helpful resource for anyone interested in the field of automated abstract annotation.

## Content of the wiki

### Training and Analysis
1. [**Data Exploration**](training-and-analysis/data-exploration)
1. [**Training Approach**](training-and-analysis/training-approach)
1. **Conventional Model Training and Evaluation**
    1. [**Training Configuration**](training-and-analysis/analysis/training-configuration)
    1. [**Naive Bayes**](training-and-analysis/analysis/naive-bayes)
    1. [**Logistic Regression**](training-and-analysis/analysis/logistic-regression)
    2. [**Support Vector Classifier**](training-and-analysis/analysis/support-vector-classifier)
    3. [**Decision Tree**](training-and-analysis/analysis/decision-tree)
    3. [**Random Forest**](training-and-analysis/analysis/random-forest)
    3. [**XGBoost**](training-and-analysis/analysis/xgboost)
    3. [**LightGBM**](training-and-analysis/analysis/lightgbm)
    3. [**Multilayer Perceptron**](training-and-analysis/analysis/multilayer-perceptron)
1. **Transformer based Model Training and Evaluation**
    1. [**Bert**](training-and-analysis/analysis/bert)
1. [**Result Analysis**](training-and-analysis/result-analysis)

### Application
1. [**User Interaction Application**](application/user-interaction-application)

### Explanations
1. [**Project Installation**](explanations/project-installation)
1. [**Project Metrics**](explanations/project-metrics)
1. [**Project Reports and Logs**](explanations/project-reports-and-logs)
1. [**Label Description**](explanations/label-description)
1. [**Data Sources**](explanations/data-sources)
2. [**Model Pipeline**](explanations/model-pipeline)

## Motivation for this project
In the face of an ever-increasing volume of scientific literature, maintaining the consistency and accuracy of abstracts that meet established standards is a daunting task. This project aims to provide an automated solution to assist research teams in the creation of their abstracts by automatically assigning labels to each sentence. The labels would represent different aspects of the abstract such as the introduction, research objective, methodology, results, and conclusion. By evaluating the distribution of these labels in their abstract, researchers can assess whether their summary adheres to a structured format and conforms to accepted standards.

## Describing the problem
The task of manually annotating sentences within scientific paper abstracts is both labor-intensive and time-consuming. Each sentence requires careful reading and understanding in its context before it can be accurately labeled, necessitating a high degree of domain knowledge, interpretive skills, patience, and attention to detail. The complexity and nuances of language, particularly in scientific literature, further compound this challenge. A single sentence could be interpreted in multiple ways, potentially fitting into different labels depending on its context within the abstract. For example, a sentence may outline a research method while simultaneously hinting at the research objective. Deciding on the most appropriate label demands a deep comprehension of the overarching narrative of the abstract – a task that is challenging even for human annotators, and significantly more so for an automated system. Moreover, the structure and writing style of abstracts can greatly vary between different fields, and even among individual authors within the same field. Therefore, the machine learning models designed for this task needs to be robust enough to accommodate this diversity, and flexible enough to adapt to a wide array of writing styles and conventions.

## Proposed solution
The proposed solution is to train multiple machine learning models that predict labels out of the abstract's sentences. For this we define, that a "good" abstract should include for each of the following labels at least one sentence: 

<div align="center">
    <img src="uploads/home/labels.png" width="650">
</div>

A description for each of the labels can be found in the [**Label Description**](explanations/label-description) wiki page. By predicting these labels for each sentence, we can evaluate the distribution of the labels in the abstract and assess whether the abstract adheres to a structured format. For this a [**user application**](application/user-interaction-application) has been developed that allows the user to input a sentence of an abstract to get a label prediction for it. Additionally the project provides a in depth analysis on multiple machine learning models using different machine learning approaches to find the best performing models for this task.

## Benefits
The proposed automated labeling system presents several benefits for both authors and the broader scientific community.

1. Efficiency: By automating the process of labeling sentences in abstracts, researchers can save valuable time and effort that can be better spent on the core aspects of their research. This is particularly beneficial given the increasingly interdisciplinary nature of scientific research, where researchers often need to digest information from a wide range of sources.

2. Consistency: An automated labeling system can help ensure consistency in the structure of abstracts across different papers and fields. This can make it easier for readers to quickly understand the key points of a paper, and can also facilitate automated literature analysis and meta-analysis.

3. Standardization: By providing feedback on the structure of an abstract, the system can assist researchers in adhering to best practices for abstract writing. This can lead to higher-quality abstracts that more effectively communicate the essence of the research.

## Contact
For any questions or feedback, feel free to contact me at marco.schneider@student.kit.edu