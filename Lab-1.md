### Table of Contents:
**[1. Dataset Description](#datset_description)**<br>
**[2. Performing NLP on image captions](#nlp)**<br>
**[3. Image Statistics](#statistics)**<br>
**[4. SIFT feature extraction](#sift)**<br>
<a name="datset_description"/>
## 1. Dataset Description
#### We chose sports dataset to train our model. We took [flickr30k_dataset](https://umkc.box.com/s/szi2mho2hn3m3ixmiecvju8ccg2ms0dm) which contains 30,000 images of all categories. Our aim is to filter out sport images from flickr30k_dataset by performing [NLP](https://en.wikipedia.org/wiki/Natural_language_processing) on its captions.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/data.PNG)
<a name="nlp"/>
## 2. Performing NLP on image captions
#### a. At first we created keyword_dataset which contains keywords related to sports.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/keyword_dataset.PNG)
#### b. Now we created empty folders for each keyword taken from the keyword_dataset
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/create_empty_folders_code.PNG)
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/create_empty_folders.PNG)
#### c. Next we read captiondataset. Captiondataset contains captions for each of the image with its filename. 
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/caption_dataset.PNG)
#### d. Now we create [StanfordCoreNLP](https://stanfordnlp.github.io/CoreNLP/index.html) pipeline. Pipeline consists of [tokenization](https://stanfordnlp.github.io/CoreNLP/tokenize.html) and [lemmatization](https://stanfordnlp.github.io/CoreNLP/lemma.html).
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/pipeline.PNG)
#### e. Now we use create [StanfordCoreNLP](https://stanfordnlp.github.io/CoreNLP/index.html) object on our captions from caption_dataset.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/annotation.PNG)
#### f. Compare the lemma for each word in the caption and find if it is a keyword. If it is a word then we move its corresponding image to created empty folders.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/move_images.PNG)
<a name="statistics"/>
## 3. Image Statistics
#### After moving our required images into its corresponding folders we found that there are 
#### 1. 320 images for football
#### 2. 245 images for basketball
#### 3. 580 images for baseball
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/image_statistics.jpg)
<a name="sift"/>
## 4. SIFT feature extraction
#### At last we performed [SIFT feature extraction](https://en.wikipedia.org/wiki/Scale-invariant_feature_transform) on sample images taken from filtered dataset
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/code1.PNG)
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/code2.PNG)
#### Here are some examples for
#### Baseball
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/baseball_1.png)
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/baseball_2.png)
#### Football
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/football_1.png)
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/football_2.png)
#### Basketball
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/basketball_1.png)
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-1/documentation/basketball_2.png)
