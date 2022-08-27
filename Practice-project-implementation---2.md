# Tagging Analysis Project
## Learnings through the implementation of Data cleaning
* The project's aim was to allot themes to the participating teams in the eYRC, with the datasets of 2016, 2017 and 2018 available. The dataset included different details like team details, test scores, previous experience and selection criteria.
* So to implement this project the step done was data analysis and cleaning. The basic dataset consists of various attributes like Team id, eYRC Year, discipline id, eYRC theme, Score and so on.
* To draw proper inferences from the available data, various data cleaning methods were applied,
1. Sorting the data based on Team ID
1. Removing teams with less than four members
1. Removing teams that did not take up the test
1. Convert eYRC year to frequency(experience)
1. Splitting the eYRC certificate column
1. Applying one hot encoding techniques to create separate branch and certificate columns.
* All these methods were together used as the data cleaning pipeline for all three year's datasets and in turn csv file of cleaned data was created.
* Then the unwanted columns and duplicate rows were removed to create cleaned grouped data.
* Hence this implementation helped to get familiarized with functions and methods of data cleaning.
## Understanding of the project - Further implementation
* The further task is to combine project preferences and subject intensive score data with the cleaned dataset - merge the data based on Team ID.
* Cleaning other datasets which includes test details.
* In data analysis part, different plots like bar chart, pie chart, box plot were analyzed to understand the data points and to select the appropriate model.
* Different ml models were tried with the data to find the most accurate method to be applied.
## Learnings through implementation of data analysis 
* The data analysis part was mainly carried out using some important python modules like matplotlib, pandas_profiling and seaborn.
* The pandeas_profiling proved to be very helpful because it gave a detailed report of the attributed or features present in the dataset and also helps to check the correctness of the data cleaning task performed so far.
* The following charts were implemented for analyzing and visualizing data
1. Pie Chart giving a Distribution of Participants from Each Branch
1. Pie Chart giving a Distribution of Participants from Each Discipline
1. Pie Chart to Show Distribution of Which Year Students Took More Part
1. Bar chart to show Frequency of Participations in e-Yantra Before 2016
## Labeled dataset preparation
* The themes allotted to each teams in past years 2016, 2017 were used to label the dataset.
* The theme labels were checked for duplicates and cleaned.
* Then, these labels were added with the existing cleaned grouped dataset.
* The theme matrix was also cleaned, and the required information such as score of individual subjects were added to the dataset.
* Hence the labeled dataset consists of existing information, score info and theme labels.
## Relevance to the project
* Most of the data cleaning tasks can be applied similar other data sets also, and can be used in our project as well if required.
* The data analysis for selecting the features also seems to be generic.
* The required labeled dataset can also be created in same procedure.
* Some of the models like k-means clustering and decision trees can be used in the main project as well.

# Book recommender system using KNN
## Summary
* The datasets available are books info, user info and ratings info.
* The approach used here is Collaborative Filtering Using k-Nearest Neighbors (kNN)
* The clusters of similar users based on common book ratings is found, and predictions are made using the average rating of top-k nearest neighbors.
## Key Takeaways
* This project gave an understanding of K Nearest Neighbors model.
* The total rating was considered as the prominent feature to cluster the books for prediction.
* The table is converted to 2D matrix and used for calculation.
* The Output returns the relevant suggestion of books along with distance values.
### Reference
https://www.kaggle.com/code/midouazerty/book-recommendation-system-with-machine-learning/notebook

