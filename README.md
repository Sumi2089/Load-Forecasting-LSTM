## Short Term Load Forecasting using Machine Learning and Deep Learning.

### 1. Project Overview
   
This project investigates short-term electricity load forecasting using machine learning and deep learning techniques. Several models are implemented and evaluated to compare their forecasting performance.


### 2. Dataset

**Source:** The dataset was collected through measurements at the substation of Gopalganj Science and Technology University, Bangladesh.

Description: Historical electricity demand data between 2 June, 2021 to 30 June, 2023 with releavent features.

Preprocessing: Data cleaning, chronological ordering, feature scaling, and preparation of input sequences.


### 3. Models Implemented

Long Short-Term Memory (LSTM)

Bidirectional LSTM (BiLSTM)

CNN-LSTM

CNN-BiLSTM

Support Vector Regression (SVR)


### 4. Evaluation Metrics

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

Coefficient of Determination (R²)


### 5. Tools and Libraries

Google Colab

Python: 3.13.18 [GCC 13.3.0]

TensorFlow: 2.21.0

Keras: 3.13.2

NumPy: 2.4.6

Pandas: 2.2.3

Scikit-learn: 1.6.1


### 6. Results

The performance of the five models (LSTM, BiLSTM, CNN-LSTM, CNN-BiLSTM, and SVR) was evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and the coefficient of determination (R²).

In the updated experiments, BiLSTM achieved the best overall forecasting performance among the evaluated models.

**Note on Experimented Results:** The results in this repository are based on an updated implementation using newer library versions. In my original undergraduate thesis experiments, LSTM achieved the lowest prediction error. Therefore, the results may differ between the two implementations.


### 7. How to Run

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







