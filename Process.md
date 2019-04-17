1. What did we try? (essentially, the 'methods' of a paper for all the options that we tried)
2. How does the system account for the process of the show?

***
# Models
**Baseline**  
The baseline for our project was a random selection. Our initial intention for the project was to be able to improve prediction to better than chance by adding in information about contestant demographics and analyzed Twitter data. For the random baseline, we used a simulation of each week of the season where a random name was selected from the remaining contestants and compared with the actual winner of the season. Each contestant has a 1/n chance of being selected as the winner, where n is the number of remaining contestants.    

**Survival Analysis**  
During the first stages of this project, we implemented a survival analysis using _lifelines_ for Python (0.18.5)(https://lifelines.readthedocs.io/en/latest/). Due to the small dataset, the analysis was not successful in providing any meaning to the analysis, so we proceeded with other models.

**Random Forest**  
Using scikit-learn, we implemented a Random Forest Classifier (0.20.0) (https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html).  

**Naive Bayes**  
Using scikit-learn, we implemented a Naive Bayes Classifier (0.20.0) (https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.GaussianNB.html) 

The basic model setup was to train on one week of seasons 8-13, and predict the winner of Season 14 from the remaining contestants in that week, which gave us 10 weeks to predict the winner where the pool of remaining contestants got smaller. 

***
**Methods**  
To ensure that there was no data leakage and that we were using a reasonable split method, we thought about how to realistically approach the elimination of people over a 10 week period and if, as the end got closer, Twitter users would be able to better tell who would win the bachelorette's heart. The initial model looked at training on all of the data rather than week-by-week;  however, to provide a more realistic approach, where a Twitter user watched or is watching weekly. The train/test split gives us Seasons 8-13 as training and then we will predict the winner of the Season 14.

The model works by training on a weekly time schedule, so it will consider tweets that were published during the weekly show and after until the start of the next show. The model works by training on a week in Seasons 8-13, then predicting the winner of Season 14 using data from the week.

Features included:  
Demographic information (age, occupation)
Twitter mentions incorporated with sentiment analysis (total, positive, negative, neutral, with word choose, with word win)
Dates (number of people included in group date)
Roses (indicative of rose given to contestant by bachelorette, which guarantees them on the show until the next week)

For the features, we used 4 approaches - use raw features (as calculated), use weighted features, use a past/current feature model which is considered a moving average and use normalized features. Using the raw features puts the same importance on all variables in all weeks, but does not account for the fact that features using different scales will cause some unexpected results. Weighted features is a method that places importance on specific features that implies that the selected features are more important and should therefore be accounted for more in the model. Past/current features refer to a type of weighted features method where the past variables are weighted lower than the current, implying that the more current information is most important and will be the most useful for the model. And the final approach uses normalized features to create a more level playing field for all the features.


Variables included to train/test:
If using sentiment option
If using weighted option
If using past/present option

