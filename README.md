# Movie Review Sentiment Analysis
`~ By Aryan Mishra`

This project is an end-to-end machine learning pipeline for classifying the sentiment of movie reviews as either positive or negative. It utilizes a Long Short-Term Memory (LSTM) neural network to analyze text data from the IMDB movie review dataset.

---

## Features

- **Data Exploration**: Analysis and visualization of the dataset to understand its characteristics.  
- **Text Preprocessing**: Tokenization and padding of review text to prepare it for the model.  
- **LSTM Model**: A deep learning model built with TensorFlow/Keras for sequence classification.  
- **Sentiment Prediction**: A function to predict the sentiment of new, unseen movie reviews.  
- **Business Simulation**: A recommendation dashboard that suggests movies based on the aggregated sentiment of their reviews.  

---

## Dataset

The project uses the **IMDB Dataset of 50k Movie Reviews**, which is publicly available on [Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews).  
The dataset is perfectly balanced with **25,000 positive** and **25,000 negative** reviews.

---

## Model & Performance

The sentiment classification is performed by an LSTM model with the following architecture:

- **Embedding Layer**: Vocabulary Size = 5000, Output Dimension = 128  
- **LSTM Layer**: 128 units  
- **Dense Layer**: 50 units, ReLU activation  
- **Output Layer**: 1 unit, Sigmoid activation  

The model was trained for **3 epochs** and achieved a **final test accuracy of 88.00%**.

---

## How to Run

1. Clone the repository.  
2. Ensure you have Python and the required libraries installed (`tensorflow`, `pandas`, `matplotlib`, `scikit-learn`).  
3. Open and run the `GISMA_B104_Artificial_Intelligence_&_Machine_Learning_Aryan_Mishra_Final_Project.ipynb` notebook in a Jupyter environment or Google Colab.  

---

## Technology Stack

- Python  
- TensorFlow & Keras  
- Pandas  
- Matplotlib & Seaborn  
- Scikit-learn  
- Jupyter Notebook  
