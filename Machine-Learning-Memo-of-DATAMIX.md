# Hands-on & Preprocessing
## step 0. read the raw data


## step 1. understand the data
sample code:
* 要約統計量の理解　dataset.describe()
* 分布の理解
* 欠損の確認　pd.isnull(dataset[column name])

## step 2. 


## step 3. create the features
sample code:
* ダミー変換　pd.get_dummies(data=dataset, columns=['view'])


# Modeling
## step 4. choose a model
### supervised machine learning
* regression

* classification

### unsupervised machine learning


# Evaluation
## step 4. evaluate the model
### supervised machine learning

### regression
sample code:
* MSE - lm_mse = mean_squared_error(y_train2, y_pred2)
* RMSE -  np.sqrt(lm_mse) 

### classification

### unsupervised machine learning