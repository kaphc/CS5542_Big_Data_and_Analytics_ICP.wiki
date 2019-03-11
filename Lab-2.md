### Table of Contents:
**[1. Make captions for our dataset using the Show and Tell model.](#q1)**<br>
**[2. Make four captions for each of the Image.](#q2)**<br>
**[3. NLP Metrics](#q3)**<br>
<a name="q1"/>
## 1. Making captions for our dataset using the Show and Tell model.
#### Code Flow
1. Load the pre-trained model
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-2/Documentation/1.PNG)
This model is trained on MSCOCO dataset where CNN and LSTM are used. This model takes an image as input and gives us a description of the image. CNN is used for image embedding that is to create a dense feature vector. LSTM (recurrent neural network) is used to make captions(descriptions) for the images.

In