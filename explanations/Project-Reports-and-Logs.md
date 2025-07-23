This page is about the reports and logs generated during the project. The training process of this projects models were captured in logs and spreadsheets.

## Runtime Logs
The models were trained using Jupyter notebooks located in the `notebooks\3_model_training` folder. For each notebook run, a text log file was created and stored in the `reports\logs` folder. The log files are named after the model and the date of the run, and are organized by the day the model training occurred. This decision was chosen to facilitate tracking which model was trained with which parameters and with what result. To help readers identify which log corresponds to which execution and results, the execution date is mentioned within the model training notebooks result section. 

An example of such a log file can be seen in the image below. The image shows a SVC classifier model that was trained using the `CountVectorizer()` method and optuna search. The metrics and parameters of the best model are also shown in the image.

<div align="center">
<img src="uploads/reports_and_logs/log_example.png" width=550>
</div>


## Spreadsheets
Excel spreadsheets have been created to capture the results of the models' training, which can be found at `reports/spreadsheets`. These spreadsheets contain information about the models' training results, the parameters used, and additional information such as the number of folds, the pipeline structure and evaluation metrics. Each spreadsheet is named after the corresponding model and includes information about every type of model that was trained. If hyperparameter tuning was performed, every iteration of the model has also been captured.

An example of such a spreadsheet can be seen in the image below. The image shows the configuration of a model that was trained.

<div align="center">
<img src="uploads/reports_and_logs/spreadsheet_example.png" width=850>
</div>

>**INFO** If you want the spreadsheets in one file, take a look at the `src/logging/combine_excelsheets.py` script. This script combines all spreadsheets found in a folder into one file.