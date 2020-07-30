## INTRODUCTION: 
Main moto of this project is to implement Deep Learning and machine learning algorithms learnt in Python and Deep Learning class so far. Different algorithms used to in this project are CNN, LSTM, PCA, Text classification, Text generation and other Machine learning algorithms.

***

## OBJECTIVE:
To implement different algorithms and models learnt in Python Deep Learning so far. And to apply different Machine Learning algorithms for obtaining efficient results.

***

## METHODS:
* CNN model: Convolutional neural network is a class of deep neural networks, most generally applied for evaluating visual imagery.
* LSTM model: LSTM model is a type of recurrent neural network that attains state-of-the-art fallouts on challenging prediction issues.
* Image classification.
* Text classification with CNN.
* Text generation with CNN.
* Auto-encoder with CNN.
* PCA.


***

## WORK FLOW:

### Question 1: Implement text classification on the review’s sentiment dataset using CNN model.
* Import all the necessary libraries.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%201/1%20lib%20import.PNG)

* Read train and test files.
* Print the content in train and test files.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%201/2%20read%20file.PNG)

* Drop multiple columns in pandas dataframe.
* Specify maximum number of features needed to be considered.
* Initialize tokenizer for train data, where it obtains top maximum number of features and filters remaining.
* Repeat the same procedure of test data.
* Specify label encoder.
* Fit the model.
* Split the data to train and test and print the content.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%201/3%20encode.PNG)

**a. Include Embedding layer in the design of your models and report if that leads to a better performance.**
* Import embedding from keras layers.
* Add embedding hidden layer.
* Fit the data and compile the model.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%201/4%20embedding.PNG)

**b. Plot loss of the model and report if you see any overfitting problem**
* Calculate accuracy and print accuracy value.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%201/5%20accuracy.PNG)

* Plot loss and accuracy.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%201/6%20plots%20code.PNG)

* PLOTS:

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%201/7%20plots%20output.PNG)

* **Inference:** From above procedure, we can draw that loss has increased and hence it is a overfitting model.

**c. What techniques you can apply to fix overfitting model.**
* Adding hidden embedding layers and learning rate reduced this overfitting problem.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%201/8%20embedding.PNG)

### Question 2:

**Implement text classification on the 20news_group datasetusing LSTM model**

**a. Include Embedding layer in the design of your models and report if that leads to a better performance**

* Import the necessary libraries.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%202/1.import.PNG)

* Then downloaded the 20 newgroups dataset and then load that into dataframe.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%202/2.PNG)

* Apply the tokenizer to the dataset.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%202/3.tokenization.PNG)

* Apply labelencoder to convert categorical data into numeric features.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%202/4.labelencoder.PNG)

* Intialize the LSTM model and add the embedding layer.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%202/5.model.PNG)

* Plot the history object and predict the loss and accuracy.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%202/5.history.PNG)

**b. Plot loss of the model and report if you see any overfitting problem**

* Plot the loss and accuracy

### Question 3:

**a.Report your classification result with and without doing scaling**

* Install scikit-image and opencv-python.
* Import all the necessary libraries.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/1%20lib%20import.PNG)

* Now read train and the test files.
* From labels.txt, add the label names to the column.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/2%20labels.PNG)

* Print the content in 'common name' column to check.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/3%20label%20common%20name.PNG)

* Now Print the images with the different labels.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/4%20image.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/5%20image%20output.PNG)

* Import tqdm and then append all the foldernames to read the image data and store in array.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/6%20combine%20data.PNG)

* Using hot encoder, convert categorical columns  to numerical columns.
* Intialise the sequential model.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/7%20add%20model.PNG)

* Complie the model and get the summary.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/8%20compile.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/9%20compile%20output.PNG)

* Plot the history object and predict the accuracy and loss.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/10%20fit.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/11%20accuracy.PNG)

* Now plot the loss and accuracy.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/12%20plot%20code.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/13%20plots.PNG)

* Fit it to the standard scaler and then intialize the model.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/14%20scaling.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/15%20compile%20model.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/16%20compile%20output.PNG)

* plot the history object and predict the loss and accuracy.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/17%20fit.PNG)

* Plot the loss and accuracy.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/18%20plots%20code.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/19%20plots.PNG)

**b.Save the model and then predict on one of the test data. Report the prediction and check if it has been predicted correctly or not**

* Now save the model and print the actual and predicted values for images.)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%203/20%20predictions.PNG)

### Question 4: The  purpose  of  this  question  is  to  learn  about  text  generation.  Use New  York  Times Comments and Headlinesto train a text generation language model which can be used to generate News Headlines.
* Import all the necessary libraries.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%204/1%20lib%20import.PNG)

* Read the files.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%204/2%20read%20files.PNG)

* Obtain train and test data.
* Normalize the text data.
* Print ten headlines.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%204/3%20text%20headline.PNG)

* Initialize tokenizer.
* Input sequences will be created using the list of tokens.
* Obtain sequence of tokens and print ten of them.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%204/4%20tokenization.PNG)

* Will be creating predictors and labels.
* Padding the sequences and obtaining the predictors and targets.
* Create a model with input sequence length as one less than maximum sequence length.
* Initialize LSTM model.
* As we have multiple classes initialize softmax activation layer.
* Then obtain model summary.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%204/5%20create%20model.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%204/6%20model%20summary.PNG)

* Now fit the model on training data.
* Return the history object which hold the values of loss and accuracy metrics values.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%204/7%20fit%20model.PNG)

* Create a model and train the model which can generate sequence of next words.
* Consider this model and predict the token list.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%204/8%20generate%20text.PNG)

### Question 5:

**Apply  Autoencoder  on  theCifar_10datasetand  then  pass  the  result  of  Autoencoder  to CNN or LSTM or three layers model to classify data**

* First import all the necessary libraries.
* Normalise train and test data and then reshape.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/1%201%20import%20and%20train%20test.PNG)

* Intialize the CNN with autoencoder.
* Add the encoding layer with padding same.
* Also add the decoding layer with activation sigmoid.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/1%202%20encode%20decode.PNG)

* Now compile the autoencoder and print the summary.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/1%203%20auto%20encoder.PNG)

* Plot the history object and then predict the loss and accuracy.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/1%204%20history.PNG)

**a) Repeat the same thing with PCA (apply PCA on the dataset and then pass the result to CNN or LSTM or three layers model)**

* Import the necessary libraries.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/2%201%20lib%20import.PNG)

* Read the train and the test data.
* Reshape the train and the test data into two dimensional to fit into PCA.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/2%202%20train%20test%20shape.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/2%203%20flat%20shape.PNG)

* Now import PCA and then fit x_train_flat and x_test_flat into PCA

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/2%204%20PCA%20fit.PNG)

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/2%205%20PCA%20resshape.PNG)

* Intialize the sequential model with the Convolutinal layers.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/2%206%20sequentail%20model.PNG)

* Compile the model
* Plot the history object and then predict the loss and accuracy.

![](https://github.com/PallaviArikatla/Python_Exam_2/blob/master/Documentation/Question%205/2%207%20accuracy.PNG)

**b.Compare the result of both approach**

Using CNN with autoencoder the loss percentage is less and accuracy is more and with PCA the loss percentage is increased.

## DATASETS:

https://drive.google.com/drive/folders/15fBFVfb5RSLEN1kqy4e8j9WiHx99Uyqx?usp=sharing

***

## PARAMETERS:
Target columns supposed in each question are our considered parameters.

**Question 1**: 
* Column ‘Phrase’ is considered parameter.
* Loss and Accuracy is also considered as a model parameter.

**Question 2**: 
* Loss and Accuracy is also considered as a model parameter.

**Question 3**: 
* Column ‘Label’ is considered parameter.
* Loss and Accuracy is also considered as a model parameter.

**Question 4**: 
* ‘Headlines’ is our considered parameter.

**Question 5**: 
* Loss and Accuracy is also considered as a model parameter.


***

## EVALUATION AND DISCUSSION:
**Question 1: **
i.	Applied CNN algorithm and text image classification for implementation.
ii.	Obtained accuracy for this model is 64.68%.
iii.	After evaluating the model, we can infer that it has an overfitting problem. To resolve this issue, add hidden embedded layers with which metrics value got raised. Final accuracy obtained is 86.37%.

**Question 2:**
i.	Applied Text classification using LSTM model for implementation.
ii.	Include embedding layers.
iii.	Model is overfitted and loss has been increased.

**Question 3:**
i.	Applied image classification with CNN algorithm.
ii.	With scaling loss increased and accuracy decreased.
iii.	Without scaling loss decreased and accuracy increased.

**Question 4:**
i.	Applied LSTM model and Text generation for implementation.
ii.	Used tokenizer to generate input text data sequence.
iii.	Initialized softmax activation layer as we have multiclass function.

**Question 5:**
i.	Applied CNN algorithm and Auto-encoder in the implementation part.
ii.	Applied Principal Component Analysis.
iii.	Using Auto-Encoder loss decreased and accuracy increased, meanwhile using PCA made difference in metrics values, loss has increased comparatively.


***

## CONCLUSION: 
This project helped us in learning and implementing Deep Learning and machine learning concepts. Implemented and analyzed CNN, LSTM, Text classification, Text generation and other ML algorithms.

***

**Video reference:** https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c02dc38a-13bb-40e8-a850-ac08003f9927