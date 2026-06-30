Clustering Hands-On

Overview
This project demonstrates unsupervised machine learning techniques using the Iris dataset from scikit-learn. The notebook explores the data, applies K-Means and DBSCAN clustering algorithms, visualizes the results, and compares the clustering performance.

Dataset
- Iris dataset from scikit-learn
- 150 flower samples
- Four features: sepal length, sepal width, petal length, and petal width

Methods
- Data exploration and visualization
- Feature scaling with StandardScaler
- K-Means clustering
- DBSCAN clustering
- Cluster evaluation using a confusion matrix and Adjusted Rand Index

Results
- K-Means performed best with K = 3 and closely matched the three Iris species.
- DBSCAN identified clusters without requiring the number of clusters in advance and was able to detect potential noise points.
- K-Means worked better overall for this dataset, while DBSCAN was useful for detecting outliers.

Technologies Used
- Python
- pandas
- matplotlib
- scikit-learn
- Jupyter Notebook

Conclusion
This project demonstrates how unsupervised learning can identify patterns in data. K-Means and DBSCAN each have advantages depending on the dataset and the clustering problem being solved.
