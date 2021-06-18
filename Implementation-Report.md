# Introduction
This implementation report describes our efforts in designing and training a deep-learning-based computer vision system to identify darts on a dart board. The goal of our method is to take any image containing a dartboard as input (with one dart stuck in the board), and ultimately producing a classification of the section in which the tip of dart is stuck.

In this report, we will first describe our architecture, followed by dataset collection and neural network designs

### Previous Work
We were unable to find any Deep Learning-based method that implements this dart board classification. 
However, there are some classical methods that perform it. Notably, these struggle with perspective correction, and require the dart board to be exactly centered and well-lit, or require the use of 2 cameras. [OpenCV Steel Darts](https://github.com/hanneshoettinger/opencv-steel-darts), [DartScore](https://github.com/teddycool/DartScore)

# Method
Our method consists of two separately trained CNNs:
* The first CNN performs perspective correction. The output of this network is 4 (X,Y) coordinates, corresponding to known corner points of the dart board. Using these coordinates, the full-resolution input image can be warped and cropped, such that the dart board is circular and in the middle of the image. An example of this is shown in Figure 1.
* The second CNN works with the warped image, and has the sole task of identifying which square the dart is in. Different methods of classification were attempted: these are detailed below.

## Data collection
Before we describe the two networks in detail, we will cover our method of data collection. Since we could not find any appropriate dataset for training these models, we constructed this dataset ourselves. For that purpose, a data collection UI was designed using PyQt5. With this UI, an image can be labelled in two ways: by indicating the correct perspective warp coordinates, and by classifying which sections contain a dart. An example of the UI can be found in Figure 1.
![Labelling UI](https://i.imgur.com/BySfy2C.png)
_Figure 1: Labelling UI. The source image is on the left, with markers for perspective corner-points. The perspective-warped image is previewed in the top right. In the bottom right, the sections containing a dart can be marked in blue._

## Data Augmentation
As image labelling is time-consuming to do, and there are many variables that should be widely represented in the dataset (dart position, dart angle, camera angle, image colour), we chose to use some dataset augmentation that would increase the number of trainable samples greatly. There were two different parts of the project where we used these techniques, one to change the input images to feed into the perspective network and another to create new board images to feed into the classification network.

### Perspective data-augmentation
For training the perspective network, a set of 151 input images was labelled. However, it would be very difficult to train any decently sized CNN on 151 images without overfitting. Hence, augmented copies of these images were made: each source image resulted in 40 augmented images. The augmentation was performed by applying the following operations in order:
* The image is square-cropped randomly (if it is a landscape image, the full height is preserved but the square box may be shifted left or right)
* The image perspective is warped randomly (4 corner points are displaced by a gaussian with σ=5)
* The image saturation, contrast and brightness are each changed randomly using the [ImageEnhance](https://pillow.readthedocs.io/en/stable/reference/ImageEnhance.html) module from Pillow.
* The image temperature (red-blue tint) is changed randomly to simulate different lighting conditions
* A per-pixel gaussian noise is added (the gaussian has a random standard deviation between 5 and 10)

An example of 3 images produced by this augmentation can be found in Figure 2.
![Perspective augmentation](https://i.imgur.com/JmoC6EP.png)
_Figure 2: Example of perspective network data augmentation_
### Classification generation
In order to create a larger dataset for the classification network we created a script that would use actual images of boards and darts to create new images. The method first takes a clear image of the board, then we randomly select a dart from a set of transparent centered dart images. Afterwards we rotate and perspective shift the dart to make it more unique. After this step we choose a random square on the board and place the dart in a random position on the board. This already gives us a decent generated image, but we're not done yet. At the end we take the composited board+dart image and apply similar augmentations on it similar to the perspective augmentation task. This changes the lighting and introduces some slight perspective transforms as the output from the perspective network may not be as clear as we would like. A peer reviewed[1] and scientific explanation of the image generation pipeline can be seen below.

![Classification Generation](https://i.imgur.com/dqqShhj.png)
_Figure 3: Classification Image Generation. The source image is on the left, the selection of darts is followed, then we apply some magic as explained previously and the output is on the right._


## Perspective correction
The perspective correction network takes in a 256x256 square cropped version of the input image, and produces 8 values between 0 and 256, indicating the X and Y coordinates of 4 corner-points of the dart board. 
This network uses a simple AlexNet-like structure, with 7 convolutional layers separated by maxpool layers, ending in 2 full connected layers. The sizes of these layers can be found [here](https://pastebin.com/j6C648dq). The network has a total of 7.1 million trainable parameters.

Example output of the network is visualised in Figure 2
![Perspective net output](https://i.imgur.com/uliLGLm.png)
_Figure 2: Perspective network output. Ground truth is indicated by white markers, network output by red markers._

Formally, the network reached an accuracy of 2.71 average pixel error on an independent test set. As can be observed in Figure 2, this accuracy is not perfect, but generally good enough to center the dart board and remove extreme perspective warping.

## Dart classification
The dart classification network takes the transformed dartboard from the perspective correction network and aims to classify the square in which the dart landed. In our attempts to do this we have used multiple different network architectures and will go over each one briefly and in the end discuss why our attempts were not fruitful.

### AlexNet-esque networks
On the first attempt we chose to make the architecture of this network is similar to the perspective correction network as we thought this would just be a simple classification task which AlexNet is well suited for. We tried both a network with 1 output per class to see whether a simple classification task with cross-entropy loss or 2 x,y outputs with root mean squared error loss. However the classification task always stayed with a terrible classifcation loss and the coordinate version always seemed to find an average position in the dataset and stay there. After testing many different sizes we decided to try something else.

### Heatmap network
Another attempt was to use the same architecture but to then try to create a heatmap of probabilities of regions in which the dart landed. To do this we changed the output of the network to 4096 different dimensions, we chose this since it is the same size as a 64x64 image. The theory was that a 256x256 would be converted to a 64x64 probability heatmap and then extracting the score from this probability heatmap using traditional methods. However when training we saw that this method seemed to create a replica of the board in the heatmap space where each square is equally likely. This again is not what we were looking for.


# Results & Conclusion
Discussion & Conclusion

In this project, we designed a pipeline for Deep-Learning-based dart board recognition and parsing. Unfortunately, our efforts were hampered by lacking performance in the actual classification of darts in the board. The networks we trained strongly _underfitted_ by simply  choosing regions in the middle of the board, since this was (on average) the safest answer.
There are a number of factors that could have caused this:
- Our dataset of real-world images was very small (151 images). For the perspective network, these images could be perspective warped to generate realistic new training samples, thereby greatly augmenting the dataset and allowing a network to be trained. For the classification network, such augmentation of the real images was more difficult, since the network expects a _non-warped_ image as input.
- In terms of artificial data, it is possible that our image-generation process was not physically accurate enough to make sense for the network. An example that comes to mind is monocular depth estimation, where pasting a patch into the image has no impact on the estimated pixel-wise depth, _until_ you give that image a shadow! Since we never simulate the lighting on the darts, it is possible the network had trouble recognising them in the first place.
- CNN's are translation equivariant. Normally, this is a desirable property for image recognition, but in our case it makes them a bit unsuited for determining absolute position of a patch that can appear anywhere on the image. Other object detection papers use either traditional techniques or a different neural network to figure out the bounding boxes of objects first before classifying it.
- The classification task in general is much, much more difficult than the perspective shifting task. Even we have trouble finding the dart in the image sometimes. The darts are small, poorly lit, and appear in various shapes. Since the images are perspective corrected, the darts may have a very warped appearance, being much longer in one axis than what is physically accurate. This further complicates the task of recognising what is and is not a dart
- Our real-world images were taken with very flat (overcast) lighting and no lamp in the room itself. If a strong point light would have been present, perhaps the resulting shadow would have made dart recognition easier, since it indicated 3D depth.

We believe our difficulties with dart recognition are caused by a combination of the above issues. However, these are almost all solvable problems, and a future project could certainly address them and hopefully produce better results.



# Discussion
It is of course unfortunate that our efforts weren't fruitful but there could be a reason why. First of all CNN's have a specific characteristic that sets them apart from traditional neural networks which is of great benefit in image recognition: translation equivariance. This property means that the position in the image doesn't matter to the CNN and will classify images with any translations similarly. This could have negative repercussions to a CNN that actually want to figure out the position of objects in an image. Other object detection papers use either traditional techniques or a different neural network to figure out the bounding boxes of objects first before classifying it.

---

[1]![Yes](https://i.imgur.com/H0FSMjz.png)