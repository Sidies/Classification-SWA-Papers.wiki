The Support Vector Classifier is one of the conventional methods for text classification that was tried out. In the following the results of the Support Vector classifier are presented.

## Configuration
As mentioned in the [**Training Configuration**](training-and-analysis/analysis/training-configuration) wiki page, the training was done using the mentioned Jupyter template and applied on 6 different vectorization techniques: Count Vectorizer, TF-IDF Vectorizer, Word2Vec, FastText, GloVe and Ada-002.

### Search Space

>**INFO** The categorical parameters are defined as a list of possible values. The numerical parameters are defined as a tuple of the form `[min, max]` where `min` and `max` are the minimum and maximum values of the search space [**read more**](explanations/Model-Pipeline)

The search space for the classifier was defined as follows:
```python
'C' : [0.1, 20],
'kernel' : ['linear', 'poly', 'rbf', 'sigmoid'],
'degree' : [1, 10],
'gamma' : ['scale', 'auto'],
'coef0' : [0.0, 0.5],
'shrinking' : [True, False],
'tol' : [1e-4, 1e-2],
```

## Results
The following plot shows the results of the training process. It compares each of the vectorization techniques trained with the best parameters found with the mentioned configuration. The plot shows the different metrics used to evaluate the model that were mentioned in the [**project metrics**](explanations/Project-Metrics) wiki page: `weighted-f-measure, average-f-measure, f1-score, f2-score, f0.5-score, accuracy, precision, recall, roc-auc, mcc`. The optimization metric used for the tuning process was the weighted-f-measure.

>**INFO** If you are interested in the baseline performance compared to the tuned performance, you can find the results in the corresponding notebook in the `notebooks/3_model_training` directory.

<div align="center">
    <img src="../../uploads/analysis/supportvectorclassifier/overall.png" width=850>
</div>

According to the plot presented above, the **Ada002** vectorization technique achieved the best results with a weighted-f-measure of 0.793 with the CountVectorizer technique following closely behind with a score of 0.759. The remaining techniques performed slightly worse but similar all within a range of 0.70 to 0.74. The Ada002 technique consistently outperformed the others across all metrics except for precision, where the CountVectorizer and Tfidf techniques performed better. Interestingly the Tfidf-vectorizer performs better than the CountVectorizer in most metrics except for the weighted-f-measure, accuracy and mcc score. Overall there is no clear winner in terms of bag-of-words vs word-embedding techniques. The Ada002 model may have scored the best results but is also more complex to implement compared to the bag-of-words techniques which score a similar result. Looking at the other word-embedding techniques, they actually performed slightly worse than the bag-of-words techniques.

The plot below shows the runtimes of the different vectorization techniques which are measured in seconds. The results show, that the GloVe-300d and the FastText vectorization techniques have the longest runtimes by far. The Ada002 vectorization technique has the shortest runtime close to the CountVectorizer and TfIdf techniques.

>**INFO** The training was done using the same server with the same configuration. But because the server can be used by other users, this can introduce noise in the results as the server conditions may differ from one training to another.

<div align="center">
    <img src="../../uploads/analysis/logistic_regression/runtimes.png" width=700>
</div>

To sum the results up, the Ada002 vectorization technique achieved the best results with a small runtime. This makes the CountVectorizer technique the best performing technique for the Support Vector classifier. But it has to be kept in mind that the CountVectorizer technique is a bag-of-words technique which is less complex and achieved a similar result.

### Best parameters

>**INFO** All parameters used in the training process and it's evaluation results can be found in the corresponding spreadsheet in the `reports/spreadsheets` directory.

In the following we take a look at the best parameters found for the best vectorization technique which is **Ada002**. 

| C | kernel | degree | gamma | coef0 | shrinking | tol |
|--------------|-------------------|-------------------|------------------|------------------|----------------------|----------------|
| 15.706419254690427 | linear            | 10                | auto             | 0.4428149164471295  | False                | 0.0005597422651854563 |

- **C**: The regularization parameter for the Support Vector Classifier (SVC). It controls the trade-off between maximizing the margin and minimizing the classification error. A higher value of C allows for a smaller margin but may lead to overfitting, while a lower value of C enforces a larger margin but may lead to underfitting.
- **kernel**: The kernel function used for the transformation of the input data. In this case, it's set to 'linear', indicating a linear kernel.
- **degree**: The degree of the polynomial kernel function (not relevant for a linear kernel).
- **gamma**: The kernel coefficient for 'rbf', 'poly', and 'sigmoid' kernels. In this case, it's set to 'auto', which means it will be calculated based on the 1/n_features.
- **coef0**: The independent term in the kernel function. It's a parameter for some kernel functions like 'poly' and 'sigmoid'.
- **shrinking**: A boolean parameter that indicates whether to use the shrinking heuristic. If set to True, it may speed up the training process but may also result in a slightly worse solution.
- **tol**: The tolerance for stopping criterion. It specifies the acceptable margin of error for the decision boundary.

Regarding the Support Vector Classifier, the kernel `linear` in combination with the gamma set to `auto` and the shrinking set to `False` had the best performances. Because the Ada002 embeddings were obtained from the OpenAI API and not trained locally, there are no parameters to tune for the vectorization technique.
