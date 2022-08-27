***
<h1 align="center">Welcome to the Practice Project Implementation Analysis </h1>

***
## Project Tagging Analysis-2019

### My understanding of the project:
1. The project is developed from the eYRC dataset from 2016, 2017 and 2018.
2. It has multiple files, one such file provides information such as team ID, year, role, eYRC year, theme, certificate, discipline id, department id and test score. The theme matrix file has theme names with a preference for team selection and subject-intensive scoring, and the department file divides the department into three categories whereas the year-wise data that is the eYSIP 2016, 2017 and 2018 defines the theme allotted to a set number of teams that year.
3. Thus the database for 2016 will consist of:
   * Team Details File - Consists of team id, score, department, branch, role and discipline.
   * Theme allocated - Consists of team id, theme allotted and eYRC weights.
   * Theme Matrix - Consists of preferences department-wise and subject intrusive scoring (whether the theme is algo heavy or mechanics heavy).

4. The data cleaning process started with discarding invalid teams with less than four members or that didn't appear for the test.
5. Further, separate columns for certificate level and frequency of participation were measured.
6. Every data preprocessing step was implemented separately and combined together to form a data pipeline for datasets from other years.
7. Decision tree classifier was implemented to predict intrusive scoring subjects wise, these predictive values were further implemented with classifiers such as random forest, KNN etc to predict themes.


### Key Takeaways:
1. The data cleaning and pre-processing steps were highly organised, as each function was implemented separately.
2. We aim to follow the techniques defined here to develop a systematic pipeline for the cleaning and preprocessing of the dataset.

### Queries:
1. Why there was a need for K-means clustering implementation?
2. The dataset for 2016, 2017 and 2018 had the theme matrix data is that provided for 2019 too?
3. Why the two-step prediction process?

***
## K-Means Clustering Project on College Data

### My understanding of the project:
1. The dataset comprises various details of some colleges, classified as public or private. Thus, this was a labelled dataset.
2. The target column was dropped to form an unlabelled dataset for k-means implementation.
3. Further, the predicted cluster values were compared with the target column to determine the accuracy of the model.

### Key Takeaways:
1. Helped us understand the K-means clustering implementation on the simple dataset.
2. Implemented methods to visualise those clusters through scatter plots.
3. Implemented a technique to determine the feature importance in each cluster. 
4. The technique involved converting the clusters into a binary class. Then, it treated the entire dataset as a classification problem and implemented a random forest classification technique.
5. The random forest classifier implemented the dataset with a cluster label as a binary class. Thus, with the help of feature importance functionality provided with these classifiers, we can find the contributing features towards the creation of this cluster as a binary class.

***
## K-Means clustering on Customer Segmentation data

### My understanding of the project:
1. An unlabelled dataset consisting of customer details like age, gender, annual income, and spending.

### Key Takeaways:
1. Implemented the silhouette performance score to determine the degree of separation of clusters.
2. Being an unlabelled dataset, implemented methods to find the optimal k-values or number of clusters through the elbow method.
3. Implemented the method stated in the previous project. It did work quite well for the unlabelled dataset too.


***
## Conclusion
According to our assumptions, our project will comprise an unlabelled dataset of the user profile from the Eyantra competition. By implementing the pre-processing methods extracted from the project tagging repository, we can filter out unnecessary and redundant and empty data points. 
Also, K means clustering seems like a promising approach while working with an unlabelled dataset. Thus, we aim to analyse the dataset with this methodology to determine the optimal number of clusters or groups of students which might be similar. Then we can extract the dominating features of each cluster, which are responsible for defining them and their separability from the others. Once we do that, we have to analyse the theme details to map the selected feature and find the similarities for theme allotment.

***
## References
The articles used to implement various methods on the above datasets are as follows:
1. [Clustering With More Than Two Features? Try This To Explain Your Findings](https://towardsdatascience.com/clustering-with-more-than-two-features-try-this-to-explain-your-findings-b053007d680a)
2. [K-means Clustering: Algorithm, Applications, Evaluation Methods, and Drawbacks](https://towardsdatascience.com/k-means-clustering-algorithm-applications-evaluation-methods-and-drawbacks-aa03e644b48a)
3. [Build Your Own Clustering Based Recommendation Engine in 15 minutes !!](https://towardsdatascience.com/build-your-own-clustering-based-recommendation-engine-in-15-minutes-bdddd591d394)
4. [Interpretable K-Means: Clusters Feature Importances](https://towardsdatascience.com/interpretable-k-means-clusters-feature-importances-7e516eeb8d3c)
5. [Clustering: K-Means](https://www.codecademy.com/learn/machine-learning/modules/dspath-clustering/cheatsheet#:~:text=K%2DMeans%3A%20Inertia,number%20of%20clusters%20(%20K%20))
6. [Feature selection for K-means](https://medium.com/analytics-vidhya/k-means-algorithm-in-4-parts-4-4-42bc6c781e46)
7. [In Depth: k-Means Clustering](https://jakevdp.github.io/PythonDataScienceHandbook/05.11-k-means.html)

Datasets and preliminary codebase were obtained from:
1. https://www.kaggle.com/code/kushal1996/customer-segmentation-k-means-analysis/data
2. https://www.kaggle.com/code/kushal1996/customer-segmentation-k-means-analysis/data

Some Resources for future reference:
1. https://github.com/daicoolb/RecommenderSystem-Paper
2. https://towardsdatascience.com/for-your-next-project-i-recommend-ab89cad53dec
3. https://towardsdatascience.com/feature-selection-techniques-in-machine-learning-with-python-f24e7da3f36e











