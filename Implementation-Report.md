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

### Data Augmentation
As the number of different dataset configurations are very large (dart position, dart angle, camera angle) we chose to use some dataset augmentation that would increase the number of trainable samples by a lot. There were two different parts of the project where we used these techniques, one to changing the input images to feed into the perspective network and another to create new board images to feed into the classification network.

#### Perspective augmentation
//TODO: write

#### Classification generation
In order to create a larger dataset for the classification network we created a script that would use actual images of boards and darts to create new images. The method first takes a clear image of the board, then we randomly select a dart from a set of transparent centered dart images. Afterwards we rotate and perspective shift the dart to make it more unique. After this step we choose a random square on the board and place the dart in a random position on the board. This already gives us a decent generated image, but we're not done yet. At the end we take the composited board+dart image and apply similar augmentations on it similar to the perspective augmentation task. This changes the lighting and introduces some slight perspective transforms as the output from the perspective network may not be as clear as we would like. A peer reviewed[1] and scientific explanation of the image generation pipeline can be seen below.

![Classification Generation](https://i.imgur.com/dqqShhj.png)
_Figure 2: Classification Image Generation. The source image is on the left, the selection of darts is followed, then we apply some magic as explained previously and the output is on the right._


### Perspective correction
The perspective correction network takes in a 256x256 square cropped version of the input image, and produces 8 values between 0 and 256, indicating the X and Y coordinates of 4 corner-points of the dart board. 
This network uses a simple AlexNet-like structure, with 7 convolutional layers separated by maxpool layers, ending in 2 full connected layers. The sizes of these layers can be found [here](https://pastebin.com/j6C648dq). The network has a total of 7.1 million trainable parameters.

Example output of the network is visualised in Figure 2
![Perspective net output](https://i.imgur.com/uliLGLm.png)
_Figure 2: Perspective network output. Ground truth is indicated by white markers, network output by red markers._

Formally, the network reached an accuracy of 2.71 average pixel error on an independent test set. As can be observed in Figure 2, this accuracy is not perfect, but generally good enough to center the dart board and remove extreme perspective warping.

### Dart classification
The dart classification network takes the transformed dartboard from the perspective correction network and aims to classify the square in which the dart landed. In our attempts to do this we have used multiple different network architectures and will go over each one briefly and in the end discuss why our attempts were not fruitful.

#### AlexNet-esque networks
On the first attempt we chose to make the architecture of this network is similar to the perspective correction network as we thought this would just be a simple classification task which AlexNet is well suited for. We tried both a network with 1 output per class to see whether a simple classification task with cross-entropy loss or 2 x,y outputs with root mean squared error loss. However the classification task always stayed with a terrible classifcation loss and the coordinate version always seemed to find an average position in the dataset and stay there. After testing many different sizes we decided to try something else.

#### Others..
//TODO: write


## Results & Conclusion

---

[1]![Yes](https://i.imgur.com/H0FSMjz.png)