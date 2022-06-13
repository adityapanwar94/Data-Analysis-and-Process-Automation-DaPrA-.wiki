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

