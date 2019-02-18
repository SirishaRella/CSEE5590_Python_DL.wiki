### Objective:
The goal is to develop a model with Iris Dataset using NaiveBaye's, SVM Linear and SVM RBF Machine Learning algorithms.

### Preprocessing Of Dataset:
The model doesn't understand strings in the dataset. So using Label Encoding we have encoded the target/dependent vectors to integers in the data set.
![](https://github.com/SirishaRella/CSEE5590_Python_DL/blob/master/ICP's/ICP-4/Documentation/preprocessing.PNG)

### KFold Cross Validation:
We have used Kfold Cross-Validation for splitting the train and test datasets to avoid underfitting and overfitting of models. 

### Naive Bayes:
Naive Bayes algorithm calculates the probability of each feature and multiple all the features with the corresponding target probability.
![](https://github.com/SirishaRella/CSEE5590_Python_DL/blob/master/ICP's/ICP-4/Documentation/NaiveBayes.PNG)

### SVM Linear:
![](https://github.com/SirishaRella/CSEE5590_Python_DL/blob/master/ICP's/ICP-4/Documentation/SVM.PNG)

### SVM RBF:
![](https://github.com/SirishaRella/CSEE5590_Python_DL/blob/master/ICP's/ICP-4/Documentation/RBF.PNG)

### Comparison:
By comparing the below picture we can say SVM Linear is performing better than Naive Bayes theorem. Naive Bayes comes under generative models when it comes for classification. On the other hand, SVM is based on the discriminant function. According to my research, SVMs are more likely to perform better as they can handle nonlinearities in the data. Naive Bayes performs better when the features are of independent of each which often doesn't happen in reality. That's the reason SVM is performing better on Iris dataset than Naive Bayes 

![](https://github.com/SirishaRella/CSEE5590_Python_DL/blob/master/ICP's/ICP-4/Documentation/comparsion.png)

### Conclusion:
SVM is performing better than Naive Bayes Algorithm.

### References:
* https://machinelearningmastery.com/k-fold-cross-validation/
* https://www.python-course.eu/naive_bayes_classifier_scikit.php
