Trained on previous 6 seasons to predict the winner of a new season
Sequential prediction based on the information available at the time

Ex. To predict the winner of the new season after week one, we train the model on week one data from all previous seasons. 

***
In the Random Forest Models,improvement was seen from Random Baseline to Demographic & Show Information. Not much improvement was seen after adding Twitter Data.
A Naive Bayes model produced similar results, with no notable improvement from the Demographic & Show information model.
***

# Baseline: Random
These results were obtained by creating a system that randomly chose a contestant each week over the course of a season.

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Baseline%20-%20Winner.png]]  
 

### Predicting the Top Three Contestants
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Baseline%20-%20Top%203.png]]


***

# Using Random Forest Classification

*** 

## Demographic/Show Information Only

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Demographic%20and%20Show%20Data%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Demographic%20and%20Show%20Data%20-%20Top%20Three.png]]

***

## Demographic/Show Information & Raw Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Raw%20Sentiment%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Raw%20Sentiment%20-%20Top%20Three.png]]

***

## Demographic/Show Information & Weighted Raw Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Weighted%20Sentiment%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Weighted%20Sentiment%20-%20Top%20Three.png]]

***

## Demographic/Show Information & Raw Past/Current Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20PastCurrent%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20PastCurrent%20-%20Top%20Three.png]]

***

## Demographic/Show Information & Weighted Raw Past/Current Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Weighted%20PastCurrent%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Weighted%20PastCurrent%20-%20Top%20Three.png]]

***

## Demographic/Show Information & Normalized Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Normalized%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Random%20Forest%20-%20Normalized%20-%20Top%20Three.png]]

***
# Using Naive Bayes Classification
***
## Demographic/Show Information Only

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Demographic%20and%20Show%20Data%20-%20Winner.png]]


### Predicting the Top Three

***

## Demographic/Show Information & Raw Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Raw%20Sentiment%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Raw%20Sentiment%20-%20Top%20Three.png]]

***
## Demographic/Show Information & Weighted Raw Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Weighted%20Sentiment%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Weighted%20Sentiment%20-%20Top%20Three.png]]

***

## Demographic/Show Information & Raw Past/Current Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20PastCurrent%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20PastCurrent%20-%20Top%20Three.png]]

***

## Demographic/Show Information & Weighted Raw Past/Current Twitter Data

### Predicting the Winner
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Weighted%20PastCurrent%20-%20Winner.png]]

### Predicting the Top Three
[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Weighted%20PastCurrent%20-%20Top%20Three.png]]

***

## Demographic/Show Information & Normalized Twitter Data

### Predicting the Winner

[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Normalized%20-%20Winner.png]]

### Predicting the Top Three

[[https://github.com/julesjulesjules/SI699_Bachelorette/blob/master/wiki_images/Naive%20Bayes%20-%20Normalized%20-%20Top%20Three.png]]

***
