LightGBM is one of the conventional methods for text classification that was tried out. It is a gradient boosting framework that uses tree based learning algorithms. In the following the results of the LightGBM classifier are presented.

>**IMPORTANT** Because the server environment had issues running the LightGBM model, only the GloVe embedding was trained on the server. The other techniques were trained on a local machine. Because of this, if you are interested of comparing the runtimes with other models, the times are not comparable. Because the local machine is not as powerful, the amount of Optuna iterations and folds were reduced. Still the results of the models metrics are comparable.

## Configuration
As mentioned in the [**Training Configuration**](training-and-analysis/analysis/training-configuration) wiki page, the training was done using the mentioned Jupyter template and applied on 6 different vectorization techniques: Count Vectorizer, TF-IDF Vectorizer, Word2Vec, FastText, GloVe and Ada-002.

### Search Space

>**INFO** The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space [**read more**](explanations/Model-Pipeline)

The search space for the classifier is defined as follows:
```Python
    'boosting_type' : ['gbdt', 'dart', 'rf'],
    'num_leaves' : [10, 100],
    'max_depth' : [1, 100],
    'learning_rate' : [1e-2, 1e-1],
    'n_estimators' : [50, 500],
    'subsample' : [0.5, 1.0],
    'colsample_bytree' : [0.5, 0.9],
    'reg_alpha' : [0.0, 1e-2],
    'reg_lambda' : [0.0, 1e-2],
```

## Results
The following plot shows the results of the training process. It compares each of the vectorization techniques trained with the best parameters found with the mentioned configuration. The plot shows the different metrics used to evaluate the model that were mentioned in the [**project metrics**](explanations/Project-Metrics) wiki page: `weighted-f-measure, average-f-measure, f1-score, f2-score, f0.5-score, accuracy, precision, recall, roc-auc, mcc`. The optimization metric used for the tuning process was the weighted-f-measure.

>**INFO** If you are interested in the baseline performance compared to the tuned performance, you can find the results in the corresponding notebook in the `notebooks/3_model_training` directory.

<div align="center">
    <img src="../../uploads/analysis/lightgbm/overall.png" width=850>
</div>

The plot's results show that for the weighted-f-measure, which was used for the optimization during the Optuna search, all vectorization techniques are relatively close together ranging from 0.71 to 0.56 with the CountVectorizer and TfidfVetroizer having the best performance and the Ada002 transformer-based technique following closely behind. Looking at the other metrics, the distribution shifts. For the other f-measures and the recall metric both bag-of-words techniques outperform the transformer-based techniques with the CountVectorizer having the best performance. 

The plot below shows the runtimes of the different vectorization techniques. The runtimes are measured in seconds. The plot shows that out of the transfromer-based techniques, the Ada002 and GloVe-300d model have the longest runtimes. Looking at the bag-of-words techniques their runtimes are short in comparison with the TfidfVectorizer having the shortest runtime. 

<div align="center">
    <img src="../../uploads/analysis/lightgbm/runtimes.png" width=700>
</div>

To sum the results up the CountVectorizer and TfidfVectorizer techniques achieved the best results with a short runtime. This makes the bag-of-words techniques the best performing techniques for the LightGBM classifier. Because the CountVectorizer technique outperforms the TfidfVectorizer technique in most metrics, it is the best performing bag-of-words technique for the LightGBM classifier.

### Best parameters

>**INFO** All parameters used in the training process and it's evaluation results can be found in the corresponding spreadsheet in the `reports/spreadsheets` directory.

In the following we take a look at the best parameters found for the best vectorization technique which is **CountVectorizer**.

| text_cleaning | lemmatization | preprocessor__select_columns__columns | preprocessor__vectorizer__apply__binary | preprocessor__vectorizer__apply__lowercase | preprocessor__vectorizer__apply__ngram_range | preprocessor__vectorizer__apply__stop_words | preprocessor__vectorizer__apply__strip_accents | optuna iterations | estimator__boosting_type | estimator__num_leaves | estimator__max_depth | estimator__learning_rate | estimator__n_estimators | estimator__subsample | estimator__colsample_bytree | estimator__reg_alpha | estimator__reg_lambda |
|---------------|---------------|---------------------------------------|------------------------------------------|---------------------------------------------|-----------------------------------------------|----------------------------------------------|----------------------------------------------|-------------------|-------------------------|----------------------|---------------------|--------------------------|------------------------|-------------------|---------------------------|--------------------|--------------------|
| False         | True          | ['content', 'title', 'sentence_index'] | False                                    | True                                        | (1, 2)                                        | None                                         | ascii                                       | 150               | gbdt                    | 81                   | 81                  | 0.06447038134701734      | 413                    | 0.9578578719796168  | 0.7138027605150548       | 0.009968427890468763  | 0.008394647461013113 |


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
    - **boosting_type**: the type of boosting algorithm to use, such as gbdt (gradient boosting decision tree) or dart (dropout additive regression tree).
    - **num_leaves**: the maximum number of leaves in one tree.
    - **max_depth**: the maximum depth of a tree.
    - **learning_rate**: the shrinkage rate or learning rate for each tree.
    - **n_estimators**: the number of trees in the ensemble.
    - **subsample**: the fraction of samples to be used for fitting the individual base learners.
    - **colsample_bytree**: the fraction of features to be used for fitting the individual base learners.
    - **reg_alpha**: the L1 regularization term on weights.
    - **reg_lambda**: the L2 regularization term on weights.

Looking at the best parameters found for the Optuna Search, applying text cleaning (removing html, punctuations, numbers and whitespaces) and lowercasing did not improve the performance. But lemmatizing the data and removing accents from the data improved the performance. Interestingly the training process determined, that keeping all the columns 'title', 'content' and 'sentence_index' is the best. Looking at the LightGBM parameters the best boosting_type is gbdt, the number of estimators should be close to 400 and the max depth about 80.
