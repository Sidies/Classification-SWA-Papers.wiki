As part of this project a user-interaction-application is provided which can be used to gather predictions from the best classifiers trained. The application is a simple python application that can be used by researchers to automatically assign labels to their abstracts. In the following the application is explained in detail.

## Introduction
The application is a simple command line application that guides the user through the process of gathering predictions for abstracts. After starting the application, you will be asked to input the title, sentence and the sentence index of the abstract. 
* **Title**: The title of the abstract
* **Sentence**: The sentence of the abstract to be labeled 
* **Sentence Index**: The index of the sentence in the abstract

After inputting the data, the application will output the predicted labels for the sentence by going through all models the application has loaded. An example can be seen in the image below.

<div align="center">
    <img src="../uploads/application/usage.png" width=600>
</div>

## Installation
First off, the project has to be installed and the environment be prepared. If you have not done this yet, please follow the steps outlined in the [**Project Installation**](explanations/project-installation) wiki page.

After you have done these steps the application is ready to go. You may follow with the next steps below.

## Preparation
The application is either able to train new models or load already trained models. If you would like to provide the application with your own set of models you can do so by placing the models in the `models/frontend_application` directory.

During the startup the application will look for models in the mentioned directory above. If it finds models, it will load them and use them for the predictions. If it does not find a model, the model will be trained and saved in the `models/frontend_application` directory using the best parameters found during the analysis of this project which is saved in the `PipelineFactory` class in the `src/pipeline/pipeline_factory.py` file. An example of this process can be seen in the image below. 

<div align="center">
    <img src="../uploads/application/startup.png" width=600>
</div>

By default, the application will try to load the full list of models the `PipelineFactory` ([read more](explanations/Model-Pipeline)) class is compatible with. If you would like to select only a subset of models, you can do so using the `--models` argument. The argument takes a list of model names as input. 

The following command will only load the `naive_bayes` and `random_forest` models. Adapt the list of models to your liking.

```bash
py label_predicter.py --models naive_bayes random_forest
```

The full list of possible models can be read out by executing the following command:

```bash
py label_predicter.py --help
```

## Running the Application
To finally run the application and gather predictions, navigate to the `src/frontend` directory and execute the following command:

```bash
py label_predicter.py
```

The application should now start loading and training the models and guide you through the process of gathering predictions.



