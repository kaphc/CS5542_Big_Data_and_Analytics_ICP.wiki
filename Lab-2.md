### Table of Contents:
**[1. Make captions for our dataset using the Show and Tell model.](#q1)**<br>
**[2. Make four captions for each of the Image.](#q2)**<br>
**[3. NLP Metrics](#q3)**<br>
<a name="q1"/>
## 1. Making captions for our dataset using the Show and Tell model.
### Code Flow
#### a. Load the pre-trained model<br>
This model is trained on MSCOCO dataset where CNN and LSTM are used. This model takes an image as input and gives us a description of the image. CNN is used for image embedding that is to create a dense feature vector. LSTM (recurrent neural network) is used to make captions(descriptions) for the images.<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/1.PNG)<br>
#### b. Create Vocabulary<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/2.PNG)<br>
We take a file named word_count.txt which contains all type words used while training and with these words we will be able to make cations out of it.<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/3.PNG)<br>
All the words in the word_count.txt have an id to run LSTM on them. We have used these two functions to convert words to id and vice-versa.<br>
#### c. Running the model on our dataset
We ran the model on our dataset to create captions.<br>
This caption generation can be viewed as a graph problem where the nodes are the words and edges are the probability of moving one node to another. Here, we are interested to find an optimal solution which can result as in the highest probability that is creating a caption with the highest probability.<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/5.PNG)<br>
Code to run an image.<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/4.PNG)<br>
Code to call the caption to class to generate<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/7.PNG)<br>
We made this part as a loop to create a caption for all of our dataset<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/6.PNG)<br>
<a name="q2"/>
## 2. Make four captions for each of the Image.
#### To create four captions for each of the images we need to change the Beam Size value to 4
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/8.PNG)<br>
#### This is the output of the above code that is creating four captions for each of the images.<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/9.PNG)<br>
<a name="q2"/>
## 3. NLP Metrics
#### 1. BLEU Score:<br>
BLEU Score is calculated to find the number of common words between two sentences and we have used this BLEU Score to find the average of common words between actual captions and predicted captions.<br>
Code to calculate the BLUE Score<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/10.PNG)<br>
The output of the above code<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/11.PNG)<br>
#### 2. ROGUE Score:<br>
Rogue Score stands for Recall-Oriented Understudy for Gisting Evaluation. It is calculated by comparing the sentences automatically produced summary and translation.<br>
Code to calculate the BLUE Score<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/13.PNG)<br>
The output of the above code<br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/12.PNG)<br>
