## Logistic Regression with PySpark on Google Dataproc 
This repository contains a Jupyter Notebook that demonstrates how to implement a logistic regression classifier using PySpark ML on Google Cloud Dataproc. The project is based on a Google Cloud Skillboost lab and focuses on predicting US internal flight delays. ✈️

### 📝 Project Overview
The main objective of this project is to build a machine learning model to predict whether a flight will arrive on time (i.e., less than 15 minutes of delay). The model is trained on a dataset of US internal flights, leveraging the power of distributed computing with Spark on Dataproc.

### ✨ Key Features
Data Processing with PySpark: Utilizes Spark SQL to query and clean a large dataset of flight information.

Logistic Regression Model: Implements a logistic regression classifier to predict flight delays.

Model Training and Prediction: Trains the model using features such as departure delay, taxi-out time, and flight distance. The model is then used to make predictions on new data.

Cloud-Native Architecture: The entire workflow is designed to run efficiently on Google Dataproc, a managed Spark and Hadoop service.

### 🛠️ Technologies Used
Google Cloud Dataproc: Managed service for running Spark and Hadoop clusters.

PySpark: Python API for Spark.

PySpark ML: Machine Learning Library for Spark.

Google Cloud Storage (GCS): Used to store the raw datasets and the trained model.

### 💻 Model Creation

This is a snippet of the Python code used to create and fit the logistic regression model using PySpark's ML library. The code defines a LogisticRegression model and then uses a Pipeline to chain multiple stages of feature engineering and modeling.

```
from pyspark.ml.classification import LogisticRegression
from pyspark.ml import Pipeline

# Create the logistic regression model with the specified features

lr = LogisticRegression(
    maxIter=10,
    regParam=0.3,
    elasticNetParam=0.8,
    labelCol="ontime",
    featuresCol="features"
)

# Create a pipeline to combine the feature vectorizer and the logistic regression model
pipeline = Pipeline(stages=[vectorizer, lr])

# Fit the model to the training data
model = pipeline.fit(train_df)
```

### 📊 Sample Model Evaluation
The following code snippet shows a sample output from the notebook, evaluating the model's performance on a subset of the data near the decision threshold.

```
Flights near decision threshold:
{'total_cancel': 714, 'correct_cancel': 0.3711484593837535, 'total_noncancel': 850, 'correct_noncancel': 0.6788235294117647}
```
