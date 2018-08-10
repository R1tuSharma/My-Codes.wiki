Dear Team,

The below are the key take out points for the questions. 

Also find attached the pdf file which contains basic information about Big Data. I had converted one online Big Data Course into this pdf format which 
contains mostly the screenshots of the contents. Please use this file for your reference.
 
Q.             What is Big Data?
Ans.        -      Big Data is a collection of large datasets that cannot be processed using traditional computing techniques. Big Data is not merely a data, rather 
                         it has become a complete subject, which involves various tools, techniques and frameworks. 
-	There are many other definitions of Big Data mentioned in the attached pdf file(Just For Your Reference).
-	The Five V’s of Big Data are Volume, Velocity, Variety, Veracity and Value. Please refer the attached pdf file for the brief about the same.

Q.             Difference between Data Analytics and Big Data Analytics
Ans.         -      Data analytics is generally more focused than Big Data because instead of gathering huge piles of unstructured data, data analysts have a specific 
                          goal in mind and sort through relevant data to look for ways to gain support. On the other hand, Big Data is a collection of a huge volume of data 
                          (mostly unstructured) that requires a lot of filtering out to derive useful insights from it.
-	 Big Data employs complex technological tools like parallel computing and other automation tools to handle the Big Data. Data analytics use predictive 
 and statistical modeling with relatively simple tools.

Q.             How Big Data Analytics is currently being used(Use Cases/Applications examples only) in Retail Industry?
Ans.         The below are the use cases, which are currently in production in Retail Industry. Since each and every example can’t be explained here in detail, I am
                  just providing examples only. You can find the brief for few of the below examples in the attached pdf file.
(1)	Customer Behavior Analytics for Retail
(2)	Personalizing the In-Store Experience
(3)	Increasing conversion rates through predictive analytics and targeted – Building 360-degree view of customer
(4)	Customer Journey Analytics
(5)	Operational Analytics and Supply Chain Analysis

Please let me know in case you need any clarifications for the same.

Thanks & Regards,

Sagar Medhekar
_____________________________________________
From: Aditi Jawake 
Sent: 23 July 2018 15:29
To: Ritu Sharma <Ritu.Sharma@ril.com>; Bhushan Lahamage <Bhushan.Lahamage@ril.com>; Isa Sayed <Isa.Sayed@ril.com>; Pooja Wakchaure <Pooja.Wakchaure@ril.com>; Sneha Thakkar <Sneha.Thakkar@ril.com>; Ashish Yelkar <Ashish.Yelkar@ril.com>; Hanumant Naiknaware <Hanumant.Naiknaware@ril.com>; Samadhan Gaikwad <Samadhan.Gaikwad@ril.com>; Sagar Medhekar <Sagar.Medhekar@ril.com>; Pallavi Gurjar <Pallavi.Gurjar@ril.com>
Subject: RE: Conclusions from Q&A session regarding overfitting


Dear Team,

The content of the Q&A discussion was too much to put in a mail so the summarized content is here and the detailed contain is in the attached file. 
 << File: Q&A.docx >>  
Below is the summary of knowledge gained out of our discussion.

Q.	What is Overfitting?
Ans.	Overfitting refers to a situation where the model fits too well on training data but fails to perform the same on unseen data.

Q.	How to detect overfitting?
Ans.	One can split the initial dataset into separate training and test subsets.
	If the model does much better on the training set than on the test set, then we’re likely overfitting.
	
Another way could be to start with a very simple model to serve as a benchmark. Then, one can try for more complex models, this would serve as a reference point 
to see if the additional complexity is worth it. And if two models have comparable performance, then one should usually pick the simpler one.

Q.	Are there any ways to prevent it? If yes, then how?
Ans.	Fortunately, there are several solutions for overfitting but one has to know which of the solution will prove best for their problem.

	Few of the popular solutions for overfitting are as below:
1.	Cross-validation
2.	Train with more data
3.	Remove features
4.	Early stopping
5.	Regularization
6.	Ensembling methods

Please let me know in case of missing out at any point, or put up of incorrect information.
 

_____________________________________________
From: Ashish Yelkar 
Sent: Thursday, July 12, 2018 1:58 PM
To: Pallavi Gurjar; Samadhan Gaikwad; Sagar Medhekar; Bhushan Lahamage; Sneha Thakkar; Pooja Wakchaure; Isa Sayed; Ritu Sharma; Aditi Jawake; Hanumant Naiknaware
Subject: RE: Q&A at team meeting 


Dear Team,

As per discussion, following is the key take out points for the questions. 

The question is,
a.	What is Discriminant Analysis? 
	It is a method used in statistics and machine learning to find a linear combination of features that separates two or more classes of objects.
b.	Difference between Logistic Regression and Discriminant Analysis.
	Discriminant Analysis requires multivariate normality assumptions for explanatory variables whereas Logistic Regression works with many distributions.
	To use Discriminant Analysis, it is require to have roughly equal group sizes which is not the case in Logistics Regression.
	Discriminant Analysis is sensitive to outliers but Logistic Regression is not so sensitive to outliers.
	Logistics Regression is based on maximum likelihood estimation whereas Discriminant Analysis is based on least square estimation.
	LDA requires equality of covariance which is not the case in Logistic Regression.     
	Discriminant Analysis is strong if all its requirements are met. Logistic Regression is usually preferred because of more robustness.

Please do let me know in case I missed any point.

Regards,
Ashish.




_____________________________________________
From: Ritu Sharma 
Sent: 06 July 2018 12:01
To: Ashish Yelkar <Ashish.Yelkar@ril.com>; Hanumant Naiknaware <Hanumant.Naiknaware@ril.com>; Pallavi Gurjar <Pallavi.Gurjar@ril.com>; Samadhan Gaikwad <Samadhan.Gaikwad@ril.com>; Sagar Medhekar <Sagar.Medhekar@ril.com>; Bhushan Lahamage <Bhushan.Lahamage@ril.com>; Sneha Thakkar <Sneha.Thakkar@ril.com>; Aditi Jawake <Aditi.Jawake@ril.com>; Pooja Wakchaure <Pooja.Wakchaure@ril.com>; Isa Sayed <Isa.Sayed@ril.com>
Subject: RE: Q&A at team meeting 


Dear Team , 

Here are the key points of our discussion on the following question :

 Is there any approach to handle class Imbalance dataset ?

	As  accuracy can be misleading in imbalanced datasets therefore the following alternate metrics can be used for evaluating the performance of classifiers on imbalanced datasets .
	Balanced Accuracy 
                                                                 << OLE Object: Picture (Device Independent Bitmap) >> 
	ROC Curves
                                                                      ROC curves provide a visual method for determining the effectiveness of a classifier as it is both independent of the selected threshold and prior probabilities, as well as offering a single number to compare classifiers.
	Although, there is no best method to deal with imbalanced data but re-sampling can tackle such data by balancing the proportion of class labels .Below are some of the methods that we discussed:

	Under-sampling the majority class(suffered from the loss of potentially useful information)
•	Over sampling the majority class (suffers from the problem of overfitting) 
•	Random Over sampling
•	Better alternative to random oversampling in order to overcome problem of overfitting can be - synthetic minority over-sampling technique [SMOTE](can introduce additional noise) .
•	To improve the performance of SMOTE a modified method MSMOTE is used.
	Clustering the abundant class -The abundant class is clustered in r groups, with r being the number of cases in r. For each group, only the medoid (centre of cluster) is kept. The model is then trained with the rare class and the medoids only.
	Combining over and under sampling.
	Create ensemble balanced data sets  -Ensemble methods aim to leverage the power of multiple base learners (learned on different subsets of the training data) to improve on the performance over traditional  algorithms which can be bagging based or boosting based. One easy best practice is building n models that use all the samples of the rare class and n-differing samples of the abundant class.( Ensemble models also tend to generalize better, which makes this approach easy to handle.)
	Cost sensitive learning - That is penalizing wrong classification of the rare class more than wrong classifications of the abundant class . Thus, instead of trying to optimize the accuracy, the problem is then to minimize the total misclassification cost.

Feel free to give your suggestions and improve the solution .Let me know in case any clarification is needed .

Thanks & Regards 
Ritu Sharma
 





_____________________________________________
From: Hanumant Naiknaware 
Sent: Wednesday, June 27, 2018 11:43 AM
To: Pallavi Gurjar; Samadhan Gaikwad; Sagar Medhekar; Ashish Yelkar; Bhushan Lahamage; Sneha Thakkar; Aditi Jawake; Pooja Wakchaure; Isa Sayed; Ritu Sharma
Subject: RE: Q&A at team meeting 


Dear Team,
As per Q&A session discussion following are conclusions

This is a very big topic that is at the center of a big discussion. The short answer is it depends. In practice some form of cross-validation is typically applied. However, there are ways to make an informed pre-selection.

1.	If you have large number of training points(no.of rows) use Decision Tree Else use Logistic  Regression
2.	 How many features do you have(dimensionality of data)? Maximum likelihood methods often do not do very well with a very high number of features. In such case use Decision Tree
3.	How important is to be able to interpret the results of the model in each step(interpretability)? For interpretability use Logistic  Regression
4.	If data is linearly separable use Logistic  Regression
5.	Do you expect to have outliers(Is outliers important in data) ? Then use Decision Tree
6.	If data follows Bernoulli distribution  such case use Logistic  Regression
7.	Perform parametric test or non-parametric test and check if data is parametric use Logistic  Regression, For non-parametric data use Decision Tree
8.	To avoid overfitting use  Logistic  Regression over  Decision Tree
9.	Logistic  Regression much faster than Decision Tree
10.	 For Visualization Decision Tree better than Logistic  Regression

Please let me know in case I forgot to add any point.

Regards,
Hanumant





_____________________________________________
From: Ashish Yelkar 
Sent: Thursday, June 28, 2018 7:47 PM
To: Ritu Sharma; Hanumant Naiknaware; Pallavi Gurjar; Samadhan Gaikwad; Sagar Medhekar; Bhushan Lahamage; Sneha Thakkar; Aditi Jawake; Pooja Wakchaure; Isa Sayed
Subject: RE: Q&A at team meeting 


Dear Team,

The question is,
a.	What is Discriminant Analysis? 
b.	Difference between Logistic regression and Discriminant Analysis.

Let me know in case you need more clarity.

Regards,
Ashish.






_____________________________________________
From: Ritu Sharma 
Sent: 22 June 2018 15:57
To: Hanumant Naiknaware <Hanumant.Naiknaware@ril.com>; Pallavi Gurjar <Pallavi.Gurjar@ril.com>; Samadhan Gaikwad <Samadhan.Gaikwad@ril.com>; Sagar Medhekar <Sagar.Medhekar@ril.com>; Ashish Yelkar <Ashish.Yelkar@ril.com>; Bhushan Lahamage <Bhushan.Lahamage@ril.com>; Sneha Thakkar <Sneha.Thakkar@ril.com>; Aditi Jawake <Aditi.Jawake@ril.com>; Pooja Wakchaure <Pooja.Wakchaure@ril.com>; Isa Sayed <Isa.Sayed@ril.com>
Subject: RE: Q&A at team meeting 


Dear Team,

As we saw in yesterday’s  Fraud Address Detection KSS by Isa ,that the number of genuine cases were 99.88 % whereas fraud cases were only 0.12% . so ,with this Imbalance in class you are  likely to get high overall accuracy — but without generating any good insights. The overall accuracy might be high, but for the minority class, you will have low recall.

So the question is :

Is there any approach to handle such class Imbalance ?

Regards
Ritu


_____________________________________________
From: Hanumant Naiknaware 
Sent: Friday, June 15, 2018 1:36 PM
To: Pallavi Gurjar; Samadhan Gaikwad; Sagar Medhekar; Ashish Yelkar; Bhushan Lahamage; Sneha Thakkar; Aditi Jawake; Pooja Wakchaure; Isa Sayed; Ritu Sharma
Subject: RE: Q&A at team meeting 


Dear Team,

As per discussion sharing my question-
 
Suppose we have a classification data set( with say binary response)  and we want to build classification model on it.
Based on basic analysis  how could we decide which model to use between Logistic Regression and Decision Tree?


Regards,
Hanumant

-----Original Appointment-----
From: Pallavi Gurjar 
Sent: Thursday, June 14, 2018 7:23 PM
To: Samadhan Gaikwad; Sagar Medhekar; Ashish Yelkar; Bhushan Lahamage; Sneha Thakkar; Aditi Jawake; Pooja Wakchaure; Isa Sayed; Ritu Sharma; Hanumant Naiknaware
Subject: Q&A at team meeting 
When: Occurs every Thursday effective 6/21/2018 from 12:00 PM to 12:30 PM (UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi.
Where: RRA Library
Importance: High


Team,

In order to best utilize the time of our team meetings and also to enhance our knowledge on a regular basis, here is a quick idea that crossed my mind. 
On every Thursday, we will discuss about one question that any one of us can raise until Friday of a week. 

Everyone along with the person who asked the question will research and on next Thursday, will come up with his/her answer. This answer need not be a formal deck or write-up as long as he/she is able to explain verbally or through the white-board.

For eg – I asked a question on Friday i.e. 15th June and all study and come up with their answers by next Thursday i.e 21st June. So basically, each person gets atleast 3 days to prepare i.e. Monday , Tuesday & Wednesday of the next week. The condition is that the person has to share his question by 4pm Friday.

The question should be asked by every team member in rotation and I will assign a person randomly in our Thursday meeting who will get 1 day to think about his question.

It is expected that everyone participates in this activity and collectively we share and learn!

To begin with, let’s start with the birthday boy Hanumant  He will share his question by 4 pm tomorrow.

Do let me know in case of any questions.

Happy Learning!


Pallavi

