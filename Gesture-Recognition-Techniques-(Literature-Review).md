
***
## Abstract

	
Gesture recognition is the process of getting data from a sensor and using an algorithm understand which gesture corresponds that data in the database. Gesture recognition is a brand topic in computer science. Today there are a lot of studies related with the gesture recognition. The purpose of this paper is to make a brief introduction to methodologies of gesture recognition and comparison between them and mention studies in the literature to help the project called ‘Gesture Recognizer Strap using Motion Sensor’. This project aims to produce low cost, multipurpose controller device solution. Also since the ‘Gesture Recognizer Strap using Motion Sensor’ project may include an api between unity and the core program of gesture recognition that will be written, at the last part of the paper there are some example studies that uses unity in their experiments.


# 1.Introduction

Gestures are crucial part of human communication. Gestures can be defined as meaningful body motions including physical movements of the hands fingers and etc. to make a point or communicate with environment. Since it is a strong communication way to express ourselves, scientists think it to use gestures and postures for human and computer (or robot) interaction. The research about gesture recognition started at earlies of the 1960 with light emitting pen to control sketchpad computer aided design systems. The first research for camera based computer vision for gesture recognition began at early 1990s at MIT Media Lab and University of Zurich [1].  


The problem with the gesture recognition is to make computer understand the meaning of gestures. Today there are different technologies for gesture recognition. These technologies categorized under different sub-title in every paper related with the gesture recognition. Liu and Wand  [2] separates these technologies under two sub-categories as Image based, and Non-image based. Image based technologies includes a single camera, a stereo camera and a depth sensor. Non-image based technologies includes wearable materials such as a glove or a band or non-wearable technologies. This paper was written based on this classification which can be seen at figure 1.

![Figure 1:Gesture Recognition Techniques](https://i.hizliresim.com/d7rZ3D.png)
_**Figure 1:Gesture Recognition Techniques**_

It is possible to mention also there could be hybrid technology. In some studies image-based and non-image based technology is used together to compensate weak points of each other. However, this hybrid methodology is not common [3].


The remainder of this paper is organized as follow: Section 2 summarizes the gesture recognition technology. Section 3 gives application areas and some example from previous works. Section 4 is the overview of this paper. Section 5 shows the reference lists. 

# 2. Technologies for Gesture Recognition

## 2.1 Image Based Gesture Recognition

The first type technology for gesture recognition is image based tech. In this kind of technology, the movement of the body is recorded by a camera(s) or a depth sensor. If the a single or multiple camera is used, the video coming from camera(s) turns into the frames and these frames are filtered to remove non-essential information and empower the essential part of it. [4] After recognizing the gesture, the computer has to compare the gesture that is defined before. If a single camera is used there will be a angle restriction for the recognizing gesture but the process will be fast. If stereo camera is used, the 3D environment can be perceived. The disadvantage of stereo camera is to have calibration difficulties and problems such as computational complexity [2]. If the depth sensor is used, the computer has the deep map of the what is seen in the camera in a short range. To using this depth information, it is easy to have an 3d model of the gesture [5].Depth sensor is an easy and cheap solution to recognition problem. Advantages and disadvantages of image based gesture recognition summarized in table 1.

[![image](https://i.hizliresim.com/ZO6Qzz.png)](https://hizliresim.com/ZO6Qzz)

_**Table 1: Advantages &Disadvantages of categories of the image based technology**_

## 2.2 Non-Image Based Gesture Recognition

The second type of technology is non-image based technology which includes wearable (such as gloves and bands) and non-wearable ones. 

### 2.2.1 Wearable Technology

The wearable technology depends on physical interaction with the user. The wearable device could be a band or a glove. Moreover, different kind of sensors are integrated in this wearable material to understand position of the gesture. In the wearable technology generally, accelerometers and gyroscopes are used to get relative orientation information. Also in some studies ultrasonic tracking systems (as microphones) and some magnetic sensors is used separately [3]. The wearable technology generally learns users’ gesture data before using the system then recognizes any unknown gestures by comparing the training data [6]. General disadvantages of wearable technologies is the lack of user customization and some calibration problems. To get more accurate result for body segment orientation without external actuators or cameras the internal and magnetic measurement unit is started to be used. It is a cost effective and easy to integrate solution [7].

### 2.2.2 Non-Wearable Technology

Last subject of non-image based technology is non-wearable types. Non-wearable sensors can detect gestures without any interaction with the human body. It uses radio frequency to identify to gestures. Google has a project name Soli to recognizing gestures based on radio frequency. Also, MIT has a study named WiTrack that a user motion can be captured by radio frequency that reflects from human’s body in a specific place [2].

### 2.2.3 Comparison of Wearable and Non-Wearable Technology
Comparison between wearable and non-wearable technology is given below at table 2.

[![image](https://i.hizliresim.com/g9gVGR.png)](https://hizliresim.com/g9gVGR)

_**Table 2:Advantages &Disadvantages of Non-image based technology**_

# 3.The Applications Areas and Previous Works

Gesture recognition can be used in different areas. These areas [5] :
* sign language recognition
* socially assistive robotics 
* directional indication though pointing 
* control with facial gestures
* alternative computer interfaces 
* immersive game technology
* virtual controllers
* affective computing and remote control

## 3.1	Previous Works
There are a lot of studies related gesture recognition. Some of them are given below as example:

**A disk jockey support system:** This system recognizes the gesture using accelerometers on both hand and helps DJ to configure volume and start/stop music [6].

**NaviGaze:** NaviGaze is a system that enables the user to control computer without a mouse, instead it uses head movements as mouse movements and eye blinks as clicking option. This system is designed for disabled people who cannot move their body [1].

**Qosmio Laptops:** In 2008, Toshiba announce that they will produce a laptop that is a gesture aware computer. The windows applications, power point presentations, windows media player can be used with gestures [4].These laptops uses its webcam to recognize 3 different gestures in a specific range.

**Sixth Sense Device:** A gesture-based wearable computer system is developed at MIT Media Lab. It consist a pocket projector, a mirror, and a camera. These hardware s has a communication with a pendant like device which user wears. The projector gives the visual information about the environment to be used as interfaces while camera tracks the hand gestures of the user. These gestures are turned into instructions for projected application interfaces [5].
Hand Writing on Air: A system is developed that recognizes alphabetic characters written in the air with a cell phone by converting acceleration data in to restrictions [6].

## 3.2	Previous Work Related with Unity 3D

Unity 3D is a multiplatform game development environment which is a fully integrated dedicated game engine. It provides powerful scene simulation and the visualization of the user hands or body that are tracked by the sensors [8]. Because of these reasons it is commonly preferred in the researches related gesture or posture recognition. A few of the researches is given below:

**3D Hand Cursors to Explore Medical Volume Datasets:** This research aims to develop a touchless interface for medical volume images. The hand and body gestures is used to rotate and position the medical volume images in 3-dimensions, where each hand acts as an interactive 3D cursor. This research uses a depth camera (Kinect One) to track the hand moves to make it “touchless” interface without any physical contact or wearable device. A pc which is connected to depth camera and a second pc is used for the run the application called Voxel Explorer and display the generated graphical content. This application was developed using Unity 5.1 and Kinect SDK v2 [9].

**VR System for Electrician Training:** This experiment uses Kinect depth camera and unity 3d. Unity is used for management of 3D system and display platform. The Kinect development can be easily provided in windows 7 environment. A scene and model is created in 3d Max and exported to unity 3d engine. Then user should trigger one of gesture that is thought before. If the gesture is triggered successfully the position of the hand will be in the scenes as an icon [10].

# 4. Conclusion

Thanks to our developed computer technology computers are able to help people with complex task. To make an easier communication between computers and humans the gesture recognition systems are crucial. This is also one of the aim for the project ‘Gesture Recognizer Strap with Motion Sensor’. Other goals of this project produce a cost efficient multipurpose a controller device. There are 2 types of gesture recognition technology introduced in this paper: image based and non-image based. These technologies are mentioned in this paper with their advantages and disadvantages. Moreover, the application areas with some studies are given as examples. A comparison between 2 technologies [3] is given below.

[![image](https://i.hizliresim.com/pGA8Oa.png)](https://hizliresim.com/pGA8Oa)

_**Table 3: Comparison of image based and non-image based technologies**_


Due to this table the band (Non-image based technology) is decided to use for the ‘gesture recognizer strap with motion sensor’ project. 

# 5 References

* [1] 	D. Geer, "Will gesture recognition technology point the way?," Computer, pp. 20-23, 2004. 
* [2] 	W. L. Liu H., «Gesture recognition for human-robot collaboration: A review,» Industrial Ergonomics, 2017. 
* [3] 	J. Joseph J. LaViola, «A Survey of Hand Posture and Gesture Recognition Techniques and Technology,» Brown University Providence, , RI,USA, 1999.
* [4] 	N. A. S. S. Prapatş Garg, «Vision Based Hand Gesture Recognition,» International Journal of Computer and Information Engineering, 2009. 
* [5] 	R. Vadehra, «Gesture Recognition Technology». 
* [6] 	K. M. T. T. Ryo Izuta, «Early Gesture Recognition method with an accelerometer,» International Journal of Pervasive Computing and Communications, pp. 270-287, 2015. 
* [7] 	B. F. e. al., «3D Human Gesture Capturing and Recognition by the IMMU-based data glove,» Neurocomputing, 2017. 
* [8] 	M. Covarrubias, M. Bordegoni ve U. Cugini, «A hand gestural interaction system for handling a desktop haptic strip for shape rendering,» Sensors and Actuators A: Physical, pp. 500-511, 2015. 
* [9] 	D. Lopes, V. Nunes, P. Parreira, S. Paulo, P. Rego, M. Neves, P. Redrigues ve J. Jorge, «On the utility of 3d hand cursors to explore the medical volume datasets with a touchless interface,» Journal of Biomedical Informatics, pp. 140-149, 2017. 
* [10] 	H. Liao ve ZheQu, «Virtual Experiment System for Electrician Training,» %1 içinde International Conference on Mechatronic Sciences, Electric Engineering and Computer, China, 2013. 


