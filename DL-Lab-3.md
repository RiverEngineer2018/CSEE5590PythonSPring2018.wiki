Deep Learning Lab 3
I.	Introduction
This lab assignment has the following four parts:
•	Implement the Text classification with CNN model with new data set which is not used in class
•	Implement the Text classification with RNN model with new data set which is not used in class
•	Implement the Text classification with LSTM model with new data set which is not used in class
•	Compare results of CNN, RNN and LSTM for text classification (same data set for 3 models for comparison) and describe, which model is best for text classification based on your results

II.	Objectives
The Objectives of this lab exercise were to run CNN, RNN, LSTM models and compare the results.
III.	Approaches/Methods
In order to complete this exercise, the Python programing was broken into three programs that completes the CNN, RNN and LSTM analyses.
IV.	Workflow/Parameters
The code for the Python files is attached at the end of the report.
V.	Datasets
The datasets used for this assignment is DBpedia which contains the structured content  created from data in a Wikipedia File. The datasets contain nearly 1.7 million entities for training and over 200,000 entrieds for testing.
VI.	Evaluation and Discussion
The results for the CNN analysis is shown below:
	accuracy = 0.07, global_step = 100, loss = .04, accuracy: 72.1%
The results for the RNN analysis is shown below:
	step 100: accuracy = 0.15, global_step = 100, loss = .25, accuracy: 16.7%
The results for the LSTM analysis is shown below:
	Test accuracy : 52.6 % 

VII.	Conclusion
CNN gives a better performance for text classification. LSTM results in the second best accuracy with RNN resulting in the worse accuracy.
