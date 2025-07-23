This wiki page is used to analyze the results of the models. As mentioned in the [**Training Approach**](training-and-analysis/Training-Approach.md) wiki page, this wiki page refers to the "Comparison" (third) step of the training approach which can be seen in the image below. The comparison is about visualizing and comparing the results of the conventional and transformer approach.

<div align="center">
    <img src="../uploads/training_approach/approaches.png" width="550">
</div>

## Problem
A thorough introduction to the problem can be found in the [**Home**](home) wiki page. In short, the aim for this project is to train multiple models that can predict labels out of the sentences of an abstract. 

From this, multiple questions arise:
1. Are machine learning models suitable for the task of predicting labels out of sentences?
2. Which machine learning models and techniques are best suited for this task?
3. Are complex transformer based models better suited for this task than conventional machine learning models?

The following sections will answer these questions.

## Selecting the models to compare
In the conventional approach, numerous models have been trained on the training dataset, employing various vectorization and preprocessing techniques. These models were tuned using the Optuna search algorithm to identify the optimal configuration for each of them. A comprehensive breakdown of this approach can be found in the [**Training Configuration**](training-and-analysis/Training-Configuration.md) wiki page.

To facilitate model comparison, the most effective vectorization technique for each model was determined. If you wish to delve into the methodology behind this selection process, please refer to the wiki page mentioned above, as well as the respective wiki pages for each model. Below are the vectorization techniques that were determined as the best choice for each model:

| Model                        | Vectorizer       |
|------------------------------|------------------|
| Naive Bayes                  | CountVectorizer  |
| Logistic Regression          | Ada002           |
| Support Vector Classifier    | Ada002           |
| Decision Tree                | TfidfVectorizer  |
| Random Forest                | TfidfVectorizer  |
| LightGBM                     | CountVectorizer  |
| XGBoost                      | CountVectorizer  |
| Multilayer Perceptron        | CountVectorizer  |

From the table above, it can be seen that the bag-of-words techniques `CountVectorizer` and `TfidfVectorizer` vectorization techniques perform the best for most of the conventional models. Looking at the more complex word-embedding techniques, the `Ada002` performs the best on logistic regression and SVC.

For the transformer based approach, a BERT model has been trained on the training dataset and hyperparameter tuned using Optuna search. The whole approach in detail can be seen in the [**Bert**](training-and-analysis/analysis/bert) wiki page. 

## Comparison of the baseline models
For comparing the models with each other, a baseline for each of the conventional models has been determined first. A baseline is a model that is trained on the training dataset without any hyperparameter tuning, that means it is trained using the default parameters. Because most of the models require numerical data, the data has been vectorized using the `CountVectorizer` technique, but no other preprocessing techniques have been applied on the data. A bar chart of the baselines can be seen in the image below. 

<div align="center">
    <img src="../uploads/result_analysis/baseline_comparison.png" width="900">
</div>

The plot shows 9 different models trained on the same training dataset with default parameters. The X-axis lists common data science metrics, while the Y-axis shows the value of the metric. The metrics are explained in the [**Project Metrics**](explanations/Project-Metrics) wiki page. The weighted-f-measure has been chosen as the most appropriate to evaluate the models because it is able to take into account the imbalance of the dataset. Looking at this score shows, that most models have a score about 0.7 which is a good indication that the models are able to predict the labels out of the sentences. The `Logistic Regression`, `XGBoost` and `LGBM` models have the highest score. 

In the provided training dataset the labels `Focus, Results, Replication Package, Limitation, Future Work` are underrepresented. This can be seen in the [**Data Exploration**](training-and-analysis/data-exploration) wiki page. This results in an imbalance of the dataset. To evaluate the models on a more balanced dataset, in the plot below the results of the baseline models have been evaluated on the training dataset without the mentioned labels which results in a more balanced dataset.

<div align="center">
    <img src="../uploads/result_analysis/baseline_comparison_without_underrepresented.png" width="900">
</div>

As it can be seen in the plot above, the evaluation metrics have improved for all models. Metrics that are affected by imbalance now have a higher score. This goes to show that having more data for the underrepresented labels would improve the overall performance of the models. 

## Comparison of the tuned models
After the baselines have been determined, the models have been tuned using the Optuna search algorithm. Furthermore using GridSearchCV the best possible preprocessing techniques have been determined for each model. The results of the best performing model for each of the model types can be seen in the plot below.

<div align="center">
    <img src="../uploads/result_analysis/final_comparison.png" width="900">
</div>

If you are interested how much the tuning and different vectorization techniques improved the performance for each individual model, you can find the results in the corresponding wiki pages for each model. In the following we take a overall look comparing the best performing models of each model type.

As expected through the process of tuning and selecting the best preprocessing steps, the scores for each model have been improved. The overall best performing model is the `BERT` classifier which is part of the transformer based approach. But the conventional models are not far behind. The `Logistic Regression` and `Support Vector Classifier` models using the `Ada002` word-embeddings technique are the best performing conventional models. `XGBoost`, `LightGBM` and `Multilayer Perceptron` are following with the bag-of-words technique as the best performing vectorization technique.

>**INFO** The training times for the models are not shown here because they are not representative. The reason for this is that the training environment has been used by other people during the training of the models which resulted in inconsistent training times. Still the training times for the individual models are more representative as they were trained in a shorter time frame after another. These can be found in the corresponding wiki pages for each model.

## Conclusion
The results show that using machine learning models for the task of predicting labels out of abstract sentences is a suitable approach. The models are able to predict the labels with a good performance. The best performing model is the `BERT` classifier which is part of the transformer based approach. Ouf of all the models that were tried out this approach is the most resource intensive. Using word-embedding techniques on conventional models uses less resources with a comparable performance. The most effective word-embedding technique is the `Ada002` model from OpenAI. Unfortunately it is not open source and therefore not available for everyone. The bag-of-words techniques use the least resources and are easy to implement. Looking at the results they had the worst performance but overall still a good performance. 

## Project Emission

>**IMPORTANT** The following section shows the project emission of the conventional approach only. The transformer based approach has not been tracked because the tracking library was only included after the training of the BERT model was finished.

The projects emission has been tracked using the [codecarbon](https://mlco2.github.io/codecarbon) library. The results can be found in the `reports/codecarbon/emission.cv` file. The following data has been summarized from the emission data using the `notebooks/4_visualization/codecarbon_emission.ipynb` Jupyter notebook.

| Amount of projects | Total duration | Total emissions (kgCO2) | Total cpu energy (kWh) | Total ram energy (kWh) | Total energy consumed (kWh) |
|--------------------|----------------|-------------------------|-------------------------|-------------------------|------------------------------|
| 48                 | 303.91        | 13.84                   | 13.26                   | 24.62                   | 37.88                        |

In the following image the top 10 projects with the highest emissions are shown.

<div align="center">
    <img src="../uploads/result_analysis/top_emissions.png" width="400">
</div>