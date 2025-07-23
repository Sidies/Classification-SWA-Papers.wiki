This wiki pages serves as a documentation of the training data used in this project. Throughout the project a dataset called "the Goldstandard" is used.

# The Goldstandard Dataset
The following analysis is based on the Jupyter notebook found here `notebooks/1_data_exploration/goldstandard_dataset.ipynb`.

The Goldstandard dataset was provided by the chair and plays a central role in this project as it serves for the initial training and testing of the machine learning task. The dataset consists of by-hand labeled data from the data sources mentioned in the [**data sources**](explanations/data-sources) wiki page. Overall the dataset consists of 4978 labeled sentences from 745 publications.

## Attributes
The dataset consists of the following attributes:
| doi | title | year | sentence_index | content | label | alternative_label | confidence_annotator_1 | confidence_annotator_2 |
| --- | ----- | ---- | -------------- | ------- | ----- | ---------------- | ---------------------- | ---------------------- |

* **doi**: The digital object identifier of the publication. This is a unique identifier for each publication.
* **title**: The title of the publication.
* **year**: The year of publication.
* **sentence_index**: The publications abstract index of the sentence the content is from. 
* **content**: The sentence of the abstract the label is referring to.
* **label**: The label of the sentence. This is the label a annotator gave to the sentence.
* **alternative_label**: The alternative label of the sentence. This is the label a annotator gave to the sentence if the label was not clear.
* **confidence_annotator_1**: The confidence score provided by the first annotator who labeled the sentence.
* **confidence_annotator_2**: The confidence score provided by the second annotator who labeled the sentence.

Of the 9 attributes 'alternative_label', 'confidence_annotator_1' and 'confidence_annotator_2' have no values. In the plot below the distribution of the 'label' attribute can be seen. For this visualization duplications of the same label within the same publication were removed. It can be seen that the label 'Introduction' is the most common label in the dataset with the labels 'Research Objective', 'Research Method' and 'Findings' following. While most of the publications have the label 'Introduction' in their abstract it can be seen that 49 publications didn't seem to provide a clear introduction, which is already by itself a interesting finding that underlines the importance of this project in providing guidance for the creation of abstracts. This includes that 85 publications didn't provide a clear research objective, and about half of the publications didn't provide a clear research method.

While the labels 'Focus' and 'Results' are already underrepresented in the dataset, the labels 'Replication Package', 'Limitation' and 'Future Work' are even more underrepresented. This is a problem as the machine learning task is a multi-label classification task. This means that the model has to be able to predict multiple labels for a sentence. If the model is trained on a dataset that is not balanced, meaning that the labels are not equally distributed, the model will be biased towards the labels that are more common in the dataset. This means that the model will be more likely to predict the more common labels and less likely to predict the less common labels. 

<div align="center">
<img src="uploads/data_exploration/unique_label.png" width="650">
</div>

In the next plot shown below the distribution of the 'label' attribute is shown again, this time including duplicate rows. From this visualization it can be seen that many publications used multiple sentences to describe the same label. For the labels 'Introduction', 'Research Objective', 'Research Method' and 'Findings' it can be seen that compared to the plot without duplications, the amount of labels doubled. Which suggests that many publications used at least two sentences to describe these labels.

<div align="center">
<img src="uploads/data_exploration/unique_label_duplicates.png" width="650">
</div>

The plot below shows the unique values for the 'year' and 'sentence_index' attribute. Looking at the year attribute it can be seen that the dataset contains data from 2007 to 2023. Most of the data is from 2022. The sentence_index plot shows the number of occurences a sentence index has in the dataset. It can be seen that 367 publications, which is about half of the publications in the data, have 7 sentences in their abstract. As mentioned there are 9 labels in the dataset. Judging by the 'sentence_index' it can already be seen, that because only 170 publications have above 9 sentences in their abstract, that it is only possible for about a quarter of the publications to even have all the labels in their abstract. 

<div align="center">
<img src="uploads/data_exploration/unique_year_sentence.png" width="1050">
</div>

## Text Analysis
The `content` attribute of the dataset contains the sentences from the abstract labeled by the annotator. It's the most important attribute of the dataset for context creation. In the exploration of the dataset it was found that the sentences in the dataset include words that are similar to the labels. This might be a problem as the model should learn to classify the labels by the context of the sentence. If the sentence already includes words that are similar to the label, the model might learn to classify the label based on these words instead of the context of the sentence.

These words come in different forms. To find them, a string search has been performed. The results can be seen in the table below. The left column shows the string used for the search and the right column shows a list of strings similar to the string used for the search:

| Search Token        | Similar Tokens in the Dataset |
|--------------|----------|
| introduction | ['introduction']   |
| method       | ['Method', 'methodologies', 'xmlns:xlink="http://www.w3.org/1999/xlink">Method</i>', 'Methodologies', 'method', 'mixed-methods', '[Methods]', 'methods—when', 'methodological', 'Method)', 'Method:', 'methods)', '[Method:]', 'multi-method', 'methodology', 'methodologies,', 'methods', 'methodology.', 'method;', 'method.', 'mixed-method', 'methods-defectiveness-predictions', 'method,', '[Method]', 'methodologies.', 'Method:We', 'methods,', '(methods', 'methodical', 'methods;', 'methodically', 'methods.'] |
| context      | ['[Context]', 'xmlns:xlink="http://www.w3.org/1999/xlink">Context</i>', 'context.', 'contextualized', 'contexts,', 'context-sensitivity', 'Context,', 'Context', 'Contextual', 'context-awareness,', 'context', 'contexts)', 'contextual', 'context-specific', '(Contextual', 'Context:', 'ContextualArchRQMM', 'context-dependent', 'contexts', 'contexts.', 'context,', 'Context-aware', 'contextualization', 'context-aware', 'contextualize', 'context;', 'context-oriented']                                         |
| objective    | ['Multi-objective', 'Objective:', 'objective', 'xmlns:xlink="http://www.w3.org/1999/xlink">Objective</i>', 'multi-objective', 'Multi-objectiveEnsembleGeneration', 'Objectives:', 'objectives,', 'objectives?', 'objectives', 'objectives.', '[Objectives]'] |
| result       | ['Results', 'resulting', 'results,', 'result', 'results.', 'Result:', 'model-to-results', 'results:', '[Results]', '[Results:]', 'resultant', 'Results:First', 'result,', 'results', 'Results:', 'xmlns:xlink="http://www.w3.org/1999/xlink">Results</i>', 'resulted']                      |
| conclusion   | ['conclusion,', 'validity.Conclusions:', '[Conclusions:]', 'conclusions', 'Conclusion:', 'conclusion', 'Conclusions:', '[Conclusions]']                        |
| finding      | ['Findings', 'findings.', 'findings:', 'finding', 'Finding', 'findings', 'findings,', 'bug-finding']                       |
| limit        | ['-limiting)', 'Limitation:', 'limitation', 'limitations', 'colimits', 'limited.', 'limit', 'limitations.', 'limits', 'limitation,', 'limitations,', 'limiting', 'limited', 'Unlimited']                                                                    |
| focus        | ['focus.', 'focused', 'focusing', 'FOCUS', 'focus', 'focuses']                                                                                 |
| future       | ['Future', 'future-state', '(future)', 'future', 'future:', 'future.']                                                                   |
| background   | ['Background:', 'background,', '[Background:]', 'background', '[Background]']                                                                       |
| aim          | ['Aims:', 'aimed', 'claims', 'aims', 'Aim:', 'aim,', 'claim', 'Aiming', 'claimed', 'claims.', 'aiming', '[Aims]', 'claims,', 'aim', '[Aim:]']   |

From the results we can see, that some authors used labels to introduce a section of their abstract. For example the label [Method] is used to introduce the method section of the abstract. But there is no common syntax for this. Some authors use square brackets, some use no brackets at all. To reduce the impact of these words on the model, the words have been removed from the sentences. 

The following list of words was extracted from the search and removed from the dataset. 

> **INFO** The list can be found in the `src/configuration.py` file and can be changed if needed. After running any of the model training notebooks with the updated list, a new model will be trained that uses the updated list.

```Python
STRINGS_TO_REMOVE = [
    "Method:",
    "[Method:]",
    "[Method]",
    "[Methods]",
    "context;",
    "[Context]",
    "Context:",
    "[Objectives]",
    "[Results:]",
    "Result:",
    "[Results]",
    "results:",
    "Results:",
    "Conclusions:",
    "[Conclusions:]",
    "Conclusion:",
    "[Conclusions]",
    "findings:",
    "Limitation:",
    "(future)",
    "Background:",
    "[Background:]",
    "[Background]",
    "[Aim:]",
    "Aim:",
    "[Aims]",
    "Aims:"
    ]
```

