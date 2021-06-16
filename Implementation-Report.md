## Introduction

## Previous Work
We were unable to find any Deep Learning-based method that implements this dart board classification. 
However, there are some classical methods that perform it. Notably, these struggle with perspective correction, and require the dart board to be exactly centered and well-lit, or require the use of 2 cameras. [OpenCV Steel Darts](https://github.com/hanneshoettinger/opencv-steel-darts), [DartScore](https://github.com/teddycool/DartScore)

## Method
The goal of our method is to take any image containing a dartboard as input (with one dart stuck in the board), and ultimately producing a classification of the section in which the tip of dart is stuck. This method is split into two separate CNNs:
* The first CNN performs perspective correction. The output of this network is 4 X,Y coordinates, corresponding to known corner points of the dart board. Using these coordinates, the full-resolution input image can be warped and cropped, such that the dart board is circular and in the middle of the image. An example of this is shown in Figure 1.
* The second CNN works with the warped image, and has the sole task of identifying which square the dart is in. Different methods of classification were attempted: these are detailed below.

### Data collection
To train both networks, we first collected data. For this purpose, a data collection UI was designed using PyQt5. With this UI, each image can be labelled in two ways: by indicating the correct perspective warp coordinates, and by classifying which sections contain a dart. An example of the UI can be found below.
![Labelling UI](https://i.imgur.com/BySfy2C.png)
_Figure 1: Labelling UI. The source image is on the left, with markers for perspective corner-points. The perspective-warped image is previewed in the top right. In the bottom right, the sections containing a dart can be marked in blue._

### Perspective correction
The perspective correction network takes in a 256x256 square cropped version of the input image, and produces 8 values between 0 and 256, indicating the X and Y coordinates of 4 corner-points of the dart board. 
This network uses a simple AlexNet-like structure, with 7 convolutional layers separated by maxpool layers, ending in 2 full connected layers. The sizes of these layers can be found [here](https://pastebin.com/j6C648dq). The network has a total of 7.1 million trainable parameters.

Example output of the network is visualised in Figure 2
![Perspective net output](https://i.imgur.com/uliLGLm.png)
_Figure 2: Perspective network output. Ground truth is indicated by white markers, network output by red markers._

Formally, the network reached an accuracy of 2.71 average pixel error on an independent test set. As can be observed in Figure 2, this accuracy is not perfect, but generally good enough to center the dart board and remove extreme perspective warping.

### Dart classification

## Results & Conclusion