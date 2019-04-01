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
1. At first we have used a pre-trained model to interpret the contents of the images. We have used [VGG model](https://machinelearningmastery.com/use-pre-trained-vgg-model-classify-objects-photographs/) to do that. 
2. We have removed the last layer from from the loaded model. Since we are intrested only in the internal representation that is features. 
3. extract features in the below code will load the image, prepare it for VCG and store the predicted features from the VGG model.
4. At last save these predicted feature to "features.pkl".
![](1.PNG)
#### ii. Preparing the captions data
1. At first we load the captions dataset.
![](2.PNG)
2. Next we have created a dictionary containing filenames and its corresponding captions.
![](3.PNG)
3. 
<a name="q1b">
<a name="q1c">
<a name="q2a">
