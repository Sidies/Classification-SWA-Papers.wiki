Random Forest is one of the conventional methods for text classification that was tried out. In the following the results of the Random Forest classifier are presented.

## Configuration
As mentioned in the [**Training Configuration**](training-and-analysis/analysis/training-configuration) wiki page, the training was done using the mentioned Jupyter template and applied on 6 different vectorization techniques: Count Vectorizer, TF-IDF Vectorizer, Word2Vec, FastText, GloVe and Ada-002.

### Search Space

>**INFO** The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space [**read more**](explanations/Model-Pipeline)

The search space for the classifier is defined as follows:
```Python
    'n_estimators' : [10, 500],
    'criterion' : ['gini', 'entropy'],
    'max_depth' : [None],
    'min_samples_split' : [2, 20],
    'min_weight_fraction_leaf' : [0.0, 0.2],
    'max_features' : ['sqrt', 'log2'],
    'min_impurity_decrease' : [0.0, 0.02],
    'bootstrap' : [True, False],
    'oob_score' : [True, False],
    'ccp_alpha' : [0.0, 0.02],
    'max_samples' : [None],
    'class_weight' : ['balanced', 'balanced_subsample'],
```

## Results
The following plot shows the results of the training process. It compares each of the vectorization techniques trained with the best parameters found with the mentioned configuration. The plot shows the different metrics used to evaluate the model that were mentioned in the [**project metrics**](explanations/Project-Metrics) wiki page: `weighted-f-measure, average-f-measure, f1-score, f2-score, f0.5-score, accuracy, precision, recall, roc-auc, mcc`. The optimization metric used for the tuning process was the weighted-f-measure.

>**INFO** If you are interested in the baseline performance compared to the tuned performance, you can find the results in the corresponding notebook in the `notebooks/3_model_training` directory.

<div align="center">
    <img src="../../uploads/analysis/random_forest/overall.png" width=850>
</div>

The plot's results show that looking at the optimization metric `weighted-f-measure` all vectorization techniques are relatively close together ranging from 0.646 to 0.7 with the CountVectorizer having the best performance and the Ada002 technique following on the lower end. Looking at the other metrics, the distribution shifts. For the other f-measures and the recall metric the TfidfVectorizer outperforms the other techniques by a large margin. Interestingly the TfidfVectorizer performs the second worst in the precision metric with all word-embeddings but FastText performing the best.

The plot below shows the runtimes of the different vectorization techniques. The runtimes are measured in seconds. The plot shows that the GloVe-300d and the FastText model have the longest runtimes by far. Both bag-of-words techniques have a very short runtime in comparison. 

>**INFO** The training was done using the same server with the same configuration. But because the server can be used by other users, this can introduce noise in the results as the server conditions may differ from one training to another.

<div align="center">
    <img src="../../uploads/analysis/naive_bayes/runtimes.png" width=700>
</div>

Overall the TfidfVectorizer technique has the best performance even though it is a close call with the CountVectorizer technique. The TfidfVectorizer technique has a short runtime and a much better performance in the f-measures and recall metric. This makes the TfidfVectorizer technique the best performing technique for the Random Forest classifier.

### Best parameters

>**INFO** All parameters used in the training process and it's evaluation results can be found in the corresponding spreadsheet in the `reports/spreadsheets` directory.

In the following we take a look at the best parameters found for the best vectorization technique which is **TfidfVectorizer**. 

| text_cleaning | lemmatization | preprocessor__select_columns__columns | preprocessor__vectorizer__apply__analyzer | preprocessor__vectorizer__apply__binary | preprocessor__vectorizer__apply__lowercase | preprocessor__vectorizer__apply__ngram_range | preprocessor__vectorizer__apply__stop_words | preprocessor__vectorizer__apply__strip_accents | optuna iterations | estimator__n_estimators | estimator__criterion | estimator__max_depth | estimator__min_samples_split | estimator__min_weight_fraction_leaf | estimator__max_features | estimator__min_impurity_decrease | estimator__bootstrap | estimator__oob_score | estimator__ccp_alpha | estimator__max_samples | estimator__class_weight |
|---------------|---------------|---------------------------------------|-------------------------------------------|------------------------------------------|---------------------------------------------|-----------------------------------------------|----------------------------------------------|----------------------------------------------|-------------------|-----------------------|---------------------|--------------------|---------------------|-------------------------------|-----------------------------|-------------------|---------------------------|-------------------|---------------------|--------------------------|-------------------------|
| False         | True          | ['content', 'sentence_index']         | word                                      | False                                    | False                                       | (1, 1)                                        | english                                      | ascii                                        | 300               | 368                   | entropy             | None                 | 10                  | 0.00033417171052299284        | sqrt                        | 0.00037023465942591133       | True              | True             | 0.001323106255002733 | None                     | balanced_subsample |

- **text_cleaning** is a boolean parameter that indicates whether to apply some basic text cleaning operations such as removing punctuation, digits, and whitespace.
- **lemmatization** is a boolean parameter that indicates whether to apply lemmatization to the text, which is the process of reducing words to their base or dictionary form.
- **preprocessor__select_columns__columns** is a list of column names that specifies which columns of the input data frame to use as features.
- **preprocessor__vectorizer__apply** is a dictionary of parameters that configures the vectorizer to transform the text into numerical vectors. Some of the parameters are:
    - **analyzer**: the level of analysis to perform, such as word or character.
    - **binary**: whether to use binary occurrence counts or term frequencies.
    - **lowercase**: whether to convert all characters to lowercase before tokenizing.
    - **ngram_range**: the lower and upper boundary of the range of n-values for different n-grams to be extracted.
    - **stop_words**: a list of words that will be removed from the tokenized text.
    - **strip_accents**: whether to remove accents and perform other character normalization.
- **optuna iterations** is the number of trials to run for hyperparameter optimization using Optuna, which is a framework for automated machine learning.
- **estimator** is a dictionary of parameters that configures the machine learning model to use for classification or regression. Some of the parameters are:
    - **n_estimators**: the number of trees in the ensemble.
    - **criterion**: the function to measure the quality of a split, such as gini or entropy.
    - **max_depth**: the maximum depth of a tree.
    - **min_samples_split**: the minimum number of samples required to split an internal node.
    - **min_weight_fraction_leaf**: the minimum weighted fraction of the sum total of weights required to be at a leaf node.
    - **max_features**: the number of features to consider when looking for the best split.
    - **min_impurity_decrease**: a node will be split if this split induces a decrease of the impurity greater than or equal to this value.
    - **bootstrap**: whether bootstrap samples are used when building trees.
    - **oob_score**: whether to use out-of-bag samples to estimate the generalization accuracy.
    - **ccp_alpha**: complexity parameter used for Minimal Cost-Complexity Pruning. The subtree with the largest cost complexity that is smaller than ccp_alpha will be chosen. 
    - **max_samples**: if bootstrap is True, the number of samples to draw from X to train each base estimator.
    - **class_weight**: weights associated with classes in the form {class_label: weight}. If not given, all classes are supposed to have weight one.

The table above shows, that most text preprocessing steps like lemmatization, removing stop words and accents from the data improves the performance of the model. But cleaning the text (removing html, punctuations, numbers and whitespaces) and lowercasing the text does not improve the performance of the model. Interestingly the training process determined, that removing the `title` column from the data is the best choice. Looking at the Random Forest parameters, the `entropy` criterion in combination with the `sqrt` max_features and a `n_estimators` of close to 360 had the best performance. Interestingly the class_weight parameter was set to `balanced_subsample` which means that all classes are treated equally even though the training data is imbalanced.