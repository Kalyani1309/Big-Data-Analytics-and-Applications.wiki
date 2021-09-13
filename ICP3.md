# Contents
* [Introduction](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP3#introduction)
* [Natural Language Processing ( NLP )](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP3#natural-language-processing--nlp-)
1. [Data Pre-Processing](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP3/_edit#3-build-a-ml-model)
2. [Data Visualization and analysis](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP3/_edit#3-build-a-ml-model)
3. [Build a ML Model](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP3/_edit#3-build-a-ml-model)
* [Video](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP3#video-link-icp-3-video)
* [Conclusion](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP3#conclusion)

# Introduction

**Use the same data (that we obtained by in source code**

```python
Data = pd.read_csv('https://raw.githubusercontent.com/dD2405/Twitter_Sentiment_Analysis/master/train.csv')) 
```

and perform the sentiment analysis task on this data using one of the  scikit learn classifier for text.

**ICP Requirements:**

1)	Data cleaning and preprocessing (at minimum have the following:  Removing unnecessary columns or data, Removing Twitter Handles( @user ), Removing punctuation, numbers, special characters, Removing stop words, Tokenization, and Stemming, TFIDF vectors, POS tagging, checking for missing values , train/test split of data). 
2)	Data Visualization and analysis for critical steps (Word Cloud, Bar plots, etc.) 
3)	Model building and successfully executing the model to make prediction. 
4)	Code quality, Wiki Report quality, video explanation 

# Natural Language Processing ( NLP )

[Source Code](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Source%20code/ICP3_NLP.ipynb)

## 1. Data Pre-Processing

* First we import all the required libraries and visualize the data in the dataset

![1](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/1.JPG)

* Remove unnecessary columns as part of data cleaning

![2](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/2.JPG)

* I removed all the twitter handles from the data and saved the new tweets in the "Tweets" column

![3](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/3.JPG)

* Removed punctuations, numbers and special characters using str.replace() function with suitable regex

![4](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/4.JPG)

* Remove stop words from the tweets as it is useful to clean data and vectorize them

![5](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/5.JPG)

* Also, remove short words like i, u, or etc. which are mot much important and are not proper English words

![6](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/6.JPG)

* Performed Tokenization to divide text in different words for further processing

![7](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/7.JPG)

* Performed Lemmatization which gives the root word(lemma) for any word in the text

![8](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/8.JPG)

* Below is the output of PoS (Part of Speech) Tagging where each word is assigned its part of speech equivalence

![9](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/9.JPG)

## 2. Data Visualization and analysis

* First we understand the class distribution of positive (0) and negative (1) tweets in the dataset

![10](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/10.JPG)

* Class distribution of sentiment data which shows data has **92.99 % data which is a positive sentiment** and rest **7.01% negative sentiment data**

![11](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/11.JPG)

* Word Cloud for positive sentiments which shows love, happy, life, smile etc. are common words in the tweets

![12](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/12.JPG)

* Word Cloud for negative (racist) sentiments which shows trump, white, black, racist, woman etc. are common words in the tweets

![13](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/13.JPG)

* Bar plot showing top hashtags in the positive sentiment tweets

![14](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/14.JPG)

* Bar plot showing top hashtags in the negative sentiment tweets

![15](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/15.JPG)

## 3. Build a ML Model

* first  we create TF-IDF(Term Frequency-Inverse Document Frequency) features using _TfidfVectiorizer()_ function

![16](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/16.JPG)

* Secondly, split the data using _train_test_split()_ function and fit the model. Here we built a Logistic Regression model

![17](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/17.JPG)

* Evaluate the model performance using F1 score and measuring accuracy. We received a **F1 score of 0.5704** which is average and also a **good accuracy of 94.91%**

![18](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP3/Screenshots/18.JPG)


# Video link: [ICP-3 Video](https://youtu.be/U0mybvH0Sc8)

# Conclusion
* Lessons learnt:
1. The ICP makes us understand different NLP word processing techniques, data cleaning, and data analysis using plots.
2. TF-IDF vectorizer assigns each word a significance index and it's interesting to learn the mechanism.

* Challenges faced:
1. I faced a little challenge in choosing the model but for hands-on purposes I used logistic Regression for initial start.
2. It was tricky to chose between Stemming and Lemmatization but I thought Lemmatization could be the right fit.

