Decision Tree is one of the conventional methods for text classification that was tried out. In the following the results of the Decision Tree classifier are presented.

## Configuration
As mentioned in the [**Training Configuration**](training-and-analysis/analysis/training-configuration) wiki page, the training was done using the mentioned Jupyter template and applied on 6 different vectorization techniques: Count Vectorizer, TF-IDF Vectorizer, Word2Vec, FastText, GloVe and Ada-002.

### Search Space

>**INFO** The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space [**read more**](explanations/Model-Pipeline)

The search space for the classifier is defined as follows:
```Python
'criterion': ['gini', 'entropy'],
'splitter': ['best', 'random'],
'max_depth' : [1, 100],
'min_samples_split' : [2, 20],
'min_weight_fraction_leaf' : [0, 1e-2],
'max_features' : [None, 'sqrt', "log2"],
'min_impurity_decrease' : [0.0, 1e-2],
'ccp_alpha' : [0.0, 1e-2],
'class_weight' : [None, 'balanced', 'balanced_subsample']
```	

## Results
The following plot shows the results of the training process. It compares each of the vectorization techniques trained with the best parameters found with the mentioned configuration. The plot shows the different metrics used to evaluate the model that were mentioned in the [**project metrics**](explanations/Project-Metrics) wiki page: `weighted-f-measure, average-f-measure, f1-score, f2-score, f0.5-score, accuracy, precision, recall, roc-auc, mcc`. The optimization metric used for the tuning process was the weighted-f-measure.

>**INFO** If you are interested in the baseline performance compared to the tuned performance, you can find the results in the corresponding notebook in the `notebooks/3_model_training` directory.

<div align="center">
    <img src="../../uploads/analysis/decision_tree/overall.png" width=850>
</div>

The plot's results show that the best performing vectorization technique is the **CountVectorizer** with a `weighted-f-measure` of 0.683 and the TfidfVectorizer closely following behind with a score of 0.671. The margin between both methods widens when looking at the other metrics. Looking at the other f-measures taken, the CountVectorizer performs a lot better than it's competitor techniques. Interestingly the CountVectorizer is outperformed in the `precision` metric by the TfidfVectorizer, the FastText and Ada002 techniques. Out of all word-embedding techniques the FastText technique performs the best with a score of 0.608. This concludes that the bag-of-words techniques are the best performing techniques for the Decision Tree classifier.

The plot below shows the runtimes of the different vectorization techniques. The runtimes are measured in seconds. The plot shows that the GloVe-300d model has the longest runtime by far but looking at the CountVectorizer technique, it has the second longest runtime. This is a interesting insight, the CountVectorizer technique has the best performance but also the second longest runtime with a fit time of about 34 seconds compared to a fit time of just 1.5 seconds for the TfidfVectorizer. The same can be said for the scoring time where the CountVectorizer technique takes 13 seconds compared to the TfidfVectorizer technique which takes just 0.9 seconds.

>**INFO** The training was done using the same server with the same configuration. But because the server can be used by other users, this can introduce noise in the results as the server conditions may differ from one training to another.

<div align="center">
    <img src="../../uploads/analysis/decision_tree/runtimes.png" width=700>
</div> 

Looking at the results from above the CountVectorizer technique has performed the best but only by a very small margin compared to the TfidfVectorizer which in turn has a much shorter runtime. This makes the TfidfVectorizer technique the best performing technique for the Decision Tree classifier.

### Best parameters

>**INFO** All parameters used in the training process and it's evaluation results can be found in the corresponding spreadsheet in the `reports/spreadsheets` directory.

In the following we take a look at the best parameters found for the best vectorization technique which is **TfidfVectorizer**.

| text_cleaning | lemmatization | preprocessor__select_columns__columns | preprocessor__vectorizer__apply__analyzer | preprocessor__vectorizer__apply__binary | preprocessor__vectorizer__apply__lowercase | preprocessor__vectorizer__apply__ngram_range | preprocessor__vectorizer__apply__stop_words | preprocessor__vectorizer__apply__strip_accents | optuna iterations | estimator__criterion | estimator__splitter | estimator__max_depth | estimator__min_samples_split | estimator__min_weight_fraction_leaf | estimator__max_features | estimator__min_impurity_decrease | estimator__ccp_alpha | estimator__class_weight |
|---------------|---------------|---------------------------------------|-------------------------------------------|------------------------------------------|---------------------------------------------|-----------------------------------------------|----------------------------------------------|----------------------------------------------|-------------------|---------------------|--------------------|---------------------|-------------------------------|-----------------------------|-------------------|---------------------------|--------------------|-------------------------|
| False         | False         | ['content', 'sentence_index']         | word                                      | False                                    | True                                        | (1, 1)                                        | None                                         | unicode                                      | 500               | gini                | best               | 88                  | 12                          | 0.004550029445028447          | None                        | 0.0012346930177727427       | 0.00033099377955283143    | None                   |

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
    - **criterion**: the function to measure the quality of a split, such as gini or entropy.
    - **splitter**: the strategy used to choose the split at each node, such as best or random.
    - **max_depth**: the maximum depth of a tree.
    - **min_samples_split**: the minimum number of samples required to split an internal node.
    - **min_weight_fraction_leaf**: the minimum weighted fraction of the sum total of weights required to be at a leaf node.
    - **max_features**: the number of features to consider when looking for the best split.
    - **min_impurity_decrease**: a node will be split if this split induces a decrease of the impurity greater than or equal to this value.
    - **ccp_alpha**: complexity parameter used for Minimal Cost-Complexity Pruning. The subtree with the largest cost complexity that is smaller than ccp_alpha will be chosen. 
    - **class_weight**: weights associated with classes in the form {class_label: weight}. If not given, all classes are supposed to have weight one.

The table above shows, that text preprocessing like cleaning the text (removing html, punctuations, numbers and whitespaces), lemmatization and removing stop words did not improve the performance of the model. The text preprocessing steps applied were lowercasing and removing accents from the data. Interestingly the training process determined, that removing the `title` column from the data is the best choice. Looking at the Decision Tree parameters, the `gini` criterion in combination with the `best` splitter and a `max_depth` of close to 100 had the best performance. Interestingly the class_weight parameter was set to `None` which means that all classes are treated equally even though the training data is imbalanced. 



