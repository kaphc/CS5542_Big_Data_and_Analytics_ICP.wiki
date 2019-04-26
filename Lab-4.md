## Table of Contents:
[1. Downloading videos with subtitles from YouTube.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-4#1-downloading-videos-with-subtitles-from-youtube)<br />
[2. Extracting image frames from the downloaded video.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-4#2-extracting-image-frames-from-the-downloaded-video)<br />
[3. Pre-processing the extracted image frames.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-4#3-pre-processing-the-extracted-image-frames)<br />
[4. Storing the image frame names with its corresponding caption from the downloaded subtitles.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-4#4-storing-the-image-frame-names-with-its-corresponding-caption-from-the-downloaded-subtitles)<br />
[5. Pre-processing the stored caption file.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-4#5-pre-processing-the-stored-caption-file)<br />
[6. Training show and tell model.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-4#6-training-show-and-tell-model)<br />
[7. Generating caption for our images](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-4#7-generating-captions-for-our-images)<br />
[8. Model evaluation.](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-4#8-model-evaluation)<br />
## 1. Downloading videos with subtitles from YouTube.
* Used [pytube](https://python-pytube.readthedocs.io/en/latest/) to download the video and its corresponding subtitles from YouTube.<br />
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/1.PNG)
* The extracted video is stored in  "data/video" folder and subtitle is written into a text file in "data/youtube_captions" folder.<br />
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/2.PNG)
* Downloaded highlights of a cricket ODI match - [https://www.youtube.com/watch?v=kxr61zVIRkI&list=PLtJ7_8hHajQEMSHh_Hq5dSku47WGNpAqk](https://www.youtube.com/watch?v=kxr61zVIRkI&list=PLtJ7_8hHajQEMSHh_Hq5dSku47WGNpAqk).
## 2. Extracting image frames from the downloaded video.
* Used [cv2](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_gui/py_image_display/py_image_display.html) to extract images from the videos. 
* Each of the subtitles has a sequence number, Two-hash arrow to separate beginning and end time codes, caption text and a blank line to separate the captions.  <br />
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/3.PNG)
* Parsed the subtitle file and took image frames from the video for every 1000 milliseconds.
* Image frames are then stored as [video number]_[time in video in milliseconds] like "1_1000", "2_3000", "2_3400".<br />
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/4.PNG)
## 3. Pre-processing the extracted image frames.
* As a part of pre-processing we cropped images at the bottom as most of the images have the scoreboard at the bottom and we do not want the show and tell the model to take them as features.
* Again used [cv2](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_gui/py_image_display/py_image_display.html) for cropping the images.<br />
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/5.PNG)
* Cropped images or replaced with original ones
## 4. Storing the image frame names with its corresponding caption from the downloaded subtitles.
* While storing the image frames we also make a note of the image frame name in a text file with its corresponding subtitle.<br />
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/6.PNG)
* Now our new text file contains the image names and its corresponding captions in "captions.txt" file.<br />
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/7.PNG)
## 5. Pre-processing the stored caption file.
* As a part of pre-processing the caption file we removed all the HTML tags in the subtitles.<br />
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/8.PNG)
## 6. Training show and tell model.
* Trained a show and tell model using LSTM like [LAB-3](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/wiki/Lab-3) on Filckr30k dataset.
* Trained for 20 epochs.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/9.PNG)
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/10.PNG)
## 7. Generating caption for our images
* We generate captions for our images using the trained model which has a minimum loss.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/11.PNG)
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/12.PNG)
## 8. Model evaluation
* We measured the model by calculating BLEU score on the generated captions and actual captions.
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/13.PNG)
![](https://github.com/kaphc/CS5542_Big_Data_and_Analytics_ICP/blob/master/Lab-4/documentation/14.PNG)


