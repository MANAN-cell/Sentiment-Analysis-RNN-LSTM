# Sentiment Analysis Using Basic RNN and LSTM

## Project Overview
This project compares two deep learning models, a Basic Recurrent Neural Network (RNN) and a Long Short-Term Memory (LSTM), for three-class sentiment classification.

The models classify text into:
- Positive
- Negative
- Neutral

## Dataset
- Total sentences: 300
- Positive: 100
- Negative: 100
- Neutral: 100
- Training samples: 210
- Validation samples: 45
- Testing samples: 45

The dataset contains manually composed and labeled English sentences. It was checked for missing values and duplicate entries.

## Model Architecture

### Basic RNN
- Embedding layer (64 dimensions)
- SimpleRNN (64 units)
- Dropout (0.3)
- Dense output layer (3 classes)

### LSTM
- Embedding layer (64 dimensions)
- LSTM (64 units)
- Dropout (0.3)
- Dense output layer (3 classes)

## Results

| Metric | Basic RNN | LSTM |
|---|---:|---:|
| Test Accuracy | 44.44% | 44.44% |
| Test Loss | 1.0370 | 0.8894 |
| Best Epoch | 2 | 4 |

Both models showed signs of overfitting. The LSTM achieved a lower test loss, while both models achieved the same test accuracy.

## Technologies Used
- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Project Files
- `Sentiment_Analysis_RNN_LSTM.ipynb` – Complete notebook and source code
- `sentiment_dataset.csv` – Dataset
- `rnn_model.keras` – Trained RNN model
- `lstm_model.keras` – Trained LSTM model
- `rnn_model.weights.h5` – RNN weights
- `lstm_model.weights.h5` – LSTM weights
- `tokenizer.json` – Saved text tokenizer
- `class_labels.json` – Class labels
- `sentiment_project_files.zip` – Project files archive

## Limitations
The dataset is small and consists of manually composed sentences. The results may not generalize to real-world reviews. Both models showed overfitting, so further work with a larger and more diverse dataset is needed.

## How to Run
1. Download or clone this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Upload `sentiment_dataset.csv` if required.
4. Run the notebook cells in order.

## Author
Abdul Manan

BS Computer Science
