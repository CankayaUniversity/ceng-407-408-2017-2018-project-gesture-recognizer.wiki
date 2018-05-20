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
![nXR6A.png](https://i.imgyukle.com/2018/05/20/nXR6A.png)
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
The training modes starts with the recording data when a movement is sensed by the sensor. Sensor values is tracked by the program and when program detects a movement (change in acceleration), it assumes that the gesture is started. The detection of the movement is calculated from this formula given below:
![nXyVG.png](https://i.imgyukle.com/2018/05/20/nXyVG.png)

If the mg>0.25, then the program assumes the gesture has just started. The value of comparison is picked as 0.25 due to experiments.

 In same way program tracks the sensor values and when it detects there are no movements for 3 seconds, it assumes that the gesture is finished. A maximum gesture time is specified as one minute. Even there is longer gestures is tried to make by the user, program will record the first 60 seconds of it. The other limitation for recognizing a movement is mentioned in the SRS document of this project.

The template will be created in the training module. To creating the template every gesture must be performed 5 times. The template is hold in an array with the size of 120.Each accelerometer data and angle data take 20 size part of the array. The time value is planned to the hold in the feature vector but due to the dominant acceleration values, it’s not needed.

The structure of the template can be seen in the figure given below:
![njbm6.png](https://i.imgyukle.com/2018/05/20/njbm6.png)

Figure 1 Structure of the feature vector

Each gesture can take different time interval when every time they are performed. This situation makes harder to create a template, since similar sensor values performed at different times. The taking directly the average of the sensor values and store as template would be misleading. Because of this operation the template could be irrelevant from the its gesture. So, in the recognition mode (testing) when the developer performs the gesture, it can not be recognized by comparing the template. To solve this problem, a linear extrapolation method is used in this project. The extrapolation is a way to make an estimation based on extending a known sequence of values beyond the area of certainly known.  In a general sense, to extrapolate is to infer something that is not explicitly stated from existing information. As an example, assuming a gesture is performed three different times and we have three different duration values as 0.7s, 0.6s and 0.45s. Each vector of this gesture will be extrapolated to 1 second and the template will be calculated (getting average of all) from these extrapolated vectors. 

#### 2.1.1.1 Problems with Raw Data
The template matching methodology stores the raw sensor values in the templates. The raw sensor values are Euler angles and the acceleration values. If you make your arm parallel to the ground and turn around yourself, the sensor values will be different for every direction, but the posture is not changed during this movement. Same thing is valid for the gestures. If you move your arm from left to the right the sensor values will be different according to your arms direction during in this time interval. This means after the training, you must find your exact training position including the direction to make your gesture recognize. One way to solve this problem is to store the angle differences not the angles (not the position.). Therefore, looking at the differences the movements is same or not same can be specified. Another way to solve this problem is to make a calibration for one time, accepting there as zero point, and assuming like every gesture started from the calibration point. The system knows the angle difference between the data in the training mode and the data coming from the testing (input data) and the system can rotate the input data (testing data) and make a comparison between templates. Since the taking angle differences didn’t give the expected good results, the calibration methodology is used in the project.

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

[![nj46p.png](https://i.imgyukle.com/2018/05/20/nj46p.png)](https://imgyukle.com/i/nj46p)

Figure 2: Class Diagram

## 2.3 Decomposition Description
### 2.3.1 Gesture Class
The function of the gesture class is mentioned below
* __Detect__: This function is responsible for creating template. 
* __Compare__: This function is responsible to classify the gestures by making a comparison somehow between the input data and the templates. 
* __SaveGest__: This function is responsible to store the data related with the gesture. It returns a Boolean to show the operation is successful or not.
* __calcDistance__: According to the gesture samples from training calculates a distance threshold value to the feature vector. It takes the gesture sample as input and returns the calculated distance as float.
*  __getId__: It returns the id of the gesture
* __Lin_intra__: This function is responsible from the linear interpolation. It takes a sample gestures and fit it to array with 60 sizes.
* __Pow_sqr__: Takes an array. Takes all the elements square of the array and add them. Lastly it takes the square root of the total value and return it.
* __Norm__: This function is responsible for the normalization.

### 2.3.2 User Interface Class
The function of the user interface class is mentioned below.
* __AddGesture__: This function is responsible to add gesture in the training. Therefore, it takes an gesture as a parameter and returns Boolean.0 shows the operation is not successful and 1 shows the operation is successful.
* __TestGesture__: This function is responsible to recognition of the gesture. Takes an input gesture and find outs if one the templates match with it. It returns a true (1) if there is a match. 
* __DeleteGesture__: This function is responsible to delete gestures. Therefore, it takes an gesture as a parameter and returns Boolean.0 shows the operation is not successful and 1 shows the operation is successful.
### Sensor Class
The function of the sensor class is mentioned below:
* __Anglediff__: This function is responsible to take the angle difference to record values. The angle differences is taken so all gestures can be assumed at the started from the calibration point. This function takes 2 float number and return the difference of those 2 numbers as float.
* __Syn_read_Ascii__: This function is responsible to recording acceleration and Euler angle data for the gestures at most 60 seconds. It returns the count number of the recorded data. 
* __Calibration__: This function is responsible to taking calibration values.



# 3.DATA DESIGN
## 3.1 Data Description
All gestural information including raw data coming from the sensors and template will be held into the gesture object. In the training, some of the gestures must be defined to the system. They could be stored as permanently. Therefore, there will be a database to hold gesture objects in the training. On the other hand, the gestures for using testing won’t be stored in the database.

 Since there is no complicated structure that need to be store, there won’t be needed to use a real database like sql. It will be a proper to use JSON objects as simpler solution. JSON is a lightweight data-interchange format. It is easy to read and write. The text format of the JSON is independent of the language that will be used. 

The JSON object includes a set of name/value pairs can be seen in figure 2 given down below. The name value is the Gesture_ idNumber and the value will be a gesture object for this project. They are holded like this in the JSON object: 
{Gesture_1: Gesture_object1, Gesture_2: Gesture_object2, …..} 

 ![njdUj.png](https://i.imgyukle.com/2018/05/20/njdUj.png)

Figure 3:JSON object holds name/value pairs

Also calibration values, count of the current gesture in json object and deleted gesture count is holded in some other json file to detect the available first id number.
	There are a lot of C/C++ library to use for reading from/write to the JSON objects. The nlohmann’s json library is picked and used for the project. 

# 4. HUMAN INTERFACE DESIGN
## 4.1 Overview of User Interface
This application uses command line interface. To run this application, the user should open the command line interface. Move to the directory that includes the application or user can enter the directory as path.

Application takes tree parameter:
* Path
* Method name
* The Serial Port of the sensor


Path can be the full directory or the name of application if the current directory is the one that has the application.
Method name can be train , test and delete.

The serial port name will be something like COM3, COM4, COM5.User should check the serial port every time he/she connects sensor to the computer. It can be checked from Computer Management >> Device Manager >> Ports >> Usb Serial Device(Port name is written here) in Windows 10.

An example usage given below:

![nXEvH.png](https://i.imgyukle.com/2018/05/20/nXEvH.png)

Figure 4: CLI- Example Execution

According to the mode that user enter before running the application, application will make different operations. If the application is run for the first time, in the train mode it will make an calibration and user will record train gestures. In test mode user made a gesture and system will compare if its exist between the recorded gesture. Delete mode requires the id number of the gesture which is wanted to be deleted. If user enters and invalid number, program gives error. If the gesture with the id number exist, it will be deleted.
