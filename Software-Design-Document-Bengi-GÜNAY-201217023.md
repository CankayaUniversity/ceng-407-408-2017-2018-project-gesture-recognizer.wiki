# TABLE OF CONTENT
###  1. INTRODUCTION	
#### 1.1 Purpose	
#### 1.2 Scope	
#### 1.3 Glossary	
#### 1.4 Overview
#### 1.5 References	
### 2. SYSTEM ARCHITECTURE	
#### 2.1 Methodology for Gesture Recognition	
##### 2.1.1 Creating a Template	
##### 2.1.2. Recognition
#### 2.2 Class Diagram	
#### 2.3 Decomposition Description	
##### 2.3.1 Gesture Class	
##### 2.3.2 User Interface Class
### 3.Data Design	
#### 3.1 Data Description	
### 4. HUMAN INTERFACE DESIGN	
# TABLE OF FİGURES
Figure 1: Class Diagram	

Figure 2: JSON object holds name/value pairs
	
Figure 3: CLI- Example Execution



# 1. INTRODUCTION
## 1.1 Purpose
The purpose of this document describes the details about how the software system will be structured of the project ‘Gesture Recognizer Strap using Motion Sensor’ to satisfy its requirements. This project aims to develop low-cost, multi-purpose control device. A wristband will be used as control device. This wristband will have a sensor named myAHRS+.This sensor is a combination of a gyroscope sensor, an accelerometer sensor, and a compass sensor.

The audience of this document is developers who wants to develop and use a wristband to catch movements and take the information related with the movements in the other environments such as UNITY 3D.
## 1.2 Scope
The scope of this projects includes the development of an software which has to be capable of :
* Data collection from sensors
* 	Detection of gestural information
* 	Saving the gestural information
* 	Comparison of 2 different gestural information
* 	Giving response to the user

Additionally, to develop an api for UNITY 3D is desirable but this is not a requirement.

The software has two different modes for the usage. These modes are training mode and recognition mode. In the training modes the movement will be introduced to the software and their information will be kept in the json objects. In recognition mode a movement will be recognized by the software due to sensor data and a comparison will be made with the training data. The software will decide if there is a match between a movement and the training data and give a response to the user.



## 1.3 Glossary
[![image](https://i.hizliresim.com/QpkJJV.png)](https://hizliresim.com/QpkJJV)
## 1.4 Overview
The second section of the document describes system architecture. It includes the methods and algorithms that will be used to develop this project. Also, it includes class diagram of the project and description of the functions. Third section includes data design and which structure will be used as database. Last chapter describes the user interface of the software. 
## 1.5 Reference Material
1. Jr., J. J. (1999). A Survey of Hand Posture and Gesture Recognition Techniques and Technology. 
1. 	JSON. (n.d.). Retrieved from http://www.json.org/.
1. 	Liu H., W. L. (2017). Gesture recognition for human-robot collaboration: A review. International Journal of Industrial Ergonomics.

# 2. SYSTEM ARCHITECTURE
## 2.1 Methodology for Gesture Recognition
The template matching method will be used for gesture recognition. This methodology contains two steps. In the first step a template will be created by collecting data values (the roll pitch yaw angles) from the sensor. The second step is to take data values sensor and compare them with the templates to find the template most closely matching the current data record.

Strength of this methodology:
* 	Simple technique 
* 	Accurate for small set of gestures
* Weaknesses of this methodology:
* 	Does not work well with large sets due to overlapping templates
* 	Harder to implement to gestures than postures
### 2.1.1 Creating a Template
The program will start to record data when it senses the movement. It will track the sensor values and when it detects a movement (change in sensor values), it assumes that the gesture to be recognized is started. In same way it tracks the sensor values and when it detects there are no movements anymore, it will assume that the gesture is finished. The limitation for recognizing a movement is mentioned in the SRS document of this project.

The template will be created in the training module. To creating the template every gesture must be performed more than once. The average raw data for each sensor will be calculated and stored as template.

Each gesture can take different time interval when every time they are performed. This situation makes harder to create a template, since similar sensor values performed at different times. The taking directly the average of the sensor values and store as template would be misleading. As a result of this operation the template could be irrelevant from the its gesture. So, in the recognition mode (testing) when the developer performs the gesture, it can not be recognized by comparing the template. To solve this problem, extrapolation method will be used in this project. The extrapolation is a way to make an estimation based on extending a known sequence of values beyond the area of certainly known.  In a general sense, to extrapolate is to infer something that is not explicitly stated from existing information. As an example, assuming a gesture is performed three different times and we have three different duration values as 0.7s, 0.6s and 0.45s. Each vector of this gesture will be extrapolated to 1 second and the template will be calculated (getting average of all) from these extrapolated vectors. There will be a time value of each gesture that holds the duration of the gesture. Moreover, these time value will be stored, and average will be added to the template. 
#### 2.1.1.1 Problems with Raw Data
The template matching methodology stores the raw sensor values in the templates. The raw sensor values are the yaw, pitch and roll angels. If you make your arm parallel to the ground and turn around yourself, the sensor values will be different for every direction, but the posture is not changed during this movement. Same thing is valid for the gestures. If you move your arm from left to the right the sensor values will be different according to your arms direction during in this time interval. This means after the training, you must find your exact training position including the direction to make your gesture recognize. One way to solve this problem is to store the angle differences not the angles (not the position.). Therefore, looking at the differences the movements is same or not same can be specified. Another way to solve this problem is to store the input values as a quaternion. Then make a calibration before each time you want to test the gestures. Thanks to this calibration, the system knows the angle difference between the data in the training mode and the data coming from the testing (input data) and the system can rotate the input data (testing data) and make a comparison between templates. 

### 2.1.2. Recognition
In the training, a set of templates will be stored for the gestures. In the recognition mode these templates will be compared with the data belongs the input gesture to be performed for testing. The closest data will be counted as a match. If the gesture data is not close the templates, then there will be no match and program returns negative output to the developer.
	
There are some different recognition techniques. One of them will be used.
#### 2.1.2.1. Comparison
A Boolean function returns the result of explicit comparison between each sensor value in the input data record and corresponding value of templates. The comparisons are often made with a range of values to improve the accuracy. This method has problems for too detailed measurement because of the range of the values. Since in this project there is no detailed movements, there wont be any problem to use this method.
#### 2.1.2.2. Distance Measurements
Another method for template comparing method is the distance measurement. In this method the distance between the input test data and the template data will be calculated. The lowest distance will be candidate for the recognized gesture. There must be a threshold value to avoid positive false recognition. There are 2 different ways to calculate distance first is to consider the sum of the absolute difference and second is to consider the sum of the squares. 
#### 2.1.2.3 Dynamic Time Warping 
Dynamic time warping algorithm is an optimal alignment algorithm for 2 sequences. It creates a cumulative distance matrix that warps the sequences in a non-linear way to match with each other. This algorithm has planned to use for this project at first but after the selection of template matching method with extrapolation, there is no need to use this algorithm. In literature there are some studies that the template matching method and dynamic time warping is used together for gesture recognition. Therefore, this algorithm kept as plan b and will be used in the case of comparison and distance measuring fails.
	 
## 2.2 Class Diagram
The class diagram of this project can be seen at figure 1. Basically, there are 2 classes for this project. One is the gesture object. It has its own data coming from sensor which are pitch roll and yaw angles. Since a gesture contains more than one posture, these variables will be an array to hold all different position of the arm in a gesture. The template of the gesture will be hold at featureVec variable. Also, Gesture has its own unique id to define itself. Moreover, there will be a class number which basically contains the identified gesture’s id number as class. Lastly making a gesture takes time. Therefore, gesture will have a time interval field which named as duration. Developer is the actor of the project. The capabilities of developer is given in the user interface class. The relationship between these 2 class is association.

[![image](https://i.hizliresim.com/1G92rB.png)](https://hizliresim.com/1G92rB)

Figure 1: Class Diagram

## 2.3 Decomposition Description
### 2.3.1 Gesture Class
The function of the gesture class is mentioned below
* Detect: This function is responsible for creating template. It takes gesture and returns double array.
* Compare: This function is responsible to classify the gestures by making a comparison somehow between the input data and the templates. It takes testing gesture as input and returns a integer value related with the template.
* SaveGest: This function is responsible to store the data related with the gesture. It takes gesture as an input and returns a Boolean to show the operation is successful or not.



### 2.3.2 User Interface Class
The function of the user interface class is mentioned below.
* 	AddGesture: This function is responsible to add gesture in the training. Therefore, it takes an gesture as a parameter and returns Boolean.0 shows the operation is not successful and 1 shows the operation is successful.
* 	TestGesture: This function is responsible to recognition of the gesture. Takes an input gesture and find outs if one the templates match with it. It returns a true (1) if there is a match. 
* 	DeleteGesture: This function is responsible to delete gestures. Therefore, it takes an gesture as a parameter and returns Boolean.0 shows the operation is not successful and 1 shows the operation is successful.
* 	IntıalizeApi: This function is responsible to initialize the api .
* 	TerminateApi: This function is responsible to terminate the api.

# 3.DATA DESIGN
## 3.1 Data Description
All gestural information including raw data coming from the sensors and template will be held into the gesture object. In the training, some of the gestures must be defined to the system. They could be stored as permanently. Therefore, there will be a database to hold gesture objects in the training. On the other hand, the gestures for using testing won’t be stored in the database.

Since there is no complicated structure that need to be store, there won’t be needed to use a real database like sql. It will be a proper to use JSON objects as simpler solution. JSON is a lightweight data-interchange format. It is easy to read and write. The text format of the JSON is independent of the language that will be used. 
In the JSON object will include a set of name/value pairs can be seen in figure 2 given down below. The name value will be a number and the value will be a gesture object for this project. They will be holded like this in the JSON object: 

{1: Gesture_object1, 2:Gesture_object2, …..} 

 [![image](https://i.hizliresim.com/MaOV1a.png)](https://hizliresim.com/MaOV1a)

Figure 2:JSON object holds name/value pairs

There are a lot of C/C++ library to use for read from/write to the JSON objects. In this project one of the libraries given down below will be used:
	* Frozen
* 	Ujson4c
* 	Nxjson
* 	Jsmn
* 	Jannson
* 	cJSON
* 	JSONSL
# 4. HUMAN INTERFACE DESIGN
## 4.1 Overview of User Interface
There will be no graphical user interface. This project will have only command line interface. In windows the directory of a file has to be written to command line for execution of the file. Therefore, to execute this program you should write its directory. The program takes 2 parameters that can be seen from the given figure below. The first parameter is the mode name. Second parameter is the port of computer which communicates with the sensor. If one of these parameters are invalid or if user enters less than 2 parameter, program would give an error.

[![image](https://i.hizliresim.com/PlA53O.png)](https://hizliresim.com/PlA53O)

Figure 3: CLI- Example Execution

