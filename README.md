# Recipe Review Rating Prediction

## Overview
This project applies natural language processing (NLP) and machine learning techniques to predict recipe review ratings based on raw text and associated metadata. The goal is to classify user sentiment and understand the primary drivers behind positive and negative recipe feedback.

## Dataset
The dataset consists of over 18,000 recipe reviews. Features include:
* **Raw Review Text:** The text content of the user's review.
* **Metadata:** Additional contextual data points (e.g., user reputation, thumbs up/helpful votes).
* **Target Variable:** Recipe rating (Actual vs. Predicted).

## Tech Stack & Tools
* **Language:** Python
* **Libraries:** `scikit-learn`, `pandas`, `numpy`, `seaborn`, `matplotlib`, `wordcloud`
* **Techniques:** TF-IDF Vectorization, Text Preprocessing, Exploratory Data Analysis (EDA)
* **Models:** Logistic Regression, K-Nearest Neighbors (KNN)

## Key Findings & Limitations
* **Feature Engineering:** Transforming raw text into structured TF-IDF vectors allowed the models to identify key phrasing associated with specific rating tiers.
* **Class Imbalance:** The dataset exhibited a strong skew toward highly positive (5-star) reviews. This class imbalance occasionally caused the model to over-predict the majority class, requiring careful error analysis to distinguish between nuanced 4-star and 5-star reviews.

## Repository Structure
* `RecipeReviewPrediction.ipynb`: The main Jupyter Notebook containing the end-to-end workflow, including data ingestion, cleaning, EDA, model training, and error analysis.
* `requirements.txt`: List of dependencies required to run the environment.

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/adampang27/Recipe-Review-Prediction.git](https://github.com/adampang27/Recipe-Review-Prediction.git)