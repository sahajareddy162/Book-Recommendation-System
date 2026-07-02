# Book Recommendation System

## Overview

This project is a Book Recommendation System built using Python and Machine Learning. The system analyzes user ratings and book information to recommend books similar to a chosen title. By using collaborative filtering techniques and similarity measures, the model helps users find books based on the preferences of other readers.

The project showcases important data science concepts such as data cleaning, exploratory data analysis, data preprocessing, recommendation systems, and machine learning model development.

---

## Objectives

* Build a personalized book recommendation system.
* Analyze user-book rating patterns.
* Identify similarities between books based on user preferences.
* Generate relevant book recommendations for a given book title.
* Show the practical use of collaborative filtering techniques.

---

## Dataset

The project uses the Book-Crossing Dataset, which contains information about books, users, and user ratings.

### Dataset Files

* Books.csv – Book metadata including title, author, publisher, and year of publication.
* Users.csv – User information.
* Ratings.csv – User ratings assigned to books.

### Dataset Link

https://www.kaggle.com/datasets/syedjaferk/book-crossing-dataset

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Google Colab / Jupyter Notebook

---

## Project Workflow

### 1. Data Collection

* Imported book, user, and rating datasets.
* Loaded data into Pandas DataFrames.

### 2. Data Cleaning

* Identified and handled missing values.
* Removed unnecessary records.
* Standardized data formats.

### 3. Data Integration

* Merged book information with user ratings using the ISBN field.
* Created a consolidated dataset for analysis.

### 4. Data Filtering

* Filtered active users who provided enough ratings.
* Retained books with enough user engagement to improve recommendation quality.

### 5. Feature Engineering

* Created a user-book interaction matrix.
* Filled missing rating values with zeros.

### 6. Model Development

* Implemented a recommendation engine using the K-Nearest Neighbors (KNN) algorithm.
* Used cosine similarity to identify books with similar rating patterns.

### 7. Recommendation Generation

* Accepted a book title as input.
* Retrieved the most similar books based on user rating behavior.

---

## Machine Learning Approach

### Collaborative Filtering

The recommendation system is based on Collaborative Filtering, which assumes that users who liked similar books in the past are likely to enjoy similar books in the future.

### Algorithm Used

**K-Nearest Neighbors (KNN)**

* Similarity Metric: Cosine Similarity
* Algorithm: Brute Force Search

The model identifies neighboring books in the user-book rating space and recommends books with the highest similarity scores.

---

## Sample Output

### Input Book

```text
The Da Vinci Code
```

### Recommended Books

```text
Angels & Demons
Digital Fortress
Deception Point
The Lost Symbol
The Partner
```

*Recommendations may vary depending on dataset filtering and model configuration.*

---

## Key Skills Demonstrated

* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Data Merging and Transformation
* Recommendation Systems
* Collaborative Filtering
* Machine Learning with Scikit-learn
* Similarity Analysis
* Python Programming

---

## Conclusion

This project shows how machine learning can be used to build smart recommendation systems that help users discover relevant books based on shared reading preferences. The solution provides a practical example of collaborative filtering and similarity-based recommendation techniques widely used in e-commerce, entertainment, and digital content platforms.