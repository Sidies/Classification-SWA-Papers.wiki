In this wiki page the important data structures and functions for the implementation of the ModelPipeline that is used throughout this project for the training process of the conventional models are explained. This page explains the following data structures:
* [**ModelPipeline**](#modelpipeline)
* [**PipelineFactory**](#pipelinefactory)
* [**Transformers**](#pipeline-transformers)

The UML diagram below shows the ModelPipeline and the PipelineFactory class. The ModelPipeline class is the main class that is used for the training of the models. The PipelineFactory class is used to save the best configurations of the models and create a ModelPipeline object with these configurations. Both classes are further explained in the sections down below.

<div align="center">
<img src="uploads/model_pipeline/uml_modelpipeline_factory.png" width="750">
</div>

# ModelPipeline
The ModelPipeline class serves as a framework that enables modular training, saving, and evaluation of the models. A model pipeline consists of multiple transformer steps that are chained together to transform the data and finally fit on the model. The ModelPipeline class is implemented in the `model_pipeline.py` file which can be found in the `src/pipeline` folder. The ModelPipeline is built on top of the sklearn.Pipeline, which allows chaining multiple transformers together and then fitting them on a model. The ModelPipeline class extends the sklearn.Pipeline class and allows for a flexible way to add or remove transformers with the help of the `add_new_step(transformer, name)` and `remove_step(name)` methods. A ModelPipelines final estimator may also be changed flexibly by using the `change_estimator(estimator)` method. With the help of this implementation new transformers can easily be swapped which can be handy for example using a loop that tries out different kind of transformers.

### EvaluationMethod parameter
An important parameter of the ModelPipeline is the `EvaluationMethod`. Depending on this parameter the ModelPipeline will use a different type of method to train and evaluate the model. The following evaluation methods are implemented:

**BASIC** \
Which is a basic train and test split implementation for training the data using the `train_test_split()` function from the sklearn library.

**CROSS_VALIDATION** \
Which is a cross validation implementation for training the data using the `cross_validate()` function from the sklearn library. The amount of folds and the random seed can be set with the `folds` and `random_state` parameters. The cross validation applies a stratified k-fold cross validation, which means that the folds are made by preserving the percentage of samples for each class.

**GRID_SEARCH** \
Which is a grid search implementation for training the data using the `GridSearchCV()` function from the sklearn library. The parameters that should be tuned can be set with the `param_grid` parameter.

**OPTUNA** \
This is an Optuna search implementation for training the data. The implementation of this method took the longest effort. The idea behind this implementation was to make the Optuna search run as easily as the GridSearch. By default, Optuna expects the user to write an `Objective(trial)` function in which parameter suggestions for each value to be tuned are proposed with a method provided by Optuna such as `trial.suggest_int()` or `trial.suggest_categorical()`. This `Objective(trial)` function is then called by Optuna and the parameter suggestions are proposed by Optuna. In the ModelPipeline implementation, however, it is not necessary for the user to write this potentially complicated objective function. Only the parameters to be tuned need to be passed with a `param_grid` parameter. The ModelPipeline implementation then takes care of extracting the parameters with their type and providing suggestions. This makes the Optuna search very flexible and easy to apply and scale to other models. The search space for the Optuna model is defined as a dictionary with the parameter names as keys and the search space as values. The categorical parameters have to be defined as a list of possible values. The numerical parameters have to be defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space.

### The run() method
The ModelPipelines `run()` method is the main method that is used to train and evaluate the model. Depending on the `EvaluationMethod` parameter the ModelPipeline will start a dedicated method for training and evaluating the model. For the model training the `pipeline` class from the sklearn library is used. It is initialized with the collection of transformers and the final estimator the ModelPipeline received before it's `run()` method is called. After the model training is done, the final model is evaluated using the metrics defined in the `performance_metrics` dictionary. By default this dictionary is filled with the metrics mentioned in the [**project metrics**](explanations/project-metrics) wiki page. The results of the evaluation are then saved in the `validation_performance_scores` dictionary which can easily be accessed on a ModelPipeline instance after the `run()` method is called. The format of this dictionary can also be used in the methods of the `src/visualization/visualization.py` file to easily create plots comparing the metrics.

After the `run()` method has been called the model has been fit and can be used to make predictions. For this the ModelPipeline has a `predict()` method that can be used to get a prediction from the final model.

### Logging of results
Logging the training process of the ModelPipeline is another important feature. For this the ModelPipeline has a `ss_logger` attribute which is of type `SpreadsheetLogger` and passed in the creation of the ModelPipeline instance. The `SpreadsheetLogger` can be found in the `src/logging/spreadsheet_logger.py` file and is used to log the configuration and results of the training and hyperparameter search process in a dedicated Excel file. These excel files can be found in the `reports/spreadsheets` folder.

# PipelineFactory
The PipelineFactory class has two main usages. The first usage is to save the best configurations for each `ModelType`. These best configurations have been manually set by training the models with different configurations and comparing the results. The analysis for the models can be found in the corresponding wiki pages for each model type. A configuration may include the best performing vectorizer, the best performing preprocessing method(s), and the best performing hyperparameters for the type of the model. The second usage of the PipelineFactory is to create a new ModelPipeline instance using the `create_pipeline(X_train, y_train, model_type, **kwargs)` method. It takes the training data, the labels and a `ModelType` parameter as input and returns a ModelPipeline instance which is prebuilt with the best configurations for the given `ModelType`. 

The PipelineFactory also includes the methods necessary for saving and loading a ModelPipeline. The `save(modelPipeline, path)` method takes a ModelPipeline and saves it at the specified location. For this project the default location is the `models` folder. The `load(path)` method takes a path and loads the ModelPipeline that is saved at the specified location.

# Pipeline Transformers
Transformers are used in the ModelPipeline to transform the data into a format that can be used by the models. The transformers are chained together in the ModelPipelines `steps` attribute and are applied on the data in the order they are chained together. Because the ModelPipeline is based on the sklearn Pipeline class, the transformers used in the ModelPipeline are also based on the sklearn transformers. A selection of the transformers can be seen in the UML diagram below. The transformers are implemented in the `src/pipeline/pipeline_transformers.py` file. 

**ColumnKeeper** \
The ColumnKeeper transformer is used to keep a selection of columns from a pandas DataFrame. This transformer is used to keep the columns that are needed for the training of the models. The columns that should be kept can be set with the `columns` parameter.

**LemmatizerTransformer** \
The LemmatizerTransformer is used to lemmatize the text data. This transformer is used to lemmatize the text data before it is vectorized. The lemmatization is done using the `WordNetLemmatizer()` from the nltk library and applied on the columns that are specified in the `columns` parameter.

**TextCleanTransformer** \
The TextCleanTransformer is used to clean the text data. It applies lowercase conversion, html removal, punctuation removal, number removal and whitespace removal. The columns that should be cleaned can be set with the `columns` parameter.

**StopWordRemover** \
The StopWordRemover is used to remove stop words from the text data. For the removal of the stopwords the `stopwords` list from the nltk library is used. The columns that this transformer should be applied to can be set with the `columns` parameter.

**FastTextVectorizer** \
The FastTextVectorizer is used to vectorize the text data using the FastText word embeddings from the gensim library. The FastText word embeddings are trained on the training data and then used to vectorize the text data. 

**Word2VecVectorizer** \
The Word2VecVectorizer is used to vectorize the text data using the Word2Vec word embeddings from the gensim library. The Word2Vec word embeddings are trained on the training data and then used to vectorize the text data. This implementation is also used for the pre trained GloVe embeddings from the [Stanford NLP group](https://nlp.stanford.edu/projects/glove/).

This is just a selection of some of the most important transformers used in the project. If you are interested in the other transformers and the implementation of the transformers mentioned above, please have a look at the `src/pipeline/pipeline_transformers.py` file.

<div align="center">
<img src="uploads/model_pipeline/uml_transformers.png" width="750">
</div>

