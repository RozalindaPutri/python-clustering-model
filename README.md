## Customer Segmentation for Telemarketing Optimization using Clustering in Python

📌 **Project Overview**
This project focuses on customer segmentation using an unsupervised machine learning approach to optimize telemarketing strategy in the banking industry. The analysis uses a simulated internal dataset containing customer demographics, financial balances, and product ownership information.
Data is cleaned (missing value removal, duplicate checking, outlier handling using Z-Score), transformed through encoding and standardization, and modeled using clustering algorithms such as K-Means and K-Medoids.
The models are evaluated using Silhouette Score to determine the optimal number of clusters. The final segmentation provides actionable business insights to support targeted product offerings and reduce telemarketing rejection rates.

🎯 **Objectives**
* Segment customers based on demographic and financial characteristics
* Compare K-Means and K-Medoids to determine the best clustering model
* Identify the optimal number of clusters using Silhouette Score
* Analyze product ownership patterns across customer segments
* Provide data-driven recommendations to improve telemarketing effectiveness

📊 **Key Metrics Analyzed**
* Customer distribution by age and city
* Product ownership distribution
* Average total relationship balance per segment
* Average total product holding per segment
* Silhouette Score comparison (k = 3–5)
* Cluster profiling analysis

🔍 **Key Insights**
* Age is the strongest differentiating factor across clusters
* Three main customer segments were identified using K-Means (k=3)
* Younger customers tend to have active product usage
* Senior customers hold higher balances but fewer product variations
* Productive-age customers show the highest cross-selling potential
* Silhouette score indicates acceptable clustering but still room for improvement

🛠 **Tools Used**
* Python (Pandas, NumPy, Scikit-learn, Scikit-learn-extra)
* Matplotlib & Seaborn
* Google Colab
* Dataset: Simulated Clustering Dataset (non-real data)
* Presentation: Business Proposal Slide Deck (PDF)

📂 **Project Deliverables**
* End-to-end clustering notebook
* Cleaned and preprocessed dataset
* Trained K-Means & K-Medoids models
* Silhouette Score evaluation results
* Cluster visualization and profiling
* Business recommendation presentation

📝 **Notes**
* This project emphasizes unsupervised learning for customer segmentation in financial services.
* The dataset is simulated and used for educational purposes only.
* Future improvements may include adding behavioral transaction variables, testing additional clustering methods (Hierarchical/DBSCAN), expanding cluster range, and advanced feature engineering.
