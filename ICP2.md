# Spark Programming

## Contents
* [Description](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP2#description)
* [Objective](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP2#objective)
* [Video](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP2#video-link-icp-2-video)
* [Explanation](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP2#explanation)
* [Conclusion](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/wiki/ICP2#conclusion)

## Description: 
ICP-2 is about Spark Integration with Google Colab and creation of a well commented Spark program and outputting the correct results and writing it to output file. 

## Objective: 
Our aim is to perform action and transformation commands to get a particular output from the data in a txt file.

Write a spark program to group the words in a given text file based on their starting letters.
Use the Text File provided with ICP ([icp2.txt](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Source%20code/icp2.txt))

Example Output:

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Screenshots/6.JPG)

ICP Requirements:

* Spark Integration with Colab (or IDE that you are using) (50 points)
* Creating a well commented Spark program and outputting the correct results and writing it to output file. (40 points) 3.Code quality, Pdf Report quality, video explanation (10 points)

## Video link: [ICP-2 Video](https://youtu.be/iB4hjerz-Fc)

## Explanation:
* Download and install findspark, java, pyspark on Google Colab

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Screenshots/1.JPG)

* Create spark session and load the data ([icp2.txt](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Source%20code/icp2.txt)) in the google colab
* Read the file and view the data

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Screenshots/2.JPG)

* Use flatMap(), map(), and reduceByKey() function to get the required output

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Screenshots/3.JPG)

* Print the final output in the spark RDD

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Screenshots/4.JPG)

* Finally download the [output.txt](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Source%20code/output.txt) file created in the output folder

![](https://github.com/Kalyani1309/Big-Data-Analytics-and-Applications/blob/main/ICP2/Screenshots/5.JPG)



## Conclusion
* ### Lessons learned: 
* Learnt about basic Spark Programming like read the data and process to create a certain output
* Learnt about the model creation from use case

* ### Challenges faced:
* flatMap(), reduceByKey(), map(), sortByKey() functions slightly differ from each other. It was interesting to learn about these.
* Formatting to output and removing the extra characters from the words , took a little bit of troubleshooting
***
