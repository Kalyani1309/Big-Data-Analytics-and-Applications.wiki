## Description: 
ICP-1 is about Data Visualization of the Breast Cancer Dataset. It could be visualization tasks, class distribution in the data, or anything that provides more information about the data. We can perform analysis tasks that give insight into data. 

## Objective: 
Our aim is to perform data visualization tasks to understand the data, extract important features, analysis of visualizations that will provide us significant conclusions.

## Video link: [ICP-1 Video](https://youtu.be/PwKX3IHs2Kk)

## Explanation:

* First Import the dataset in the Google Collab by mounting the data from Google Drive

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/1.JPG)

* Get the dimensions of the dataset

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/2.JPG)

* Remove unnecessary columns from the dataset like Id, Unnamed: 32

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/3.JPG)

* Change Target column to a numeric type

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/4.JPG)

* **Visualization 1:** Class Distribution of M and B Values (M = malignant, B = benign)

We see that Malignant records are 37.26% and Benign records are 62.74% in the entire dataset. This shows us how the data is distributed between these 2 target values.

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/5.JPG)

![Class Distribution](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/Seaborn%20Diagnosis%20Countplot.JPG)

* **Visualization 2:** Correlation Matrix for mean, se, and worst features.

Correlation provides the relation between the columns of the dataset. 1 being the highest and 0 being the lowest.

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/6.JPG)

1. Correlation matrix for mean feature group

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/Correlation%20Matrix%20for%20Mean%20features.JPG)

2. Correlation matrix for se feature group

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/Correlation%20Matrix%20for%20SE%20features.JPG)

3. Correlation matrix for worst feature group

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/Correlation%20Matrix%20for%20Worst%20features.JPG)


* **Visualization 3:** Univariate Distribution of features

The following plots show the distribution of 2 Target values with the column value. The data may be right, left, or medium skewed. This shows the density of values and their relation with the classifier.

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/7.JPG)

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/Univariate%20Distribution%20of%20Data%201.JPG)


![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/Univariate%20Distribution%20of%20Data%202.JPG)


![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP1/Screenshots/Univariate%20Distribution%20of%20Data%203.JPG)


## Conclusion
* ### Lessons learned: 
1. I learnt how to use Google Collab, mount Google Drive, and import datasets using the code.
2. I also learned to visualize data using various plots like countplot, distplot, etc.

* ### Challenges faced:
1. I faced an issue because of the Target column being object type. I mapped that column values to 0 and 1 and it solved the issue.
2. I don't have the expertise in the medical field so I am not able to understand different columns in the dataset and their significance with the diagnosis. 

