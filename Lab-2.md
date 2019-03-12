### Table of Contents:
**[1. Make captions for our dataset using the Show and Tell model.](#q1)**<br>
**[2. Make four captions for each of the Image.](#q2)**<br>
**[3. NLP Metrics](#q3)**<br>
<a name="q1"/>
## 1. Making captions for our dataset using the Show and Tell model.
### Code Flow
#### a. Load the pre-trained model
This model is trained on MSCOCO dataset where CNN and LSTM are used. This model takes an image as input and gives us a description of the image. CNN is used for image embedding that is to create a dense feature vector. LSTM (recurrent neural network) is used to make captions(descriptions) for the images.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/1.PNG)
#### b. Create Vocabulary
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/2.PNG)
We take a file named word_count.txt which contains all type words used while training and with these words we will be able to make cations out of it.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/3.PNG)
All the words in the word_count.txt have an id to run LSTM on them. We have used these two functions to convert words to id and vice-versa.
#### c. Running the model on our dataset
We ran the model on our dataset to create captions.<br>
Code to run an image.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/4.PNG)
This caption generation can be viewed as a graph problem where the nodes are the words and edges are the probability of moving one node to another. Here, we are interested to find an optimal solution which can result as in the highest probability that is creating a caption with the highest probability.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/5.PNG)
