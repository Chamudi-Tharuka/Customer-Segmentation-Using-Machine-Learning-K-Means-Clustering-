# Customer-Segmentation-Using-Machine-Learning-K-Means-Clustering-
This project performs customer segmentation using unsupervised machine learning (K-Means) based on marketing and spending behavior. The goal is to help businesses identify customer groups for targeted marketing, promotions, and personalized strategies.

#  Project Overview

<p>This project includes:
<ul>
  <li>Data cleaning and preprocessing</li>
  <li>Feature engineering</li>
  <li>Exploratory Data Analysis (EDA)</li>
  <li>Visualization of customer behavior</li>
  <li>Applying K-Means clustering</li>
  <li>Using PCA to visualize customer segments</li>
  <li>Saving the final ML model for deployment</li>
</ul>
</p><br>

#  Technologies Used
<ul>
  <li>Python</li>
  <li>Pandas, NumPy</li>
  <li>Seaborn, Matplotlib</li>
  <li>Scikit-Learn</li>
  <li>Joblib (for model saving)</li>
  <li>Jupyter Notebook</li>
</ul><br>

#  Data Preprocessing
<p>The following steps were performed:<br>

✔ Handling missing values<br>
✔ Converting dates into usable formats<br>
✔ Creating new features:<br>
<ul>
  <li>Age</li>
  <li>Total_Children</li>
  <li>Total_Spending</li>
  <li>Customer_Since</li>
  <p>✔ Encoding acceptance of marketing campaigns</br>
  ✔ Standardizing numerical features</p>
</ul></p> <br>

#  Exploratory Data Analysis (EDA)
<p>The project visualizes:<br><br>
<ul>
  <li>Age distribution</li>
  <li>Income distribution</li>
  <li>Total spending patterns</li>
  <li>Correlations between features</li>
  <li>Boxplots by education & marital status</li>
  <li>Average spending by education level</li>
  <li>Campaign acceptance rate</li>
</ul></p><br>

# Machine Learning - K-Means Clustering

<p>The project applies K-Means clustering:<br>
<ul>
  <li>Elbow method used to find optimal k</li>
  <li>Final model uses: k = 4</li>
  <li>Customer segments created based on</li>
  <ul>
    <li>Age</li>
    <li>Income</li>
    <li>Spending</li>
    <li>Purchase behavior</li>
    <li>Website interactions</li>
    <li>Recency</li>
  </ul>
</ul>
</p><br>

# Features used for clustering:
<p>['Age', 'Income', 'Total_Spending','NumWebPurchases', 'NumStorePurchases', 'NumWebVisitsMonth', 'Recency']</p> <br>

# Cluster Visualization (PCA)
<p>PCA reduces the dataset to 2 dimensions to visualize customer segments:</p>
<ul>
  <li>Each point = one customer</li>
  <li>Colors = assigned cluster</li>
  <li>Helps understand group separation visually</li>
</ul> <br>

# Model Saving
<p>The following files are saved for later use:<br>
<ul>
  <li>kmeans_model.pkl</li>
  <li>scaler.pkl</li>
</ul>
These allow you to reuse the clustering model without retraining.</p><br>

# Results
<ul>
  <li>4 customer clusters identified</li>
  <li>Visual segmentation using PCA</li>
  <li>Insights into customer behavior patterns</li>
  <li>Reusable model for marketing applications</li>
</ul>


























































