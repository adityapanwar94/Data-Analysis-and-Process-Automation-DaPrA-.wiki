# Tagging Analysis Project
## Learnings through the implementation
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
## Relevance to the project
* Most of the data cleaning tasks can be applied similar other data sets also, and can be used in our project as well if required.
* The data analysis for selecting the features also seems to be generic.
* Some of the models like k-means clustering and decision trees can be used in the main project as well.