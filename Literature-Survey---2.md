# Welcome to the Data-Analysis-and-Process-Automation (Introductory Wiki)
## My Understanding of the project:
The eYRC - Eyantra robotics competition comes up with different themes for projects every year. The challenging task is to allot the themes for the registered teams. The aim of this project is to automate the allotment of themes/projects through machine learning models. The dataset available will consist of different parameters(skills required) for each project theme and the details of the skills, resources of each participant. The model should be able to map these and recommend appropriate theme to the team using any kind of methods like clustering, content-based filtering., etc.

## Literature survey - Course Recommendation Systems

| **Title of the paper**      | **PCRS: Personalized course recommender system based on hybrid approach** |
|  -------------------------  | -----------------------------------------------------------------   |
|**Link**                     | https://sci-hub.hkvisa.net/10.1016/j.procs.2017.12.067 |
| **Summary**                 | The concept of recommendation system has been adopted by various commercial organizations and has well profited their growth. The same method can be applied in education to enhance learning opportunities in e-learning platforms. Each learner has to find the niche course for his/her interest which is a tedious process, hence a personalized course recommender system based on hybrid approach is developed to tackle this issue. |
| **Proposed methodology**    | The system makes use of the N-Gram query classification method which divides a given query into N number of queries which can maximize the information retrieval process. Then query expansion is applied using WordNet. Term frequency method is used to categorize and recommend filtered courses. |
| **Inference**               | The proposed methodology based on hybrid approach has increased the number of retrieved courses and also the relevancy, thus has increased the overall accuracy. |
| **Relevance/Similarity to the project** | The user data and interests can be used to create different permutations of words and similarity between attributes or parameters of the available course or projects are matched. |


| **Title of the paper**      | **Knowledge-based recommendation: a review of ontology-based recommender systems for e-learning** |
|  -------------------------  | -----------------------------------------------------------------   |
|**Link**                     | https://link.springer.com/article/10.1007/s10462-017-9539-5 |
| **Summary**                 |  In conventional methods like Content based filtering and collaborative filtering, the system considers only the previous ratings and does not make use of the individual characteristics of the user. Knowledge based or ontology based systems can improve the recommendations in the education domain i.e. e-learning platforms. This article mainly discusses different types of recommendation systems and the possible advantages of adapting ontology based recommender systems. |
| **Inference**               | Ontology is used to make relationship between user and their preferences and a knowledge based recommender system that makes use of ontology is called ontology based recommender system. The system with such methodology does not experience cold start problem and sparsity problems as it uses domain knowledge.|

| **Title of the paper**      | **Combination of machine learning algorithms for recommendation of courses in E-Learning System based on historical data** |
|  -------------------------  | -----------------------------------------------------------------   |
|**Link**                     | https://sci-hub.hkvisa.net/10.1016/j.knosys.2013.04.015 |
| **Summary**                 | The approach used here is a combination of clustering techniques k-means, association rule, apriori rule. Here the recommender system is developed for learning management systems like moodle platform.  |
| **Proposed methodology**    | K-means clustering is used to cluster or group objects that are similar. N number of files of clusters are produced. Then Apriori rule algorithm is applied to find matching in all cluster files. The number of correct cluster are displayed as a result. Data preparation strategies involved here plays a key role to match the rules and clusters. |
| **Inference**               | The methodology only with apriori association rule requires data preparation process. The combined approach using Simple K-means clustering and Apriori association rule algorithm does not require data preparation stage and the number of association rules are more. This combined approach increases the strength of the association rule.|

## The need for recommender systems:
* The success of e-learning platforms or a competition depends on the number of learners who can consistently work on it till the completion.
* This requires optimized selection of students who can really perform well in that particular course work. 
* There are lot of avenues available for students in today's e-learning platforms. So the task of selecting the course, which can really match the student's interest is difficult and tedious. 
* To resolve all these issues recommender systems can be the best possible solution.
* In e-learning platforms, recommender systems can be used to give personalized course recommendations to each user based on their individual interests, skills and requirements. Such an approach can help the learners to improve their learning performance and satisfaction as well.
* In a competition such as eYRC, the process of allotment of themes plays a major role as it is the deciding factor of the performance of each team, hence there is need to allot best possible project for each team according their skills, interests and previous experience.
* Being a participant, the person might not be aware of various parameters required and the effort it takes to complete the project during the selection process. The system can help the participants in this regard and give optimized suggestions. 


