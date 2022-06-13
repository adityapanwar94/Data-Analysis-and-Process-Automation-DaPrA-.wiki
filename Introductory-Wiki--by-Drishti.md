
***
<h1 align="center">Welcome to the Data-Analysis-and-Process-Automation (Introductory Wiki)</h1>

***
## My understanding of the project:

e-Yantra Robotics Challenge has massive participation every year, with students registering by filling up their user profiles. These profiles gathered information about the users, ranging from their year and branch of engineering to the online courses and the skills they have acquired. This dataset is a source of assigning competition themes to the group of individuals participating as a team. **Thus, the project aims a devising a technique that can allocate a suitable theme for a particular group of participants based on their profile data. We have to develop a machine learning-based recommendation system that suggests themes for the new participants based on their profiles and previous year's data.**

***
## Why do we need recommendation systems?

[Link to the article for this section](https://iopscience.iop.org/article/10.1088/1757-899X/1098/3/032039/pdf)

Since the global phenomena of the world wide web and connectivity of the internet have reached every household, the abundance of resources and content makes it almost impossible to filter out the most relevant part of the data. Everything from books, journals, articles, TV shows, subjects and courses was limited in the count due to a lack of information. Hence, owing to the information overload caused by the internet, we require modern tools for content personalisation in the big data realm. So, the need for a recommendation system is evident in our everyday life. Further, the number of courses in the framework of smart education today has dramatically increased. 
</br>
The course recommender systems are a versatile system for students with diverse interests and unique skills to opt for the perfect subject without manually analysing the vast profiles and resumes. 
Finally, a theme recommender system curated for our problem statement will automate the theme and task allotment process. The advantage of such systems can be seen from the fact that these algorithms consider every parameter of the vast user's profile, ranging from age, gender, education, grades, skills, experience etc. The focus on every parameter might not be possible in the case of manual theme delegation.


***

## Literature Review:

### An Automated Recommender System for Course Selection (Research Paper)

| Topic | Details |
| ------------- | ------------- | 
| Summary | <p> Developing elective course recommender based on the grades of previous incoming or present students. Implements collaborative filtering with association rule mining technique. Not only recommends courses but specifies the expected grades. </p> | 
| Methodology | K-means clustering is performed to create groups of similar students based on the electives selected and grades achieved. K-nearest neighbour is implemented to determine the cluster similar to the incoming student based on his previous course grade and the course grade of mean students in the n-cluster. An association rule is generated, which defines the set of courses that will generate the best grades possible. For example: if a student has an A in algo and a D in OS, then he can opt for parallel to achieve more than the minimum grade, which is C. Association rules generated defined the recommendation for the electives. Courses with grades less than the minimum threshold were not recommended (Need more clarity on the recommendation part). |
| Relevance/Similarity to project |  We can utilise the results of previous themes. For example, for a theme involving ROS, we can develop association rules from the data of the top 10 teams that performed exceptionally in the theme. |
| Notes | Might require performance data of previous themes |

### A Course Recommender System based on Career Interests (Research Paper)

| Topic | Details |
| ------------- | ------------- | 
| Summary | <p> Course recommendation is based on the student's specified career goals and skills. Utilise course dataset and job description dataset. </p> | 
| Methodology | The course dataset had columns like course description and outcomes. The outcome column was preprocessed to determine the related skill. The job description dataset was implemented with the same data preprocessing techniques. K-means clustering grouped the job description data into relevant clusters. The user-entered query (list of skills) went through TF-IDF keyword extraction to store the top 10 keywords from the user query into a separate list. The list of skills acquired from both algorithms are combined and fed to the recommendation engine, which determines the cosine similarity score between the user skills and course skills.  |
| Relevance/Similarity to project | We can implement the same technique by comparing the skills involved with the theme and the entire team. Also, by assigning weights to the level of skills the team has (novice, intermediate, professional) and to the themes, we can significantly improve the algorithm. |
| Notes | None |

### Build a Recommendation Engine With Collaborative Filtering (Web Article)
[Build a Recommendation Engine With Collaborative Filtering](https://realpython.com/build-recommendation-engine-collaborative-filtering/#:~:text=Collaborative%20filtering%20is%20a%20technique,similar%20to%20a%20particular%20user.)

| Topic | Details |
| ------------- | ------------- | 
| Summary | <p> Provides a basic understanding of collaborative filtering and its working principle with the help of an example. Explains the steps involved in building collaborative filtering and its types. </p> | 
| Learnings | Collaborative filtering works on a dataset which consists of users and items. The user should rate the given items in the dataset. The rating is according to a set scale, for example, a range of 1 to 5 where 5 is the highest. The various types of collaborative filtering techniques define the approach adopted. The memory-based collaborative filter finds out the group of users similar to the target user with cosine similarity. Now, the ratings of the target user are predicted based on the average ratings of the top 5 to 10 users most similar to the target user. Similarly, the article went through user and item-based collaborative filtering. Further, it explained the dimensionality reduction technique for sparse data matrices. |
| Relevance/Similarity to project | If we take the feedback data into account, we can implement this technique as the ratings over the theme will be provided by the previous participants. |
| Notes | The feedback data might not be adequate. |









***
