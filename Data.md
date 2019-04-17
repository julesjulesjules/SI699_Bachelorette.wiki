NOTES: (To remove when page is finished)
1. Where did the show data come from?
2. Twitter data 
3. How did we make any variables that were 'made'
4. Missing, how were those handled



# Data Downloads

**bachelorette_538.csv**  
https://www.kaggle.com/fivethirtyeight/fivethirtyeight-bachelorette-dataset/version/4  
Downloaded on 1/22/2019

**bachelorettes.csv**   
**bachelorette-contestants.csv**  
https://www.kaggle.com/brianbgonz/the-bachelorette-contestants  
Downloaded on 1/22/2019  

**ette_showtimes.csv**  
Data taken from each season's bachelorette Wikipedia page  
Accessed from https://en.wikipedia.org/wiki/The_Bachelorette

**ette_cont_occ_group.csv**  
File contains occupation grouping data (see below for details)  
(Where did this file come from? Munging.ipynb?)

DEMOGRAPHIC DATASET - manually edited to ensure better matching (periods removed from abbreviated nicknames, X's added for missing last names, occupation grouping added, first names changed to nicknames used in contest)

***
# Twitter Data 
Twitter Data was accessed through University of Michigan School of Information Twitter database. The Tweets contained in the database are a 10% sequential sample from the entire Tweet stream. It covers July 2011 - present, but there are multiple holes in between due to data collection and contract issues.  Tweets that contained the following queries in the specified date ranges were pulled from the database and used for the analysis:

Queries:
The Bachelorette, #BacheloretteABC, #Bachelorettenation, #Bachelorettenews, #TheBachelorette, #BachleoretteMonday, #Bachelorettefantasyleague, #Bachbracket

The Bachelor, #BachelorABC, #Bachelornation, #Bachelornews, #TheBachelor, #BachelorMonday, #Bachelorfantasyleague, #Bachbracket  

|StartDate|EndDate|Season|
|---------|-------|------|
|05-14-2012|07-23-2012|8|
|05-27-2013|08-05-2013|9|
|05-19-2014|07-28-2014|10|
|05-18-2015|07-27-2015|11|
|05-23-2016|08-01-2016|12|
|05-22-2017|08-07-2017|13|
|05-28-2018|08-06-2018|14|

Aggregation and analysis included Sentiment Analysis (_textblob_ (0.15.3)) and raw counts. Each Tweet was classified as Positive, Neutral, or Negative using the textblob sentiment analysis, then the results were counted for each contestant - if the Tweet contained the first name of the contestant. In addition to sentiment, Tweets were counted if they contained the word "win" or "choose" and the contestant's first name. In order to ensure the model did not receive features that contained information about the following week's show, the counts were subsetted into weeks where the week was the start of the show of the previous week to just before the start of the show of the current week. The sentiment counts, win counts, choose counts, and total counts by week were used as features in the prediction model.

# Files Involved in Data Cleaning Process

ette_cont_occ_group.csv, bachelorette_538.csv, bachelorettes.csv go into MakingBacheloretteSet.ipynb, which outputs bachelorette_forprediction.csv

***

## Seasons

**Bachelorette Seasons NOT Included**  
Season 3 - No demographic data  
Season 7 - Two Ryan M's that could not be reconciled in merge  
Seasons 1-7 - Twitter data could only be accessed for 2012 and later 

***

## Bachelorette and Contestant Occupations

For both the Bachelorettes and Contestants, occupations were grouped into the following categories: 

* Management/Business/Financial Operations
* Computer and Mathematical
* Architecture and Engineering
* Life, Physical, and Social Science
* Community and Social Service
* Legal
* Educational and Library
* Art and Design
* Entertainment and Media
* Sports
* Healthcare
* Food Preparation and Serving
* Building/Grounds/Maintenance/Construction
* Personal Care and Service
* Sales
* Office and Administrative Support
* Farming/Fishing/Forestry
* Transportation
* Military

This list was modified from https://www.bls.gov/soc/2018/major_groups.htm, visited on February 7th, 2019. Based on the abundance and perceived diversity of the Management/Business/Financial Operations category in the Contestant data, it was decided that it should be broken down further into the following categories: 

* Executive
* Entrepreneur
* Real Estate/Realtor
* Accounting
* Consultant
* Analyst
* Finance/Investment/Banking
* Contractor/Developer
* Manager
* Business Owner

An 'Other' category was added, to provide a group for those listed occupations that did not fit into one of the predefined categories.

In order to group the occupations, each team member worked through the list of contestants, making a new column with the occupation group they thought fit best. Then the lists were compiled side-by-side, and disagreements were discussed until consensus was formed. 
 
There were occupations that could be classified in multiple categories that came up often that the team members agreed on additional rules to be consistent. If the listed occupation included 'Sales' in the description, it was categorized as 'Sales'. If the listed occupation included 'Manager' in the description, it was categorized as 'Manager'. For the occupation 'Sales Manager', the team agreed to categorize this as 'Sales' with the rationale being sales is a more distinct skill set.  

Occupations that were fitness-related (ie - Personal Trainer, Fitness Coach, etc.) were grouped as 'Personal Care and Service' since the projected purpose of these occupations is personal care focused. 
***

## Variables Used In bachelorette_forprediction.csv

| Variable | Description | Format | Creation Rules |
| --- | --- | --- | --- |
| SHOW | Name of the show | String; 'Bachelorette' ||
| SEASON | Season the contestant participated in | Integer; 8-14 ||
| ETTE_NAME | Name of the Bachelorette for the season | String; First and Last Name ||
| CONTESTANT | Season, first name, and first initial of the contestant | String; ##_FIRSTNAME_FIRSTINITIAL ||
| NAME | Name of the contestant | String; First and Last name ||
| AGE | Age of the contestant | Integer ||
| ELIMINATION-# | From 538 | (1-10) ||
| DATES-# | From 538 | (1-10) ||
| FIR-# | Extracted from Elimination; One if the contestant received a "first impression rose" from the Bachelorette in the given week | (1-10); Binary | 1 if the value for "ELIMINATION-#" equaled 'R1' |
| ROSE-# | Extracted from Elimination; One if the contestant received a rose from the Bachelorette in the given week | (1-10); Binary | 1 if the value for "ELIMINATION-#" equaled 'R' | 
| ##.#-Negative | Count of tweets classified with negative sentiment also containing the name of each contestant | Integer (2-11) ||
| ##.#-Positive | Count of tweets classified with positive sentiment also containing the name of each contestant | Integer (2-11)||
| ##.#-Neutral | Count of tweets classified with neutral sentiment also containing the name of each contestant | Integer (2-11) ||
| ##.#-choose | Count of the time the word "choose" was used in a tweet containing the name of each contestant | Integer (2-11) ||
| ##.#-win | Count of the time the word "win" was used in a tweet containing the name of each contestant | Integer (2-11) ||
| ##.#-total | Count of tweets containing the name of each contestant | Integer (2-11) ||
| AGE_DIFF | The difference in age between the contestant and the Bachelorette | Numeric | Bachelorette age - Contestant age |
| AGE_DIFF_MEAN_POOL | The difference in age between the contestant and the mean age of all contestants for the season | Numeric | Contestant age - Mean contestant age |
| AGE_DIFF_CAT | Calculated from AGE_DIFF; Categorical binning of the difference in age between the contestant and the Bachelorette | Numeric | value == 4 if the age difference is missing, value == 0 if the contestant is younger than the Bachelorette, value == 1 if the contestant and the Bachelorette are the same age, value == 2 if the contestant is older than the Bachelorette
| SAME_CITY | If the contestant and the Bachelorette have the same hometown city | Binary ||
| SAME_STATE | If the contestant and the Bachelorette have the same hometown state | Binary ||
| SAME_REGION | If the contestant and the Bachelorette have a hometown state in the same region | Binary ||
| SAME_OCCUPATIONGROUP | If the contestant and the Bachelorette have an occupation in the same categorical grouping | Binary ||
| TOP_THREE | If the contestant was one of the last three left in the competition for their season | Binary ||
| WINNER | If the contestant was the winner chosen by the Bachelorette for their season | Binary | 1 if the contestant had a 'W' in any of their "ELIMINATION-#" columns |
| PAST_POS_# | Calculated from ##.#-Positive; Running average of the past tweets with positive sentiment | (4-12); Numeric | “Past” for Week 3 == (Week 1 + Week 2) / 2 ; “Past” for Week 4 == (“Past” for Week 3 + Week 3) / 2 ; “Past” for Week 5 == (“Past” for Week 4 + Week 4) / 2 ; ... |
| PAST_NEG_# | Calculated from ##.#-Negative; Running average of the past tweets with negative sentiment | (4-12) ||
| PAST_NEU_# | Calculated from ##.#-Neutral; Running average of the past tweets with neutral sentiment | (4-12) ||
| PAST_TOT_# | Calculated from ##.#-Total; Running average of the total past tweets | (4-12) ||
| PAST_WIN_# | Calculated from ##.#-win; Running average of the past tweets that mention 'win' | (4-12) ||
| PAST_CHOOSE_# | Calculated from ##.#-choose; Running average of the past tweets that mention 'choose' | (4-12) ||
| PERC_POS_# | The percentage of total tweets for each contestant for each week that were positive | (1-10); Decimal | #.#-Positive / #.#-Total |
| PERC_NEG_# | The percentage of total tweets for each contestant for each week that were negative | (1-10); Decimal | #.#-Negative / #.#-Total |
| PERC_NEU_# | The percentage of total tweets for each contestant for each week that were neutral | (1-10); Decimal | #.#-Neutral / #.#-Total |
| PERC_WIN_# | The percentage of total tweets for each contestant for each week that contained the word 'win' | (1-10); Decimal | #.#-win / #.#-Total |
| PERC_CHOOSE_# | The percentage of total tweets for each contestant for each week that contained the word 'choose' | (1-10); Decimal | #.#-choose / #.#-Total |