
**Week 1 Predictions**  

| Winner Accuracy|Random Forest|Naive Bayes|
|----------|-------------|------|
| Random Baseline |  0.93 | - |
| Demographic Baseline |0.96|0.96|
| Raw Twitter |0.96|0.86|
| Weighted |0.96| 0.86|
| Normalized |0.96|0.93|
|Past/Current Twitter|0.96|0.86|

**Week 5 Predictions**  

| Winner Accuracy|Random Forest|Naive Bayes|
|----------|-------------|------|
| Random Baseline |  1 | - |
| Demographic Baseline |0.92|0.83|
| Raw Twitter |0.92|0.83|
| Weighted |0.92| 0.83|
| Normalized |0.92|0.83|
|Past/Current Twitter|0.92|0.83|

**Week 1 Predictions**  

| Top Three Accuracy|Random Forest|Naive Bayes|
|----------|-------------|------|
| Random Baseline |  0 | - |
| Demographic Baseline |0.89|0.82|
| Raw Twitter |0.89|0.82|
| Weighted |0.89| 0.82|
| Normalized |0.93|0.79|
|Past/Current Twitter|0.89|0.82|

**Week 5 Predictions **  

| Top Three Accuracy|Random Forest|Naive Bayes|
|----------|-------------|------|
| Random Baseline |  0.67 | - |
| Demographic Baseline |0.75|0.67|
| Raw Twitter |0.67|0.42|
| Weighted |0.75| 0.42|
| Normalized |0.67|0.33|
|Past/Current Twitter|0.92|0.42|

***
Prediction of the top 3 contestants is slightly better at week 1 than at week 5. Accuracy is inflated due to the high number of negatives predicted correctly (i.e.- 22 correctly predicted not in the top three)
***

## How Many Winners Each Model Combination Chose, Each Week

|Weights|Choice|Sentiment|TweetForm|Model|Week1|Week2|Week3|Week4|Week5|Week6|Week7|Week8|Week9|Week10|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
NoWeights| Top3| NoSentiment| FullTweets| RandomForest|0|1.0|2.0|1.0|2.0|3.0|3.0|3.0|3.0|2.0
NoWeights| Top3| YesSentiment| FullTweets| RandomForest|0|0.0|0.0|2.0|2.0|3.0|3.0|4.0|3.0|2.0
WeeklyWeights| Top3| YesSentiment| FullTweets| RandomForest|0|0.0|0.0|2.0|3.0|3.0|3.0|4.0|3.0|2.0
NoWeights| Top3| YesSentiment| NormalizedTweets| RandomForest|0|1.0|2.0|1.0|2.0|3.0|3.0|3.0|3.0|2.0
NoWeights| Top3| YesSentiment| PastCurrentTweets| RandomForest|0|0.0|0.0|2.0|2.0|0.0|3.0|4.0|3.0|2.0
NoWeights| Winner| NoSentiment| FullTweets| RandomForest|0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|0.0
NoWeights| Winner| YesSentiment| FullTweets| RandomForest|0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|1.0
WeeklyWeights| Winner| YesSentiment| FullTweets| RandomForest|0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|2.0
NoWeights| Winner| YesSentiment| NormalizedTweets| RandomForest|0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|0.0
NoWeights| Winner| YesSentiment| PastCurrentTweets| RandomForest|0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|0.0|0.0
NoWeights| Top3| NoSentiment| FullTweets| NaiveBayes|4|3.0|3.0|3.0|3.0|3.0|4.0|3.0|3.0|2.0
NoWeights| Top3| YesSentiment| FullTweets| NaiveBayes|4|3.0|2.0|11.0|6.0|4.0|4.0|3.0|3.0|2.0
WeeklyWeights| Top3| YesSentiment| FullTweets| NaiveBayes|4|3.0|2.0|11.0|6.0|4.0|4.0|3.0|3.0|2.0
NoWeights| Top3| YesSentiment| NormalizedTweets| NaiveBayes|4|3.0|3.0|3.0|3.0|3.0|4.0|3.0|3.0|2.0
NoWeights| Top3| YesSentiment| PastCurrentTweets| NaiveBayes|4|3.0|2.0|14.0|4.0|3.0|4.0|3.0|3.0|2.0
NoWeights| Winner| NoSentiment| FullTweets| NaiveBayes]|2|1.0|1.0|1.0|1.0|0.0|0.0|0.0|0.0|0.0
NoWeights| Winner| YesSentiment| FullTweets| NaiveBayes]|3|2.0|2.0|2.0|1.0|0.0|0.0|0.0|0.0|0.0
WeeklyWeights| Winner| YesSentiment| FullTweets| NaiveBayes|3|2.0|2.0|2.0|1.0|0.0|0.0|0.0|0.0|0.0
NoWeights| Winner| YesSentiment| NormalizedTweets| NaiveBayes|2|1.0|1.0|1.0|1.0|0.0|0.0|0.0|0.0|0.0
NoWeights| Winner| YesSentiment| PastCurrentTweets| NaiveBayes|3|2.0|2.0|3.0|1.0|0.0|0.0|0.0|0.0|0.0
