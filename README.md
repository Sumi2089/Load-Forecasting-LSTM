Short Term Load Forecasting using Machine Learning and Deep Learning.

1. Project Overview
   
This project investigates short-term electricity load forecasting using machine learning and deep learning techniques. Several models are implemented and evaluated to compare their forecasting performance.


2. Dataset

Source: I've taken dataset from Power Grid Company of Bangladesh Ltd.(PGCB official ERP portal), Bangladesh.

Page title: Demand, supply/generation, and load-shedding records.

Description: Historical electricity demand data between 1 January, 2023 to 1 January, 2026 with releavent features.

Preprocessing: Data cleaning, chronological ordering, feature scaling, and preparation of input sequences.


3. Models Implemented

Long Short-Term Memory (LSTM)

Bidirectional LSTM (BiLSTM)

CNN-LSTM

CNN-BiLSTM

Support Vector Regression (SVR)


4.Evaluation Metrics

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

Coefficient of Determination (R²)


5.Tools and Libraries

Google Colab

Python: 3.13.18 [GCC 13.3.0]

TensorFlow: 2.21.0

Keras: 3.13.2

NumPy: 2.4.6

Pandas: 2.2.3

Scikit-learn: 1.6.1


6. How to Run

A.

Clone or download this repository.

Install the required Python libraries and their specified versions for same output.

Ensure the dataset is available at the appropriate file path.

Open the .ipynb notebook using Jupyter Notebook or JupyterLab.

Run the notebook cells sequentially.

OR,

B.

Open the desired .ipynb notebook in Google Colab.

Upload or connect the required dataset.

Run the notebook cells sequentially.







