
***
## Abstract

	
Gesture recognition is the process of getting data from a sensor and using an algorithm understand which gesture corresponds that data in the database. Gesture recognition is a brand topic in computer science. Today there are a lot of studies related with the gesture recognition. The purpose of this paper is to make a brief introduction to methodologies of gesture recognition and comparison between them and mention studies in the literature to help the project called ‘Gesture Recognizer Strap using Motion Sensor’. This project aims to produce low cost, multipurpose controller device solution. Also since the ‘Gesture Recognizer Strap using Motion Sensor’ project may include an api between unity and the core program of gesture recognition that will be written, at the last part of the paper there are some example studies that uses unity in their experiments.


# 1.Introduction

Gestures are crucial part of human communication. Gestures can be defined as meaningful body motions including physical movements of the hands fingers and etc. to make a point or communicate with environment. Since it is a strong communication way to express ourselves, scientists think it to use gestures and postures for human and computer (or robot) interaction. The research about gesture recognition started at earlies of the 1960 with light emitting pen to control sketchpad computer aided design systems. The first research for camera based computer vision for gesture recognition began at early 1990s at MIT Media Lab and University of Zurich [1].  


The problem with the gesture recognition is to make computer understand the meaning of gestures. Today there are different technologies for gesture recognition. These technologies categorized under different sub-title in every paper related with the gesture recognition. Liu and Wand  [2] separates these technologies under two sub-categories as Image based, and Non-image based. Image based technologies includes a single camera, a stereo camera and a depth sensor. Non-image based technologies includes wearable materials such as a glove or a band or non-wearable technologies. This paper was written based on this classification which can be seen at figure 1.

![Figure 1:Gesture Recognition Techniques](https://i.hizliresim.com/d7rZ3D.png)
Figure 1:Gesture Recognition Techniques

It is possible to mention also there could be hybrid technology. In some studies image-based and non-image based technology is used together to compensate weak points of each other. However, this hybrid methodology is not common [3].


The remainder of this paper is organized as follow: Section 2 summarizes the gesture recognition technology. Section 3 gives application areas and some example from previous works. Section 4 is the overview of this paper. Section 5 shows the reference lists. 

# 2. Technologies for Gesture Recognition

## 2.1 Image Based Gesture Recognition

The first type technology for gesture recognition is image based tech. In this kind of technology, the movement of the body is recorded by a camera(s) or a depth sensor. If the a single or multiple camera is used, the video coming from camera(s) turns into the frames and these frames are filtered to remove non-essential information and empower the essential part of it. [4] After recognizing the gesture, the computer has to compare the gesture that is defined before. If a single camera is used there will be a angle restriction for the recognizing gesture but the process will be fast. If stereo camera is used, the 3D environment can be perceived. The disadvantage of stereo camera is to have calibration difficulties and problems such as computational complexity [2]. If the depth sensor is used, the computer has the deep map of the what is seen in the camera in a short range. To using this depth information, it is easy to have an 3d model of the gesture [5].Depth sensor is an easy and cheap solution to recognition problem. Advantages and disadvantages of image based gesture recognition summarized in table 1.