The BERT model is a transformer based model that uses the BERT architecture and therefore part of the transformer based approach mentioned in the [**Training Approach**](training-and-analysis/Training-approach) wiki page. In the following the results of the BERT model are presented and analyzed.

## Implementation
Because the BERT model training process works differently compared to the conventional methods, the training process has not been implemented using the [**Model Pipeline**](explanations/Model-Pipeline) class. Instead the training process has been implemented in the `src/models/bert_model.py` file based on pytorch and the [**Huggingface Transformers**](https://huggingface.co/transformers/) library. 

The BERT model is trained using a pre-trained `BertForSequenceClassification` model that has been fine-tuned for the specific task of the project. The model is trained using cross-entropy as a loss function and the Adam optimizer as an optimizer. 

A "early-stopping" mechanism is implemented which stops the training process after either the models performance didn't improve for a specified number of epochs, the model has reached a specific number of epochs or the model didn't reach a specified early stopping score after 3 epochs. 

Additionally the training is implemented using a k-fold-cross-validation approach. The data is split into 5 folds using the `StratifiedKFold` class from the `sklearn` library. The folds are then iterated over and the model is trained on each fold. The model with the best performance is then saved and used for the predictions.

The parameters of the model have been tuned using [Optuna](https://optuna.readthedocs.io/en/stable/index.html) search in a Jupyter notebook found in the `notebooks/3_model_training/bert` directory.

## Training Process

>**INFO** Logs of the full training process can be found in the `reports/logs` directory.

The training process has been implemented in the `notebooks/3_model_training/bert/training.ipynb` Jupyter notebook. 
The BERT model implementation has four parameters that can be tuned. The search space for the Optuna search has been set to the following:

```Python
    'learning_rate' : [1e-8, 1e-4],
    'dropout_rate' : [0.1, 0.5],
    'weight_decay' : [1e-8, 1e-2]
```

## Results
The results of the bert model training have been tracked in a Excel spreadsheet found in the `reports/spreadsheets/bert` directory. The final tuned models evaluation results can be found in the following plot:

>**INFO** If you are interested in a comparison with the other models have a look at the [**Result Analysis**](training-and-analysis/result-analysis) wiki page.

<div align="center">
    <img src="../../uploads/analysis/bert/performance.png" width=700>
</div> 

## Best parameters
The best parameters found during the tuning process are the following:

```Python
    'learning_rate': 1.257916885904505e-05,
    'dropout_rate': 0.4733354137662287,
    'weight_decay': 9.680329665609501e-05
```	

It has to be said that the tuning process was done using only a limited amount of Optuna iterations due to limited available resources. It is therefore possible that the tuning process did not find the best parameters for the model. Additionally the BERT model is a complex model which includes random initialization of the model parameters. This means that the model performance can vary from one training to another even if the same parameters are used.