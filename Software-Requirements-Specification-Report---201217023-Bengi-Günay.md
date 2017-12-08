# Table of Contents

### 1. Introduction	
1.1 Purpose
	
1.2 Product Scope
	
1.3 Glossary	

1.4	Overview of Document	

### 2.	Overall Description	
2.1	Product Perspective
	
2.2	Product Functions
	
2.3	User Characteristics	

2.4	Operating Environment
	
2.5	Design and Implementation Constraints
	
### 3.	Requirement Specification	
3.1	External Interface Requirements	

3.2	Functional Requirements	

3.3	Non-Functional Requirements	

# Table of Figures
Figure 1: Use case of overall project	

Figure 2: Activity diagram of training mode	

Figure 3: Activity diagram of recognition mode	

Figure 4:  User use case	

Figure 5: Developer Use Case	

# 1.	Introduction
## 1.1	Purpose 
The purpose of this document is to give a detailed description about the project Gesture Recognizer Strap using Motion Sensor. This project aims to develop low-cost, multi-purpose control device. The software requirements of this project and limitations of this project is specified in this document. This document is written for both stakeholders and system developers.

## 1.2	Product Scope
Intent of this project is to develop a low cost, multipurpose remote controller wearable device and its software for human computer interface and virtual reality systems. A wristband as wearable device for using to identify the human gestures. This wristband has its own accelerometer, gyroscope and compass sensor to determine the orientation of the object. The gyroscope will be used to tract rotation while the accelerometer and compass provide an absolute frame to reference.

This project includes reading data from sensors and extracting features from this data. Considering the training dataset, an algorithm will be applied to detect the gesture. There could be an application programming interface addition to work with Unity 3D.
 
## 1.3 Glossary
[![image](https://i.hizliresim.com/0G5LYL.png)](https://hizliresim.com/0G5LYL)

## 1.4	Overview of Document 
The second section of the document describes the overall system with showing a diagram. Moreover, the second section contains the functionalities of the project and user characteristic. Last chapter gives the detail about requirements of system. It has three subtitles: external interface requirements, functional and non-functional requirements.

# 2. Overall Description
## 2.1	Product Perspective
Gesture Recognizer Strap using Motion Sensor project recognizes the gestures user makes using a wearable technology which is a wristband. The project is responsible to only recognizes gestures not the postures. The purpose of the project is to developed remote controller device.

There are 2 actors in this project: user and developer. The user has a wristband on his/her arm. Sensors on the wristband tracks the moves of the arm. The user could be some basic properties. In the section 2.3 the characteristics that the user have is mentioned. Developer could be a user but not every user can be a developer. The main difference between them is to developer have programing background and have enough information to use programs such as unity. 

A use case of the project can be shown in figure 1.

[![image](https://i.hizliresim.com/kXPJ2y.png)](https://hizliresim.com/kXPJ2y)

**Figure 1: Use case of overall project**

## 2.2	Product Functions

The system basically has 2 different modes: a training mode and a recognition mode. 

In the training mode system takes raw data from the sensor, then it detects the gestural information using an algorithm. These gestural information is saved to the database. The activity diagram of training mode can be seen at figure 2.
[![image](https://i.hizliresim.com/YOGW3j.png)](https://hizliresim.com/YOGW3j)

**Figure 2: Activity diagram of training mode**

In the recognition mode the systems again take raw data from the sensor and detects the gestural information. Compares this information with the predefined gesture information (from training) to see if there is a match. If there is a match system recognizes the gesture. System gives results to the users about if the gesture is recognized or not. The activity diagram of recognition mode can be seen at figure 3.

[![image](https://i.hizliresim.com/Ey16Eq.png)](https://hizliresim.com/Ey16Eq)

**Figure 3: activity diagram of recognition mode**

System functions can be summarizing as:
* System shall get the data from sensors. 
* System shall detect the gestural information from the incoming data. 
* System shall hold the data for each identified gesture in database. 
* System shall determine a gesture is in its database or not. 
* System shall give a reaction to the user indicating that if it finds the gesture in its database or not. 
* System should provide an API between its own program and unity 3D.

## 2.3	User Characteristics
**User:**
*  The people who can wear (at least they have one leg or arm) and do not have an issue about moving leg or arm the wristband can uses this product.
* 	The people who above 5 years of age due to lack of understanding the usage of device.
* 	The people who do not have the mental illness that prevent to understand how to use it.

**Developer:**
* The people who have the programmer background or the necessary information to work with unity 3d environment.
* The people who have the user characteristic.

## 2.4	Operating Environment

The software of the product will be designed for Windows operating system. It could be work at any kind of computer that has Windows as its operating systems.

## 2.5	Design and Implementation Constraints
The product will have only one motion sensor including an accelerometer, gyroscope and compass sensor. Since the wearable device will be the wristband, there will be a hardware limitation at tracking the gestures. The movements of arm or leg can be detected but the hand tracking can not be detected because of that limitation.

# 3.Requirement Specification 
## 3.1	External Interface Requirements
### 3.1.1	User Interfaces
The user interface will be work on Windows operating system. It will be a command line interface that shows the user if the gesture is recognized or not. If the system recognized the gesture it will return “Recognized!” as a result. Moreover, the name information of the gesture or a number related to recognized gesture will be provided by the system. If the gesture is not recognized, the system cannot recognize the gesture or gesture is not in its database it will return “Not recognized gesture” as the result.

### 3.1.2	Hardware Interfaces
In this project a sensor (myAHRS+) will be used. This sensor has no driver, but it has to be connected by a computer via usb port. So an usb port will be needed.

### 3.1.3	Software Interfaces
In the case of an api between Unity 3d the gesture recognizer program, the unity 3d has to be installed on the computer that will be used.
For the myAHRS+ sensor, its own library will be used.
### 3.1.4	Communications Interfaces
There are no external communications interface requirements.
## 3.2	Functional Requirements
There are 2 actors like it is mentioned before. These are developer and the user. 
### 3.2.1	User Use Case
**Use Cases:**
* Run the Application
* Test Gestures
* Add Gesture
* Delete Gesture

**Diagram:**

[![image](https://i.hizliresim.com/Ayl6qX.png)](https://hizliresim.com/Ayl6qX)

**Figure 4:  User use case**


**Brief Description:**
 For this project user basically has 4 capabilities. One of them running the application so that the code starts to be executed and algorithms starts to work. The other duty is to test gestures by making a gesture to find out if the gesture is recognized. Moreover, the user has to train the system by adding and deleting the gestures.

#### 3.2.1.1	Use Case: Run the application

_Initial Step-by-Step Description:_
1. User opens the command line interface.
1. User runs the application from command line interface

_Exception Path:_
1. User opens the command line interface.
1. User try to run the application from command line interface.
1. The program fails and does not run.


#### 3.2.1.2	Use Case: Test Gestures

_Initial Step-by-Step Description:_
1. User wears the wristband.
1. User runs the application.
1. User opens the recognition mode.
1. User make gestures.
1. The system gives responses to these by saying to user if it recognizes the gesture or not.

_Exception Path:_
1. User runs the application.
1. User opens the recognition mode.
1. User make gestures.
1. The system does not perceive any gestures. 
1. The system starts to wait for an input gesture until the application terminated.

#### 3.2.1.3	Use Case: Add Gesture 
_Initial Step-by-Step Description:_
1. User wears the wristband.
1. User runs the application.
1. User opens the training mode.
1. User picks to add gesture.
1. User make gestures.
1. The system saves these gestures to its database

_Exception Path:_
1. User wears the wristband.
1. User runs the application.
1. User opens the training mode.
1. User picks to add gesture.
1. User make gestures.
1. The system fails to save this gestures to its database 
 
#### 3.2.1.4	Use Case: Delete Gesture

_Initial Step-by-Step Description:_
1. User wears the wristband.
1. User runs the application.
1. User opens the training mode.
1. User pick to delete gestures.
1. User enter the name of gesture or the number of gesture.
1. The system deletes the gesture from its database.

_Exception Path:_
1. User wears the wristband.
1. User runs the application.
1. User opens the training mode.
1. User pick to delete gestures.
1. User enter the name of gesture or the number of gesture.
1. The system fails to delete the gesture from its database.

### 3.2.2	Developer Use Cases
**Use Cases:**
* All use case of the user is also use case of the developer (Run the Application, Test Gestures, Add Gesture, Delete Gesture)
* Initialize the api
* Terminate the api

**Diagram:**

[![image](https://i.hizliresim.com/WGO9d2.png)](https://hizliresim.com/WGO9d2)

**Figure 5: Developer Use Case**

**Brief Description:** The main difference between the user and the developer is that the developer has a programming background and have an enough information about how to use unit 3D.

#### 3.2.2.1	Use Case: Initialize the api 
_Initial Step-by-Step Description:_
1. Developer runs the unity 3d
1. Developer initialize the api
1. Developer gets sensor data in unity 3d

_Exception Path:_
1. Developer runs the unity 3d
1. Developer initializes the api
1. Developer fails to get sensor data in unity 3d
#### 3.2.2.2	Use Case: Terminate the api
_Initial Step-by-Step Description:_
1. Developer terminates the api.

_Exception Path:_
1. Developer fails to terminate api.

## 3.3	Non-Functional Requirements
Some important non-functional requirements for the system are listed below.
* 	**Accessibility:** The gesture information should be kept in json objects. 
* 	**Usability:** The system accepts the movement as gesture if the acceleration is at least 0. 001g in the direction of movement. Moreover the movements cannot take too short time or too long time to be accepted as a gesture.
* 	**Performance:** The system should recognize the gesture in at most 5 seconds.
* 	**Safety:** Sensor on the wristband should be protected from outside factors


