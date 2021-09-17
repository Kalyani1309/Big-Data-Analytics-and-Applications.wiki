# Contents
* [Introduction](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP4#introduction)
* [Deep Learning](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP4#deep-learning)
* [Video](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP4#video-link-icp-4-video)
* [Conclusion](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP4#conclusion)

# Introduction

**Use the same data that we obtained by in source code in ICP3**

```python
Data = pd.read_csv('https://raw.githubusercontent.com/dD2405/Twitter_Sentiment_Analysis/master/train.csv') 
```

**and perform the sentiment analysis task on this data using one of the  Deep Learning Classifier (Keras Sequantial model) for text**


**ICP Requirements:**

1)	Data cleaning and preprocessing (at minimum have the following:  Removing unnecessary columns or data, Removing Twitter Handles( @user ), Removing punctuation, numbers, special characters, removing stop words, Tokenization, and Stemming, TFIDF vectors, POS tagging, checking for missing values , train/test split of data). 
2)	Deep Learning Model building, adding right combination of layers,  and successfully executing the model to make prediction. 
3)	Code quality, Wiki Report quality, video explanation 

# Deep Learning

[Source Code](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Source%20Code/ICP4_DL.ipynb)

## 1. Data cleaning and preprocessing

* First we import all the required libraries and visualize the data in the dataset

![1](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/1.JPG)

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

* Finally, we remove unnecessary column tweet from the dataset, get counts of each label, change all the tweets to lowercase etc.

![10](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/10.JPG)

* Here, we encode the data as sequence of integers using Tokenization

![11](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/11.JPG)

* Texts_to_sequences() function transforms each text in texts to a sequence of integers

![12](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/12.JPG)

* Pad the sequences to make the tweets of same dimension

![13](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/13.JPG)

## Build the deep learning model

* Encode categorical integer features using a one-hot encoding using LabelEncoder() and split the data using train_test_split() function

![14](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/14.JPG)

* We create a Sequential model with Embedding layer and using LSTM (Long Short-Term Memory) layer and finally output layer with 2 as size because we only have two classifiers

![15](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/15.JPG)

* Below is the model summary which shows the total params count

![16](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/16.JPG)

* Finally we fit the model and capture the progress in history variable

![17](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/17.JPG)

* We received a accuracy up to **95.19%** which is quite good compared to a simple machine learning model

![18](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/18.JPG)

* Plot for accuracy in training and testing dataset

![19](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/19.JPG)

* Plot for loss in training and testing dataset

![20](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP4/Screenshots/20.JPG)

# Video link: [ICP-4 Video](https://youtu.be/IkR-BWp1xUI)

# Conclusion
* Lessons learnt:
1. We learnt Word embedding, tokenization, label encoding to process word data using deep learning
2. These Deep learning techniques definitely achieve better accuracy than simple NLP techniques

* Challenges faced:
1. The right choice of Neural Network technique was a challenge, but I finally chose LSTM between RNN, CNN etc.
2. Tuning parameters need a little thought to be chosen.
