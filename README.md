# 📈 Predicting Next-Day Stock Direction (Up/Down) with LSTM Networks

## 📌 Project Overview

This project uses Long Short-Term Memory (LSTM), a type of Recurrent Neural Network (RNN), to predict the next day's stock price direction (UP or DOWN) using historical stock market data.

The model analyzes historical stock information and identifies patterns in stock movements to classify whether the next day's closing price will increase or decrease.

The project focuses on predicting stock price direction rather than forecasting the exact stock price.

## 🎯 Objectives

- Predict the next day's stock movement (UP or DOWN).
- Analyze historical stock market data.
- Apply LSTM networks for time-series classification.
- Understand temporal patterns in stock prices.
- Evaluate model performance using classification metrics.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Data Processing:** Pandas, NumPy
- **Data Collection:** Yahoo Finance (yfinance)
- **Machine Learning:** Scikit-learn
- **Data Visualization:** Matplotlib
- **Model:** Long Short-Term Memory (LSTM)

## 📂 Dataset

The project uses historical Microsoft (MSFT) stock market data collected using Yahoo Finance.

- **Stock Symbol:** MSFT
- **Data Source:** Yahoo Finance
- **Start Date:** January 2018
- **End Date:** December 2024
- **Features Used:**
  - Open
  - High
  - Low
  - Close
  - Volume

## ⚙️ Project Workflow

### 1. Data Collection
Download historical Microsoft stock data using the Yahoo Finance API.

### 2. Data Preprocessing
- Handle missing values.
- Create the target variable based on the next day's closing price.
- Select relevant stock features.

### 3. Data Normalization
Apply StandardScaler to normalize the input features.

### 4. Sequence Generation
Create sequences using the previous 30 days of stock data to predict the next day's direction.

### 5. Train-Test Split
Split the dataset into:
- 80% Training Data
- 20% Testing Data

The split follows chronological order.

### 6. LSTM Model Development

The model architecture consists of:

- First LSTM Layer: 64 units
- Dropout Layer: 0.2
- Second LSTM Layer: 32 units
- Dropout Layer: 0.2
- Dense Layer: 16 neurons with ReLU activation
- Output Layer: 1 neuron with Sigmoid activation

### 7. Model Training

The model is trained using:
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Epochs: 25
- Batch Size: 32

### 8. Model Evaluation

Evaluate the model using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 9. Prediction and Visualization

Display actual and predicted stock directions and visualize the model's training performance using graphs.

## 📊 Model Performance

The model achieved the following results on the test dataset:

| Metric | Result |
|---|---:|
| Accuracy | 48.70% |
| Test Samples | 347 |
| Training Epochs | 25 |
| Sequence Length | 30 Days |

**Note:** The model is an experimental academic project. Its current test accuracy indicates limited predictive performance and should not be considered a reliable stock trading system.

## 💻 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Install Required Libraries

```bash
pip install numpy pandas yfinance scikit-learn tensorflow matplotlib
```

### Step 3: Run the Project

Open the Jupyter Notebook in Google Colab or Jupyter Notebook.

Execute the notebook cells sequentially to:
- Download stock data.
- Preprocess the dataset.
- Train the LSTM model.
- Evaluate model performance.
- Generate next-day direction predictions.

## 📈 Expected Output

The project generates:

- Training and validation loss graphs.
- Training and validation accuracy graphs.
- Classification report.
- Confusion matrix.
- Actual versus predicted stock direction graph.
- Final predicted stock direction (UP or DOWN).

## 🚀 Future Enhancements

- Improve prediction accuracy through hyperparameter tuning.
- Experiment with additional technical indicators.
- Compare LSTM with GRU and other time-series models.
- Test the model on multiple stocks.
- Develop a web-based interface for stock direction predictions.

## 👩‍💻 Author

**Chedulla Venkata Deepti**

B.Tech – Data Science

[GitHub](https://github.com/DeeptiChedulla)

