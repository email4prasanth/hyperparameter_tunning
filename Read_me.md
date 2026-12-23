# logging only Best parameter model
## hyper_log.py
- update params.yml with max_depth
- Updated model_build() function
- GridSearchCV and RandomizedSearchCV are used for hyperparameter tuning, but RandomSearchCV is better in terms of speed, comuputational cost, coverage.

## hyper_log_mlflow.py
- update the code include mlflow in the def calulate_metrics(y_test, y_pred,n_estimators,test_size,max_depth,model_best).
- above the model line include with mlflow.start_run()
- use mlflow.ui and create experiment with name **hyper_log**
- update the name model to **model_best**.

## hyper_log_dagshub.py
- include
```sh
mlflow.set_tracking_uri("https://dagshub.com/email4prasanth/mlflow_exp_dagshub.mlflow")
mlflow.set_experiment("hyper_log")
import dagshub
dagshub.init(repo_owner='email4prasanth', repo_name='mlflow_exp_dagshub', mlflow=True)
``` 
- performance metrics, parameters, best_paremeters  are added

## hyper_log_dagshub_artifacts.py
- Include confusion matrics, model, code , datasets

# logging all combinations
## hyper_log_mlflow_allcombination.py
- use random_search.cv.results_['params]
- give run name expliciptly to create Runs under runs.
- update def model_build() to def hyper_para_folds() to get RandomizedSearchCV object other wise it will return best_model

```sh
with mlflow.start_run(run_name="RF_Tunning") as parent_run:
            random_search = hyper_para_folds(n_estimators,max_depth)
            random_search.fit(x_train, y_train)
            for i in range(len(random_search.cv_results_['params'])):
                 with mlflow.start_run(run_name= f"Combination+{i+1}", nested=True) as child_run:
                      mlflow.log_param("params", random_search.cv_results_['params'][i])
                      mlflow.log_param("mean_test_score",random_search.cv_results_['mean_test_score'][i] )
```
## hyper_log_dagshub_allcombinations_artifacts.py
- add all the hyper parameters are replace mlfow with dagshub