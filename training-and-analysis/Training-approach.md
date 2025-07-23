In this wiki page the training approach of the project is explained. The training approach is divided into two parts. The first part is the conventional approach, where multiple models are trained on the training dataset and compared to each other. The second part is the transformer approach, where a transformer model is trained on the training dataset and compared to the conventional models.

The overall training approach is visualized in the following figure:
1. First a exploration of the training dataset is undertaken. This exploration is used to get a better understanding of the dataset and to find out if there are any issues with the dataset. This exploration is documented in the [**Data Exploration**](training-and-analysis/data-exploration) wiki page.
2. Next the conventional and the transformer approach are applied on the training dataset. 
3. After the models for both approaches are trained, the results of the models are compared to each other. This comparison is documented in the [**result analysis**](training-and-analysis/result-analysis) wiki page.
4. Finally the models are deployed in the [**user interaction application**](application/user-interaction-application) which gives the user a prediction for their input using these models.

<div align="center">
    <img src="../uploads/training_approach/approaches.png" width="550">
</div>

# Conventional Approach
The conventional approach is the first approach taken in this project. It includes the training of multiple conventional classification models on the training dataset. Multiple models were trained on the training dataset and compared to each other. The following conventional classification models are used in this project:
1. Multinominal Naive Bayes
2. Logistic Regression
3. Support Vector Classifier
4. Decision Tree Classifier
5. Random Forest Classifier
6. XGBoost Classifier
7. LightGBM Classifier
8. Neural Network

For training the mentioned models a plan has been created that lays out the initial steps taken to approach the training of the models. The initial situation that the plan assumes is an empty project. This plan can be seen in the following figure:

1. The first step had the greatest effort. Here, the data structures necessary for a documented, scalable, modular, and repeatable execution of the project were created. For this purpose, the [**Model Pipeline**](explanations/model-pipeline) was developed together with a [**logging system**](explanations/project-reports-and-logs). Additionally multiple transformers were developed to transform the data into a format that can be used by the models which can easily added to the model pipeline. The logging system is used to document the execution of the Model Pipeline and to save the results of the models. The application of these developed structures is finalized in a Jupyter template, which enables consistent training, saving, and evaluation of the models. This template is documented in the [**training configuration**](training-and-analysis/analysis/training-configuration) wiki page.
3. The second step includes a initial training of the models using the default parameters. This is done to get a first impression of the models and to get a baseline for the models. Models that did not perform well in this initial impression were excluded from further training. For this comparison the model pipeline was used.
4. In the third step the template mentioned in the first step is applied on every model type. This includes the training with different vectorization and preprocessing methods, hyperparameter tuning, and evaluation of the models. The results of this step are documented in the corresponding wiki pages for each model type. The final results of this step includes the best performing model for each model type. 
5. In the fourth step the best performing models of each model type are compared to each other. This comparison is done to conclude on the best performing model type for the training dataset. The results of this comparison are documented in the [**result analysis**](training-and-analysis/result-analysis) wiki page.
6. In the fifth step the configurations of the best performing models are saved in the `PipelineFactory()` class for easy retraining of the models. More about this class can be found in the [**Model Pipeline**](explanations/model-pipeline) wiki page.

<div align="center">
<img src="../uploads/training_approach/conventional.png" width="600">
</div>

# Transformer Approach
The transformer approach is the second approach taken in this project. It includes the training of a transformer model on the training dataset which is then compared to the best conventional models mentioned above. The following transformer based model has been used in this project:
1. Bidirectional Encoder Representations from Transformers (BERT)

>**INFO** The implementation of the BERT model is further explained in the [**BERT**](training-and-analysis/analysis/bert) wiki page.

The following approach that is shown in the image below has been used to train the BERT model:
1. Development of the BERT model implementation using the pytorch and Huggingface libaries and applying the logging system mentioned in the conventional approach. 
2. Defining a set of parameters for the hyperparameter tuning of the BERT model.
3. Training the BERT model using the hyperparameter tuning parameters with Optuna search and the logging system.
4. Adding the best performing BERT model configuration to the `PipelineFactory()` class for easy retraining of the model.

<div align="center">
<img src="../uploads/training_approach/tranformerBERT.png" width="600">
</div>

# Comparison of the approaches
The comparison of the transformer to the conventional models is done in the [**result analysis**](training-and-analysis/result-analysis) wiki page. Because the training of these methods is different, the template mentioned in the first step of the conventional approach is not used. Instead the training of these models is documented in the corresponding wiki pages for each model type. 