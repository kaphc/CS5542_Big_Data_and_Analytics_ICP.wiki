## Table of Contents:
### 1. Image Caption Generator
**[a. Create a show and tell model using our sports data.](#q1a)**<br>
**[b. Generate new captions for the sports data using the trained model.](#q1b)**<br>
**[c. Measure the accuracy of the generated captions in BLEU, CIDER, METEOR, and ROGUE.](#q1c)**<br>
### 2. Data Analytics based on Unsupervised Learning
**[Perform analytics on the sports data using machine and deep learning based upon unsupervised learning.](#q2a)**<br>

## 1. Image Caption Generator
Create/generate captions for the images.
<a name="q1a">
### a. Create a show and tell model using our sports data.
#### i. Preparing the image data
input -> set of sports images 
output -> features.pkl (all the features of the given images)
1. At first, we have used a pre-trained model to interpret the contents of the images. We have used [VGG model](https://machinelearningmastery.com/use-pre-trained-vgg-model-classify-objects-photographs/) to do that. 
2. We have removed the last layer from the loaded model. Since we are interested only in the internal representation that is featured. 
3. extract features in the below code will load the image, prepare it for VGG and store the predicted features from the VGG model.
4. At last, save this predicted feature to "features.pkl".
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/1.PNG)
#### ii. Preparing the captions data
input -> sports_captions.txt (captions in uppercase, punctuations, etc.,)
output -> description.txt (cleaned captions)
1. At first, we load the captions dataset in load_doc().
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/2.PNG)
2. Next, we have created a dictionary containing filenames and its corresponding captions in load_descriptions.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/3.PNG)
3. We cleaned the descriptions that are converting all words to lowercase, remove all punctuations, remove all words less than one or equal to one character and remove words with numbers in clean_description().
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/4.PNG)
4. At last, we stored these cleaned descriptions to descriptions.txt in save_descriptions().
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/5.PNG)
#### iii. Train the Deep Learning Model
input ->
output ->
1. Loading data
a. load_set() will load the all the set of filenames from the passed text file name
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/6.PNG)
b. load_clean_descriptions() will now load the cleaned descriptions from "description.txt" and return the dictionary of identifiers to the list of text captions. we also add "startseq" and "endseq" as the end model will need first word to kick-off the text generation process and the last word to signal the end of the process.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/7.PNG)
c. load_photo_features() will load the photo features and filter only what we needed
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/8.PNG)
d. to_lines() will convert the dictionary into a list of strings and create_tokenizer to fit a tokenizer.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/9.PNG)
e. for each of the caption we split them into words like this
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/10.PNG)
that is creating tuples with an image and first word, then image with first two words.
f. create_sequences() will transform the data in the above format that is two input arrays. one for photo feature and other is for the encoded text. Output for the next word in sequence. 
Input text is encoded as integers ad fed into word embedding layer. photo features will be given directly. The model will now output a prediction as a probability distribution over other words in the dictionary. output data is encoded using one-hot
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/11.PNG)
2. Defining the model
The photo feature extractor model needs input photo features of a vector of 4096 elements. The sequence processor model needs input sequences with a predefined length which is fed to embedding layer and followed by an LSTM layer with 256 memory units.
Both of the above model produce 256 element vector and 50% dropout to avoid overfitting.
At last decoder model combines both using an addition operation and fed to a dense 256 neuron layer that can predict the entore output vocabulary for the next word.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/12.PNG)
3. Fit the defined model
As our model learns fastly which can lead us to overfitting. so we have dev data to push out the model whenever the model has minimum loss on the validation dataset.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/13.PNG)
<a name="q1b">
<a name="q1c">
<a name="q2a">
