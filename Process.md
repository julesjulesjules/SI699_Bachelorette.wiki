1. What did we try? (essentially, the 'methods' of a paper for all the options that we tried)
2. How does the system account for the process of the show?

***
# Models
**Baseline**  
The baseline for our project was a random selection. Our initial intention for the project was to be able to improve prediction to better than chance by adding in information about contestant demographics and analyzed Twitter data. For the random baseline, we used a simulation of each week of the season where a random name was selected from the remaining contestants and compared with the actual winner of the season. Each contestant has a 1/n chance of being selected as the winner, where n is the number of remaining contestants.    

**Survival Analysis**  
During the first stages of this project, we implemented a survival analysis using _lifelines_ for Python (0.18.5)(https://lifelines.readthedocs.io/en/latest/). Due to the small dataset, the analysis was not successful in providing any meaning to the analysis, so we proceeded with other models.

**Random Forest**  
sklearn Random Forest Classifier (XXX version) (https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)

**Naive Bayes**  
sklearn Naive Bayes (XXX Version) (https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.GaussianNB.html)  

***
**Methods**  
We thought about how to appropriately split our data set to provide a realistic approach to this prediction task and decided to split our data into the training set, which included The Bachelorette Seasons 8-13, and our test set which was The Bachelorette Season 14. The basic model setup was to train on one week of seasons 8-13, and predict the winner of Season 14 from the remaining contestants in that week, which gave us 10 weeks to predict the winner where the pool of remaining contestants got smaller.

Use raw features (as calculated)  
Use weighted features  
Use past/current (moving average) 

Features included:  
Demographic (age, occupation)
Twitter mentions (total, positive, negative, neutral, with word choose, with word win)
Dates
Roses


Variables included to train/test:
If using sentiment option
If using weighted option
If using past/present option

