The Multilayer Perceptron classifier is one of the conventional methods for text classification that was tried out. In the following the results of the Multilayer Perceptron classifier are presented.

## Configuration
As mentioned in the [**Training Configuration**](training-and-analysis/analysis/training-configuration) wiki page, the training was done using the mentioned Jupyter template and applied on 6 different vectorization techniques: Count Vectorizer, TF-IDF Vectorizer, Word2Vec, FastText, GloVe and Ada-002.

### Search Space

>**INFO** The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space [**read more**](explanations/Model-Pipeline)

The search space for the classifier is defined as follows:
```Python
    'hidden_layer_sizes': [(10, 10), (50, 50), (100, 100)],
    'activation': ['relu', 'tanh', 'logistic'],
    'solver': ['adam', 'sgd'],
    'alpha': [1e-4, 1e-1],
    'learning_rate': ['constant', 'invscaling', 'adaptive'],
    'learning_rate_init': [1e-3, 1e-1],
    'max_iter': [100, 500]
```

## Results
The following plot shows the results of the training process. It compares each of the vectorization techniques trained with the best parameters found with the mentioned configuration. The plot shows the different metrics used to evaluate the model that were mentioned in the [**project metrics**](explanations/Project-Metrics) wiki page: `weighted-f-measure, average-f-measure, f1-score, f2-score, f0.5-score, accuracy, precision, recall, roc-auc, mcc`. The optimization metric used for the tuning process was the weighted-f-measure.

>**INFO** If you are interested in the baseline performance compared to the tuned performance, you can find the results in the corresponding notebook in the `notebooks/3_model_training` directory.

<div align="center">
    <img src="../../uploads/analysis/mlp/overall.png" width=850>
</div>

Looking at the results in the plot above, it is apparent, that the bag-of-words techniques perform slightly better than the more complex word-embedding techniques. The CountVectorizer technique has the best performance with a weighted-f-score of 0.76 with the TfidfVectorizer following close behind. The Ada002 technique has the worst performance across most metrics by a large margin. The other word-embedding techniques perform close to the bag-of-words techniques with a weighted-f-score of 0.71.

In the plot below the runtimes of the different vectorization techniques are shown. The runtimes are measured in seconds. The plot shows that the Tf-Idf and the GloVe models had the longest runtimes. The CountVectorizer has the shortest runtimes.

<div align="center">
    <img src="../../uploads/analysis/mlp/output.png" width=700>
</div>

To sum the results up the CountVectorizer achieved the best results with a short runtime. This makes the CountVectorizer the best performing technique for the Multilayer Perceptron classifier.

### Best parameters

>**INFO** All parameters used in the training process and it's evaluation results can be found in the corresponding spreadsheet in the `reports/spreadsheets` directory.

In the following we take a look at the best parameters found for the best vectorization technique which is **CountVectorizer**.

| text_cleaning | lemmatization | preprocessor__select_columns__columns | preprocessor__vectorizer__apply__binary | preprocessor__vectorizer__apply__lowercase | preprocessor__vectorizer__apply__ngram_range | preprocessor__vectorizer__apply__stop_words | preprocessor__vectorizer__apply__strip_accents | optuna iterations | estimator__hidden_layer_sizes | estimator__activation | estimator__solver | estimator__alpha | estimator__learning_rate | estimator__learning_rate_init | estimator__max_iter |
|---------------|---------------|---------------------------------------|------------------------------------------|---------------------------------------------|-----------------------------------------------|----------------------------------------------|----------------------------------------------|-------------------|-----------------------------|----------------------|-----------------|------------------|--------------------------|-----------------------------|--------------------|
| False         | True          | ['content', 'title', 'sentence_index'] | True                                     | False                                       | (1, 1)                                        | None                                         | ascii                                        | 100               | (50, 50)                    | tanh                 | sgd             | 0.07290047947896403 | constant                 | 0.038341439817874495     | 307                |

- **text_cleaning** is a boolean parameter that indicates whether to apply some basic text cleaning operations such as removing punctuation, digits, and whitespace.
- **lemmatization** is a boolean parameter that indicates whether to apply lemmatization to the text, which is the process of reducing words to their base or dictionary form.
- **preprocessor__select_columns__columns** is a list of column names that specifies which columns of the input data frame to use as features.
- **preprocessor__vectorizer__apply** is a dictionary of parameters that configures the vectorizer to transform the text into numerical vectors. Some of the parameters are:
    - **binary**: whether to use binary occurrence counts or term frequencies.
    - **lowercase**: whether to convert all characters to lowercase before tokenizing.
    - **ngram_range**: the lower and upper boundary of the range of n-values for different n-grams to be extracted.
    - **stop_words**: a list of words that will be removed from the tokenized text.
    - **strip_accents**: whether to remove accents and perform other character normalization.
- **optuna iterations** is the number of trials to run for hyperparameter optimization using Optuna, which is a framework for automated machine learning.
- **estimator** is a dictionary of parameters that configures the machine learning model to use for classification or regression. Some of the parameters are:
    - **hidden_layer_sizes**: the number of neurons in each hidden layer. For example, (50, 50) means two hidden layers with 50 neurons each.
    - **activation**: the activation function for the hidden layer, such as tanh or relu.
    - **solver**: the solver for weight optimization, such as sgd (stochastic gradient descent) or adam.
    - **alpha**: the L2 regularization term on weights.
    - **learning_rate**: the learning rate schedule for weight updates, such as constant or adaptive.
    - **learning_rate_init**: the initial learning rate used. It controls the step-size in updating the weights.
    - **max_iter**: the maximum number of iterations. The solver iterates until convergence or this number of iterations.

Looking at the best parameters found, we can see that applying text cleaning (removing punctuation, digits, and whitespace) and removing stop words did not improve the performance of the model. But applying lemmatization and removing accents did improve the performance of the model. Interestingly the best performance was achieved keeping all the columns 'content', 'title', 'sentence_index' as features. Looking at the best parameters found for the MLP classifier during the Optuna search we can see that the maximum amount of iterations should be about 300. The activation function should be tanh and the solver should be sgd. 
