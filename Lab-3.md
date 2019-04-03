## Table of Contents:
### 1. Image Caption Generator
**[a. Create a show and tell model using our sports data.](#q1a)**<br>
**[b. Generate new captions for the sports data using the trained model.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-3#b-generate-new-captions-for-the-sports-data-using-the-trained-model)**<br>
**[c. Measure the accuracy of the generated captions in BLEU, CIDER, METEOR, and ROGUE.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-3#c-measure-the-accuracy-of-the-generated-captions-in-bleu-cider-meteor-and-rogue)**<br>
### 2. Data Analytics based on Unsupervised Learning
**[Perform analytics on the sports data using machine and deep learning based upon unsupervised learning.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/LAB-3#2-data-analytics-based-on-unsupervised-learning-1)**<br>
## 1. Image Caption Generator
Create/generate captions for the images.<br/>
<a name="q1a">
### a. Create a show and tell model using our sports data.<br/>
#### i. Preparing the image data<br/>
input -> set of sports images <br/>
output -> features.pkl (all the features of the given images)<br/>
1. At first, we have used a pre-trained model to interpret the contents of the images. We have used [VGG model](https://machinelearningmastery.com/use-pre-trained-vgg-model-classify-objects-photographs/) to do that. </br>
2. We have removed the last layer from the loaded model. Since we are interested only in the internal representation that is featured. <br/>
3. extract features in the below code will load the image, prepare it for VGG and store the predicted features from the VGG model.<br/>
4. At last, save this predicted feature to "features.pkl".<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/1.PNG)
#### OUTPUT</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/o1.PNG)
#### ii. Preparing the captions data<br/>
input -> sports_captions.txt (captions in uppercase, punctuations, etc.,)<br/>
output -> description.txt (cleaned captions)<br/>
1. At first, we load the captions dataset in load_doc().<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/2.PNG)
2. Next, we have created a dictionary containing filenames and its corresponding captions in load_descriptions.<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/3.PNG)
3. We cleaned the descriptions that are converting all words to lowercase, remove all punctuations, remove all words less than one or equal to one character and remove words with numbers in clean_description().<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/4.PNG)
4. At last, we stored these cleaned descriptions to descriptions.txt in save_descriptions().<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/5.PNG)
#### OUTPUT</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/o2.PNG)
#### iii. Train the Deep Learning Model<br/>
input -> train_images, features.pkl (created features) and descriptions.txt<br/>
output -> H5 model<br/>
1. Loading data<br/>
a. load_set() will load the all the set of filenames from the passed text file name<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/6.PNG)</br>
b. load_clean_descriptions() will now load the cleaned descriptions from "description.txt" and return the dictionary of identifiers to the list of text captions. we also add "startseq" and "endseq" as the end model will need first word to kick-off the text generation process and the last word to signal the end of the process.<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/7.PNG)<br/>
c. load_photo_features() will load the photo features and filter only what we needed<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/8.PNG)<br/>
d. to_lines() will convert the dictionary into a list of strings and create_tokenizer to fit a tokenizer.<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/9.PNG)<br/>
e. for each of the caption we split them into words like this<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/10.PNG)<br/>
that is creating tuples with an image and first word, then image with first two words.<br/>
f. create_sequences() will transform the data in the above format that is two input arrays. one for photo feature and other is for the encoded text. Output for the next word in sequence. <br/>
Input text is encoded as integers ad fed into word embedding layer. photo features will be given directly. The model will now output a prediction as a probability distribution over other words in the dictionary. output data is encoded using one-hot<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/11.PNG)<br/>
2. Defining the model<br/>
The photo feature extractor model needs input photo features of a vector of 4096 elements. The sequence processor model needs input sequences with a predefined length which is fed to embedding layer and followed by an LSTM layer with 256 memory units.<br/>
Both of the above model produce 256 element vector and 50% dropout to avoid overfitting.<br/>
At last decoder model combines both using an addition operation and fed to a dense 256 neuron layer that can predict the entore output vocabulary for the next word.<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/12.PNG)
3. Fit the defined model<br/>
As our model learns fastly which can lead us to overfitting. so we have dev data to push out the model whenever the model has minimum loss on the validation dataset.<br/>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/13.PNG)
At last we have created the show and tell model.
#### OUTPUT</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/o3.PNG)
### b. Generate new captions for the sports data using the trained model.</br>
input -> descriptions.txt</br>
intermediate output -> tokenizer.pkl(contains all set of words in the descriptions.txt file)</br>
final output -> generated captions</br>
Now to generate the new captions we need tokenizer and save them to tokenizer.pkl</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/14.PNG)<br/>
At last we create or generate the sequence with startseq for our test image.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/15.PNG)<br/>
#### OUTPUT</br>
Image</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/Show_and_Tell/example.jpg)<br/>
caption</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/o4.PNG)<br/>
### c. Measure the accuracy of the generated captions in BLEU, CIDER, METEOR, and ROGUE.</br>
#### OUTPUT</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/o5.PNG)<br/>
## 2. Data Analytics based on Unsupervised Learning</br>
### a. Normal KMeans Clustering (only machine learning without deep learning)</br>
We have loaded the caption data file and created five clusters. We also printed the top words from each of these words. Predicted a sentence and found which cluster it belongs to.</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/15.PNG)</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/16.PNG)</br>
### Inference</br>
We where able to cluster the words like one of our clusters had words related to sports and other to objects.</br>
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-3/documentation/17.PNG)</br>