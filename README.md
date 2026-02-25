🎬 Netflix Movies & TV Shows Clustering Project
📌 Project Type

Unsupervised Learning (Clustering)

👤 Contribution

Individual

📖 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) and Unsupervised Machine Learning (Clustering) on the Netflix Movies & TV Shows dataset.

Netflix contains thousands of titles across different genres, ratings, countries, and release years. The objective of this project is to group similar content together using clustering techniques so that Netflix can better understand content patterns and improve recommendation strategies.

The project follows a structured machine learning pipeline including:

Data Cleaning

Missing Value Handling

Feature Engineering

Text Preprocessing

TF-IDF Vectorization

Feature Scaling

Dimensionality Reduction

Clustering Model Implementation

Model Evaluation using Silhouette Score

Hyperparameter Tuning

Model Saving for Deployment

🎯 Problem Statement

To analyze Netflix content data and build a clustering model that groups similar movies and TV shows together based on textual descriptions and numerical features in order to assist Netflix in improving content categorization and recommendation systems.

📊 Dataset Description

The dataset contains information about Netflix Movies and TV Shows including:

show_id

type (Movie / TV Show)

title

director

cast

country

date_added

release_year

rating

duration

listed_in

description

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

TF-IDF Vectorizer

PCA

KMeans

Hierarchical Clustering

DBSCAN

Joblib

🔍 Exploratory Data Analysis (EDA)

We performed:

Content Type Distribution

Release Year Trends

Country-wise Distribution

Rating Distribution

Duration Analysis

Correlation Heatmap

PCA Visualization

15+ Meaningful Visualizations following UBM Rule

🤖 Machine Learning Models Implemented
1️⃣ KMeans Clustering

Used for centroid-based clustering

Achieved best Silhouette Score

Selected as Final Model

2️⃣ Hierarchical Clustering

Used linkage-based clustering

Compared using Silhouette Score

3️⃣ DBSCAN

Density-based clustering

Useful for identifying noise

📈 Model Evaluation

Evaluation Metric Used:

🔹 Silhouette Score

Measures cluster separation quality

Value range: -1 to +1

Higher score → Better clustering

KMeans achieved the highest Silhouette Score, making it the final selected model.

🏆 Why KMeans Was Selected

Better cluster separation

Higher Silhouette Score

Stable cluster formation

Easy scalability for large datasets

Suitable for content grouping

🚀 Business Impact

This clustering solution helps Netflix:

Understand content similarity patterns

Improve content categorization

Enhance recommendation engines

Identify underrepresented content categories

Make data-driven content acquisition decisions

💾 Model Deployment

The final KMeans model is saved using:

joblib.dump(model, "netflix_kmeans_model.pkl")

It can be loaded later for prediction on new data.

📂 Project Structure
Netflix-Clustering-Project/
│
├── netflix.ipynb
├── README.md
└── NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv
🔮 Future Improvements

Add content recommendation system

Use advanced NLP embeddings (BERT, Word2Vec)

Perform Genre-based deep clustering

Deploy as Streamlit Web App

Implement AutoML tuning

🎯 Conclusion

This project successfully demonstrates how unsupervised machine learning can be applied to real-world streaming platforms like Netflix to uncover meaningful content groupings.

By combining EDA, Feature Engineering, NLP, and Clustering Algorithms, we built a scalable and deployment-ready clustering model that can support intelligent content analysis and recommendation systems.

🙌 Thank You

If you found this project helpful, feel free to ⭐ star the repository!
