Logistic Regression is one of the conventional methods for text classification that was tried out. In the following the results of the Logistic Regression classifier are presented.

## Configuration
As mentioned in the [**Training Configuration**](training-and-analysis/analysis/training-configuration) wiki page, the training was done using the mentioned Jupyter template and applied on 6 different vectorization techniques: Count Vectorizer, TF-IDF Vectorizer, Word2Vec, FastText, GloVe and Ada-002.

### Search Space

>**INFO** The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space [**read more**](explanations/Model-Pipeline)

The search space for the Logistic Regression classifier was defined as follows:
```python
'penalty' : [None, 'l1', 'l2', 'elasticnet'],
'solver' : ['lbfgs','newton-cg','liblinear','sag','saga'],
'max_iter' : [100, 1000,2500, 5000],
'tol' : [1e-4, 1],
'C' : [1e-2, 100.0],
'fit_intercept' : [True, False],
```

## Results
The following plot shows the results of the training process. It compares each of the vectorization techniques trained with the best parameters found with the mentioned configuration. The plot shows the different metrics used to evaluate the model that were mentioned in the [**project metrics**](explanations/Project-Metrics) wiki page: `weighted-f-measure, average-f-measure, f1-score, f2-score, f0.5-score, accuracy, precision, recall, roc-auc, mcc`. The optimization metric used for the tuning process was the weighted-f-measure.

>**INFO** If you are interested in the baseline performance compared to the tuned performance, you can find the results in the corresponding notebook in the `notebooks/3_model_training` directory.

<div align="center">
    <img src="../../uploads/analysis/logistic_regression/comparison.png" width=850>
</div>

According to the plot presented above, the **Ada002** vectorization technique achieved the best results with a weighted-f-measure of 0.79. This technique consistently outperformed the others across all metrics except for precision, where the Tfidf vectorization technique was the best. Interestingly, the second best model overall was a simpler technique, the CountVectorizer, with a score of 0.763, which was close to the best model. Looking at the other word-embedding techniques, they actually performed slightly worse than the bag-of-words techniques. In that regard the Ada002 model may have scored the best results but is also more complex to implement compared to the bag-of-words techniques which score a similar result.

The plot below shows the runtimes of the different vectorization techniques. The runtimes are measured in seconds. The results show, that the GloVe-300d and the FastText vectorization techniques have the longest runtimes by far. The Ada002 vectorization technique has the shortest runtime close to the CountVectorizer technique. 

>**INFO** The training was done using the same server with the same configuration. But because the server can be used by other users, this can introduce noise in the results as the server conditions may differ from one training to another.

<div align="center">
    <img src="../../uploads/analysis/logistic_regression/runtimes.png" width=700>
</div>

To sum the results up, the Ada002 vectorization technique achieved the best results with a small runtime. This makes the CountVectorizer technique the best performing technique for the Logistic Regression classifier. But it has to be kept in mind that the CountVectorizer technique is a bag-of-words technique which is less complex and achieved a similar result.

### Best parameters

>**INFO** All parameters used in the training process and it's evaluation results can be found in the corresponding spreadsheet in the `reports/spreadsheets` directory.

In the following we take a look at the best parameters found for the best vectorization technique which is **Ada002**. 

| penalty | solver | max_iter | tol | C | fit_intercept |
|--------------------|-------------------|---------------------|----------------|--------------|--------------------------|
| l2                 | newton-cg         | 763                 | 0.9720198736182057 | 89.80070426433505 | True |

- **penalty**: The regularization term used for logistic regression. In this case, it's set to 'l2', indicating L2 regularization, which adds the squared magnitude of the coefficients as a penalty term to the loss function.
- **solver**: The algorithm used to optimize the logistic regression objective function. Here, 'newton-cg' is specified as the solver.
- **max_iter**: The maximum number of iterations for the solver to converge to the optimal solution. It's set to 763 in this case.
- **tol**: The tolerance for stopping criterion. It specifies the acceptable margin of error for the solver to consider that it has converged to the optimal solution. The value is approximately 0.9720.
- **C**: The inverse of the regularization strength. A smaller C value indicates stronger regularization, while a larger C value indicates weaker regularization. In this case, C is approximately 89.8007.
- **fit_intercept**: A boolean parameter that indicates whether to fit an intercept term (bias) in the logistic regression model. It's set to True, meaning that an intercept term will be included.

Regarding the Logistic Regression model, the `l2` penalty in combination with the `newton-cg` solver and fit-intercept set to `True` had the best performances. Because the Ada002 embeddings were obtained from the OpenAI API and not trained locally, there are no parameters to tune for the vectorization technique.


