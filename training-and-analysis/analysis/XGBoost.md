XGBoost is one of the conventional methods for text classification that was tried out. In the following the results of the XGBoost classifier are presented.

>**IMPORTANT** Because the server environment had issues running the LightGBM model, the Tfidf and Word2Vec techniques have been trained on a local machine. Because of this, if you are interested of comparing the runtimes with other models, the times are not comparable. Because the local machine is not as powerful, the amount of Optuna iterations and folds were reduced. Still the results of the models metrics are comparable.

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
    <img src="../../uploads/analysis/xgboost/overall.png" width=850>
</div>

Looking at the results of the plot all vectorization techniques are relatively close together ranging from 0.75 to 0.71 when looking at the weighted-f1-score which was used for the optimization of the Optuna Search. When looking at the other metrics, the distribution shifts. For the other f-measures and the recall metric both bag-of-words techniques outperform the transformer-based techniques with the CountVectorizer having the best performance. In case of the word-embeddings, their is no clear winner as every technique's scores are close together across the metrics.

The plot below shows the runtimes of the different vectorization techniques. The runtimes are measured in seconds. The plot shows that the Tf-Idf and the word2vec techniques have the longest runtimes. As mentioned in the beginning, the Tf-Idf and word2vec techniques were trained on a local machine and therefore can't be compared with the other models. Looking at the models trained on the more powerful server, the GloVe-300d model has the longest runtime with the CountVectorizer and the Ada002 model having the shortest runtime.

<div align="center">
    <img src="../../uploads/analysis/xgboost/runtimes.png" width=700>
</div>

To sum the results up both the bag-of-words and word-embedding techniques achieved similar results. But the CountVectorizer method gives the best performance across most metrics with a short runtime which makes it the best performing technique for the XGBoost classifier.

### Best parameters

>**INFO** All parameters used in the training process and it's evaluation results can be found in the corresponding spreadsheet in the `reports/spreadsheets` directory.

In the following we take a look at the best parameters found for the best vectorization technique which is **CountVectorizer**.

| text_cleaning | lemmatization | preprocessor__select_columns__columns | preprocessor__vectorizer__apply__analyzer | preprocessor__vectorizer__apply__binary | preprocessor__vectorizer__apply__lowercase | preprocessor__vectorizer__apply__ngram_range | preprocessor__vectorizer__apply__stop_words | preprocessor__vectorizer__apply__strip_accents | optuna iterations | estimator__max_depth | estimator__n_estimators | estimator__learning_rate | estimator__subsample | estimator__colsample_bytree | estimator__reg_alpha | estimator__reg_lambda |
|---------------|---------------|---------------------------------------|-------------------------------------------|------------------------------------------|---------------------------------------------|-----------------------------------------------|----------------------------------------------|----------------------------------------------|-------------------|---------------------|-------------------------|--------------------------|-------------------|---------------------------|--------------------|--------------------|
| False         | True          | ['content', 'title', 'sentence_index'] | word                                      | True                                     | True                                        | (1, 2)                                        | None                                         | None                                         | 100               | 17                  | 222                     | 0.08299007542909427    | 0.559061709515891 | 0.5856622909830949        | 0.00025770776106062964 | 0.00526642396190809 |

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
    - **max_depth**: the maximum depth of a tree.
    - **n_estimators**: the number of trees in the ensemble.
    - **learning_rate**: the shrinkage rate or learning rate for each tree.
    - **subsample**: the fraction of samples to be used for fitting the individual base learners.
    - **colsample_bytree**: the fraction of features to be used for fitting the individual base learners.
    - **reg_alpha**: the L1 regularization term on weights.
    - **reg_lambda**: the L2 regularization term on weights.

Looking at the best parameters found during the Optuna Search, applying text cleaning (removing html, punctuations, numbers and whitespaces), removing stop words and accents from the data did not improve the performance of the model. But lemmatizing and lowercasing the data did improve the performance. Interestingly the training process determined, that keeping all the columns 'title', 'content' and 'sentence_index' is the best. Looking at the XGBoost parameters the best max depth is about 20 and the number of estimators should be close to 200.

