This section is about the training configuration that was used for the training of the "conventional" models which you can read more about here:
- [**Naive Bayes**](training-and-analysis/analysis/naive-bayes)
- [**Logistic Regression**](training-and-analysis/analysis/logistic-regression)
- [**Support Vector Classifier**](training-and-analysis/analysis/support-vector-classifier)
- [**Decision Tree**](training-and-analysis/analysis/decision-tree)
- [**Random Forest**](training-and-analysis/analysis/random-forest)
- [**XGBoost**](training-and-analysis/analysis/xgboost)
- [**LightGBM**](training-and-analysis/analysis/lightgbm)
- [**Multilayer Perceptron**](training-and-analysis/analysis/multilayer-perceptron)

## Approach
In order to build machine learning models that are capable of text classification, it is essential to convert textual data into well-defined numerical representations. This process, known as vectorization or word embedding, plays a crucial role in this project. We explore two techniques, namely Bag-of-Words (BoW) and Word Embedding, to create these numerical representations. For Bag-of-Words either "count vectors" or "term frequency inverse document frequencies (tf-Idf)" is tried out. In case of Word Embedding: Word2Vec, FastText, GloVe and Ada-002 are used.

1. **Count Vectors** The Bag-of-Words approach involves building a vocabulary from a corpus of documents and counting the occurrences of words in each document.

2. **Tf-Idf** Instead of simply counting word occurrences, tf-Idf (term frequency-inverse document frequency) assigns values to words based on their frequency within a document and their importance in the entire corpus.

3. **Word2Vec** Word2Vec is a widely used technique for learning word embeddings. It utilizes a shallow neural network to capture the contextual meaning of words within a document.

4. **FastText** FastText is an extension of Word2Vec that leverages subword information to learn word embeddings. It is particularly useful for dealing with out-of-vocabulary words.

5. **GloVe** GloVe is another popular technique for learning word embeddings. It uses a co-occurrence matrix to capture the semantic relationship between words.

6. **OpenAI ada-002** The ada-002 model uses a deep neural network to capture the semantic and syntactic meaning of words, sentences, and documents. The model is part of OpenAI's GPT-4 API.

These techniques enable to transform textual data into numerical vectors that can be effectively used in machine learning models. By experimenting with these methods for each of the conventional methods mentioned above, we determine the most suitable approach for this task. As mentioned in the [**project metrics**](explanations/project-metrics) wiki page, the performance of the models will be optimized based on the weighted F1 score.

For the count vectors and the tf-idf approaches, the methods `CountVectorizer()` and `TfidfVectorizer()` from the scikit-learn library are used. For the Word2Vec and FastText approaches a custom implementation using the gensim library has been made which can be found in the `src\pipeline\pipeline_transformers.py` file. The implementation draws additional inspiration from the following blog [post](https://medium.com/@dilip.voleti/classification-using-word2vec-b1d79d375381) and was made work with the requirements of the [**model pipeline**](explanations/model-pipeline) implementation. In case of the GloVe approach, the pre-trained embeddings from the [Stanford NLP group](https://nlp.stanford.edu/projects/glove/) are used. For the OpenAI ada-002 approach, the OpenAI API is used to access the model. More about this embedding can be read [here](https://platform.openai.com/docs/guides/embeddings/what-are-embeddings?lang=python).


## Optuna Hyperparameter Tuning
The hyperparameter tuning of the models is done with [Optuna](https://optuna.org/) search. For this purpose a custom implementation of the Optuna search has been made which can be found in the `src\pipeline\model_pipeline.py` file. Further explanation about this implementation can be found in the [**Model Pipeline**](explanations/Model-Pipeline) wiki page.

The Optuna implementation expects the parameter search space to be defined as a dictionary. There are two types of parameters that can be defined: **Categorical** and **Numerical**. The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space.


## Configuration
The training of the models mentioned above is done using the `ModelPipeline` class which can be found in the `src\pipeline` folder. A throughout explanation about this class can be found in the corresponding [**wiki page**](explanations/model-pipeline). The implementation of this pipeline is highly modular which allows for easy configuration of the training process. 

### Result logging
The results of the hyperparameter tuning are logged in a spreadsheet. The whole configuration including the validation metrics for each model training can be found in the `src\reports\spreadsheets` folder. More on this topic can be found in the corresponding [**project reports and logs**](explanations/project-reports-and-logs) wiki page.

### Template
The model training is done using Jupyter Notebooks which allow easy access for retraining the models in case someone might later be interested in rerunning the analysis. The notebooks are structured in a way that the training process can be easily reproduced with different parameters. For this purpose two kinds of template have been created. The reason two kinds of templates have been created is because bag-of-word techniques have been implemented using the scikit-learn library while the word embedding techniques have been implemented using the gensim library. Because the realization for both techniques works differently the templates have different implementations but follow the same structure that is seen in the image below.

<div align="center">
<img src="../../uploads/configuration/template.png" width="750">
</div>

**Define Template Parameters**
The trainings relevant parameters are initialized at the beginning of the notebook. This includes the type of the model and the vectorization method that should be used for the training process.

**Create Baseline**
Next a baseline model is created. The intention of this baseline is to get a first impression of the model performance and later use it for a comparison with the hyperparameter tuned model.

**Preprocessing**
Before the tuning process can start, some preprocessing steps are done. First a grid-search is used to find out whether the models performance increases if the text is cleaned (lowercasing, removing stop words, lemmatization, ..). After that another grid-search is used to find the best feature combinations that should be used.

As mentioned in the [**data exploration**](training-and-analysis/data-exploration) wiki page, the only text based features of interest are "content" and "title". The "sentence_index" feature is numerical and describes the sentence number of the abstract. With the configuration above, the hyperparameter tuning will try out different combinations of keeping these features. Because the "content" feature is the most crucial for the text classification task, it is always kept. The other features are optional and can be removed if the model performance is not improved by keeping them.

> **INFO** If you are interested in what combinations of features are useful, this is further explained in the results analysis of the models

After these preprocessing steps, the best best parameters for the vectorization method are determined. This is done by using another grid-search to try out the best parameters for the vectorization model. Depending on the vectorization method applied a vectorization model has to be trained. This is the case for the word embedding techniques Word2Vec and FastText. For the bag-of-words vectorization methods the vectorization model is already provided by the scikit-learn library.

>**INFO** The values for the parameters mentioned below may differ depending on the model applied. To find out the real values for each model, please have a look at the corresponding notebook.

>**INFO** The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space.

The search space for the `Countvectorizer` and `TfidfVectorizer` is the following:
```
'strip_accents' : [None, 'ascii', 'unicode'],
'analyzer' : ['word', 'char', 'char_wb'],
'binary' : [True, False],
'lowercase' : [True, False],
'stop_words' : [None, 'english'],
'ngram_range' : [(1,1), (1,2), (1,3), (2,2), (2,3)],
```
These include some text cleaning steps like lowercasing, removing html, numbers, whitespaces, punctuations and stop words. Because lemmatization is not part of the scikit-learn implementation, additional effort has been done to include it in the preprocessing, which has already been mentioned above. The implementation of the lemmatizer can be found in the `src\data\data_handler.py` file. 

The search space for the `Word2VecVectorizer` and `FastTextVectorizer` is the following:
```Python
"vector_size": [50, 1000],
"window": [2, 100],
"min_count": [1, 50],
"sg": [0, 1],
"hs": [0, 1],
"negative": [5, 20],
"alpha": [0.01, 0.05],
"epochs" : [5, 30],
"embedding_method": ["average", "sum", "max", "min"],
"min_n": [1, 5],    # only for FastText
"max_n": [1, 5],    # only for FastText
```

**Tuning the Model** In this step the model is hyperparameter tuned. This is done by using Optuna search. Depending on the model applied, different search spaces are used. This is further explained in the models corresponding wiki page.

**Train & Save model** After the hyperparameter tuning is done the final model is trained and saved. The model is saved in the `models` folder as a pickle file and can later be loaded to make predictions on new data.

 Because the models can get quite large, they are not provided within the repository. Instead a `PipelineFactory` class is provided which stores the best configurations for each of the projects models for an easy way to retrain and use them on any machine. The `PipelineFactory` class can be found in the `src\pipeline` folder and is further explained in the [**model pipeline**](explanations/model-pipeline) wiki page.

 If you are interested in retraining the models, please have a look at the corresponding notebooks in the `notebooks` folder. As mentioned above, the notebooks follow the same structure and can be easily adapted to your needs.

**Evaluation** The final step in the template is to evaluate the model on a holdout set and compare the results with the baseline model. For this analysis a confusion matrix is created and a box plot comparing the baseline and final model.

### Training Data
The data used for training is explained in the [**data exploration**](training-and-analysis/data-exploration) wiki page. The data is split into a training and test set using `StratifiedKFold()` in combination with the `cross_validation()` from the sci-kit learn library. By default 5 folds are used for the cross validation, if the number of folds differs, one can see this change in the configuration spreadsheet mentioned in the [**result logging**](#result-logging) section. Before the cross-validation is applied a additional holdout set is created which is used for the final evaluation of the model. For the creation of this set the `train_test_split()` method from the scikit-learn library is used. The size of the holdout set is 10% of the total data.