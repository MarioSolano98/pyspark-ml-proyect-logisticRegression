# Logistic Regression with PySpark on Google Dataproc 

This repository contains a Jupyter Notebook that demonstrates how to implement a logistic regression classifier using PySpark ML on Google Cloud Dataproc. The project is based on a Google Cloud Skillboost lab and focuses on predicting US internal flight delays. ✈️

📝 Project Overview
  The main objective of this project is to build a machine learning model to predict whether a flight will arrive on time (i.e., less than 15 minutes of delay). The model is trained on a dataset of US internal flights, leveraging the power of distributed computing with Spark on Dataproc.

✨ Key Features
  Data Processing with PySpark: Utilizes Spark SQL to query and clean a large dataset of flight information.

Logistic Regression Model: Implements a logistic regression classifier to predict flight delays.

Model Training and Prediction: Trains the model using features such as departure delay, taxi-out time, and flight distance. The model is then used to make predictions on new data.

Cloud-Native Architecture: The entire workflow is designed to run efficiently on Google Dataproc, a managed Spark and Hadoop service.

🛠️ Technologies Used
Google Cloud Dataproc: Managed service for running Spark and Hadoop clusters.

PySpark: Python API for Spark.

PySpark ML: Machine Learning Library for Spark.

Google Cloud Storage (GCS): Used to store the raw datasets and the trained model.

📋 How to Run the Project
Set up your Google Cloud environment: Ensure you have a Google Cloud project and a Dataproc cluster configured.

Upload the data: The notebook assumes the flight data (trainday.csv, all_flights-00000-*) is available in a GCS bucket.

Run the Jupyter Notebook: Execute the pyspark-ml-dataproc.ipynb notebook on your Dataproc cluster's Jupyter instance. The notebook contains all the necessary steps, from setting up the environment to training the model and making predictions.
