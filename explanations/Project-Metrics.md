This section provides a brief overview of the key metrics utilized in the project for evaluating the performance of the machine learning models. 

# Metric Short Descriptions
This project focues on the following evaluation metrics. 

## Accuracy
is the simple ratio of correctly predicted observations to the total observations. One may think that, if we have high accuracy then our model performs the best. However this is only true if the dataset is symmetric where values of false positive and false negatives are almost same. For example, if we consider a scenario where out of 100 values, 95 values belong to one class. In this case, our model can easily get 95% accuracy by simply predicting every data point belonging to the one class. \
As we have seen in the [**Data Exploration**](training-and-analysis/Data-Exploration) section, the dataset is highly imbalanced. Therefore, accuracy is not a good metric to evaluate the performance of our models. Nevertheless, it is still used as a baseline metric to compare the performance of the models.

## Precision
is the ratio of correctly predicted positive observations to the total predicted positive observations. The question that this metric answers is: "Of all the values that the model predicted as positive, how many are actually positive?" \
In our case, the model should predict a label for the given content of an abstract. If the model predicts a label different from the true label, that's not a problem, as the label is intented to just be a suggestion for a human annotator. 

## Recall
is the ratio of correctly predicted positive observations to the all observations in actual class. The question recall answers is: "Of all the values that are actually positive, how many did the model predict as positive?" 

## ROC AUC
the receiver operating characteristic curve is a plot of the true positive rate (y-axis) against the false positive rate (x-axis). The larger the area under the curve, the better the model is at distinguishing between the two classes. A perfect model would have a ROC AUC equal to 1, whereas a purely random model would have a ROC AUC equal to 0.5. For interpreting the ROC curve, we can use the following rule of thumb: the closer the curve is to the top-left corner, the better the model is. [3]

## AUC PR
the precision-recall curve is a plot of the precision (y-axis) and the recall (x-axis) for different thresholds, much like the ROC curve. A high area under the curve represents both high recall and high precision. For interpreting the PR curve, we can use the same rule as for the ROC curve: the closer to the top-right corner, the better, with the top-right corner representing perfect precision and recall. [2]

## F-beta
is a weighted harmonic mean of precision and recall. Depending on the beta value we can give more weight to either precision or recall. With a higher beta value we give more weight to recall, whereas with a lower beta value we give more weight to precision. \
In this project we use three different beta values: 0.5, 1, and 2. The F0.5 score weighs precision higher than recall, which means that it focuses on minimizing false positive. The F1 score harmonizes precision and recall, providing a balanced measure of their harmonic mean. The F2 score weighs recall higher than precision which means that it focuses on minimizing false negatives. [2] \
In the case of the F-beta score we use two different approaches to calculate the multiclass score. The Macro-F1-Score which calculates the F1 score for each class and then takes the mean of all F1 scores but weights each class the same. The Weighted-F1-Score which calculates the F1 score for each class and then takes the mean of all F1 scores weighted by the number of samples in each class. [1]

## MCC
the matthew correlation coefficient describes the correlation between the prediction and the true labels where strong correlation implies that two variables strongly agree, therefore the prediction values will be very similar to the actual classification. The MCC score is a value between -1 and 1 where 1 is a perfect prediction, 0 is a random prediction and -1 is a perfect inverse prediction. [1]


# Application on the project
Our project has a multiclass classification problem which means that we have more than two classes to predict. Each of the metrics mentioned above have a multiclass variant which we use in our project. \
When tuning machine learning models, a metric needs to be chosen to optimize the model for. In our case we have a highly imbalanced dataset, therefore a appropriate metric needs to be chosen. The accuracy metric is not suitable for our dataset because, as mentioned above it performs poorly on imbalanced datasets. The precision and recall metrics are more suitable for our dataset as they are not affected by the imbalance of the dataset. The F-beta score combines precision and recall into one metric and will therefore be used for tuning the models. Particualrly we use the weighted F1 score as it is more suitable for imbalanced datasets. 

------------
**Sources:** \
[1] [arXiv:2008.05756v1](https://arxiv.org/abs/2008.05756v1) [stat.ML] \
[2] [Advanced Evaluation Metrics for Imbalanced Classification](https://medium.com/cuenex/advanced-evaluation-metrics-for-imbalanced-classification-models-ee6f248c90ca) (Tiwari), 2023 \
[3] [Tour of Evaluation Metrics for Imbalanced Classification](https://machinelearningmastery.com/tour-of-evaluation-metrics-for-imbalanced-classification/) (Brownlee), 2020 
