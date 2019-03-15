**Team ID -**

**Team Members**
* Rella Sirisha - 30
* Sai Sree Nikitha Pateel - 26
* Mutha,Naga Venkata Satya Pranoop - 23

### Introduction

This report is about Python and Machine Learning.

### Objective

The main aim of the lab work is to create exposure to the Machine learning concepts like Regression, Clustering, Classification, Model Evaluation. Using these concepts below tasks are performed.
* Performed exploratory data analysis on the data set.
* Applied three classification algorithms Naive Baye's, SVM and KNN on the dataset.
* Applied K Means on the data set and Visualized the clusters using sea born.
* Evaluated the silhouette score for the data set.
* Read the data from the input file and Tokenized the text into words and applied the lemmatiazation on each word.Found the trigarms for the words. 
* Found the most repeated trigarms and extracted those sentences and concatenate.
* Created Multiple Regression on the data set. Evaluated the model using RSME and R2.  

### **1.a.Performing exploratory data analysis on the data set.**

**Approach**: 

* Used googleplaystore userreviews dataset.
* Found out if the data set has any missing values.
* Eliminated the NAN Values.
* Performed Label Encoding.
* Translated the text data using Count Vectorizer.

### **1.b.Applying classification algorithms Naive Bayed, SVM and KNN**
**Approach**: 

* Split the data into train and test data using the train_test_split.
* Create the object based on the required classifier.(Naive Bayes, KNN, SVM)
* Train the model and then predict the Output.
* Compare the predicted output using accuracy score.

**Workflow:**

**Exploratory Data Analysis:**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/naive_bayes_eda.JPG)

**Naive Bayes**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/naive_bayes_code.JPG)
 
**SVM**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/SVM_code.JPG)

**KNN**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/KNN.JPG)

**Output**
**Naive Bayes**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/naive_bayes.JPG)

**SVM**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/SVC_Classification.JPG)

**KNN**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/KNN.JPG)

Accuracy Score with Naive bayes is 0.55 and with KNN and SVM it is 0.67. So KNN and SVM classifiers gives the better result.

### **2.a.Performed Kmeans  and visualized the clusters using sea born.**
### **b.Evaluated the silhouette score** 

**Approach:** 

* Used heart data set.
* Pre processed the data and performed the k-means.
* The best K value is 2. 
* Evaluated the Silhouette score.

**Workflow** 

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/KMeans_code.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/kmeans-elbow.JPG)

**The best K value is 2**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/kmeans-clustering.JPG)

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/silhoutte_score.JPG)

### **3.Performing the NLP operations.**

**Approach:** 
* Read the data from the file.
* Tokenized the text into words and applied the lemmatization technique.
* Extracted the top most repeated trigrams based on the frequency.
* Found all the sentences with most repeated tri-grams and concatenated the result

**Workflow**
**Tokenization and Lemmatization:**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/tokenize_lemmatization_code.JPG)

**Trigrams and Most freq Trigrams:**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/trigram_code.JPG)

**Output**

**Tokenization**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/tokenization.JPG)

**Lemmatization**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/lemmatization.JPG)

**Trigrams**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/Trigrams.JPG)

**Frequently occurring trigrams:

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/most_freq_trigrams.JPG) 

### **4. Created Multiple Regression on the heart dataset and evaluated model using RMSE and R2**

**Workflow**
**EDA**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/regression_code.JPG)

**Regression**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/regression_code_2.JPG)

**Output**
**EDA**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/EDA.JPG)

**RSME and R^2**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/RSME.JPG)

**Regression**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_2/Output/REGRESSION.JPG)

Performance improves with the EDA.