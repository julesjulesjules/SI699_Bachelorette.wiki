1. What did we try? (essentially, the 'methods' of a paper for all the options that we tried)
2. How does the system account for the process of the show?

***
# Models
**Baseline**  
The baseline for our project was a random selection. Our initial intention was to be able to improve prediction to better than chance. For the random baseline, each week a random name was selected from the remaining contestants and compared with the actual winner of the season.    

**Survival Analysis**  
During the first stages of this project, we implemented a survival analysis using _lifelines_ for Python (0.18.5)(https://lifelines.readthedocs.io/en/latest/). Due to the small dataset, the analysis was not successful in providing any meaning to the analysis.  

**Random Forest**  
sklearn Random Forest Classifier (XXX version) (https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)

**Naive Bayes**
sklearn Naive Bayes (XXX Version) (https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.GaussianNB.html)  

***
**Methods**  
Train on week of Seasons 8-13, predict week of Season 14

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

