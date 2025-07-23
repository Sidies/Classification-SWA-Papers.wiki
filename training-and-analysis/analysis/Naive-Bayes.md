Naive Bayes is one of the conventional methods for text classification that was tried out. In the following the results of the Naive Bayes classifier are presented.

## Configuration
As mentioned in the [**Training Configuration**](training-and-analysis/analysis/training-configuration) wiki page, the training was done using the mentioned Jupyter template and applied on 6 different vectorization techniques: Count Vectorizer, TF-IDF Vectorizer, Word2Vec, FastText, GloVe and Ada-002.

### Search Space

>**INFO** The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space [**read more**](explanations/Model-Pipeline)

The search space for the Naive Bayes classifier is rather simple as the model does not have many parameters to tune. The search space is defined as follows:
```Python
"alpha": [0, 1.4],
"fit_prior": [True, False],
```	

## Results
The following plot shows the results of the training process. It compares each of the vectorization techniques trained with the best parameters found with the mentioned configuration. The plot shows the different metrics used to evaluate the model that were mentioned in the [**project metrics**](explanations/Project-Metrics) wiki page: `weighted-f-measure, average-f-measure, f1-score, f2-score, f0.5-score, accuracy, precision, recall, roc-auc, mcc`. The optimization metric used for the tuning process was the weighted-f-measure.

>**INFO** If you are interested in the baseline performance compared to the tuned performance, you can find the results in the corresponding notebook in the `notebooks/3_model_training` directory.

<div align="center">
    <img src="../../uploads/analysis/naive_bayes/overall.png" width=850>
</div>

The plot's results show that the best performing vectorization technique is the **CountVectorizer** with a `weighted-f-measure` of 0.721. The technique consistently shows the best performance across all metrics but the `roc-auc` metric. The Tfidf vectorization technique performs the second best with a score of 0.696. Thus, the bag-of-words techniques have achieved the best results. The Word2Vec is the best performing word-embedding technique with a score of 0.664 with the other technique falling behind by a large margin. This concludes that the bag-of-words techniques are the best performing techniques for the Naive Bayes classifier.

The plot below shows the runtimes of the different vectorization techniques. The runtimes are measured in seconds. The plot shows that the GloVe-300d and the FastText vectorization techniques have the longest runtimes by far. The bag-of-words techniques have the a very short runtime in comparison. The Ada002 vectorization technique has the shortest runtime for the word-embedding techniques.

>**INFO** The training was done using the same server with the same configuration. But because the server can be used by other users, this can introduce noise in the results as the server conditions may differ from one training to another.

<div align="center">
    <img src="../../uploads/analysis/naive_bayes/runtimes.png" width=700>
</div>

### Best parameters

>**INFO** All parameters used in the training process and it's evaluation results can be found in the corresponding spreadsheet in the `reports/spreadsheets` directory.

In the following we take a look at the best parameters found for the best vectorization technique which is **CountVectorizer**. 

| text_cleaning | lemmatization | preprocessor__select_columns__columns | preprocessor__vectorizer__apply__analyzer | preprocessor__vectorizer__apply__binary | preprocessor__vectorizer__apply__lowercase | preprocessor__vectorizer__apply__ngram_range | preprocessor__vectorizer__apply__stop_words | preprocessor__vectorizer__apply__strip_accents | optuna iterations | estimator__alpha | estimator__fit_prior |
|---------------|---------------|---------------------------------------|-------------------------------------------|------------------------------------------|---------------------------------------------|-----------------------------------------------|----------------------------------------------|----------------------------------------------|-------------------|-----------------|---------------------|
| False         | False         | ['content', 'sentence_index']         | word                                      | True                                     | False                                       | (1, 1)                                        | None                                         | ascii                                        | 300               | 0.30928555049798534 | True                |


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
    - **alpha**: the additive smoothing parameter for Laplace smoothing. A larger value reduces overfitting by smoothing the probabilities of each class.
    - **fit_prior**: whether to learn class prior probabilities or not. If false, a uniform prior will be used.

The table above shows, that most types of text preprocessing like cleaning the text (removing html, punctuations, numbers and whitespaces), lowercasing, lemmatization and removing stop words did not improve the performance of the model. The only text preprocessing step applied was `strip_accents` which removes accents from the data. Interestingly the training process determined, that removing the `title` column from the data is the best choice.
Regarding the Naive Bayes parameters the `fit_prior` parameter was set to `True` and the `alpha` parameter is close to 0.3
