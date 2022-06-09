
***
<h1 align="center">Welcome to the Data-Analysis-and-Process-Automation (Introductory Wiki)</h1>

***
## My understanding of the project:

Eyantra Robotics Challenge has massive participation every year, with students registering by filling up their user profiles. These profiles gathered information about the users, ranging from their year and branch of engineering to the online courses and the skills they have acquired. This dataset is a source of assigning competition themes to the group of individuals participating as a team. **Thus, the project aims a devising a technique that can allocate a suitable theme for a particular group of participants based on their profile data. We have to develop a machine learning-based recommendation system that suggests themes for the new participants based on their profiles and previous year's data.**


***
## Literature Review:

### An Automated Recommender System for Course Selection 

| Topic | Details |
| ------------- | ------------- | 
| Summary | <p> Developing elective course recommender based on the grades of previous incoming or present students. Implements collaborative filtering with association rule mining technique. Not only recommends courses but specifies the expected grades. </p> | 
| Methodology | K-means clustering is performed to create groups of similar students based on the electives selected and grades achieved. K-nearest neighbour is implemented to determine the cluster similar to the incoming student based on his previous course grade and the course grade of mean students in the n-cluster. An association rule is generated, which defines the set of courses that will generate the best grades possible. For example: if a student has an A in algo and a D in OS, then he can opt for parallel to achieve more than the minimum grade, which is C. Association rules generated defined the recommendation for the electives. Courses with grades less than the minimum threshold were not recommended (Need more clarity on the recommendation part). |
| Relevance/Similarity to project |  We can utilise the results of previous themes. For example, for a theme involving ROS, we can develop association rules from the data of the top 10 teams that performed exceptionally in the theme. |
| Notes | Might require performance data of previous themes |

### A Course Recommender System based on Career Interests

| Topic | Details |
| ------------- | ------------- | 
| Summary | <p> Course recommendation is based on the student's specified career goals and skills. Utilise course dataset and job description dataset. </p> | 
| Methodology | The course dataset had columns like course description and outcomes. The outcome column was preprocessed to determine the related skill. The job description dataset was implemented with the same data preprocessing techniques. K-means clustering grouped the job description data into relevant clusters. The user-entered query (list of skills) went through TF-IDF keyword extraction to store the top 10 keywords from the user query into a separate list. The list of skills acquired from both algorithms are combined and fed to the recommendation engine, which determines the cosine similarity score between the user skills and course skills.  |
| Relevance/Similarity to project | We can implement the same technique by comparing the skills involved with the theme and the entire team. Also, by assigning weights to the level of skills the team has (novice, intermediate, professional) and to the themes, we can significantly improve the algorithm. |
| Notes | None |









***
