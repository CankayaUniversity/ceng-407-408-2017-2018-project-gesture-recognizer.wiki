##  Table of Contents


### 1.	INTRODUCTION	
####  1.1	Version Control	
#### 1.2	Overview	
#### 1.3	Scope	
#### 1.4	Terminology	
### 2.	FEATURES TO BE TESTED	
#### 2.1	Training Mode (TM)	
#### 2.2	Gesture Testing Mode (GTM)	
#### 2.3	API	
#### 2.4	CLI	
### 3.	FEATURES NOT TO BE TESTED	
### 4.	ITEM PASS/FAIL CRITERIA	
#### 4.1	Exit Criteria	
### 5.	REFERENCES	
### 6.	TEST DESIGN SPECIFICATIONS	
#### 6.1	Training Mode	
##### 6.1.1 Subfeatures to be tested	
##### 6.1.2 Test Cases	
#### 6.2	Gesture Testing Mode	
##### 6.2.1 Subfeatures to be tested	
##### 6.2.2 Test Cases	
#### 6.3	API	
##### 6.3.1 Subfeatures to be tested	
#### 6.3.2 Test Cases	
#### 6.4	CLI	
##### 6.4.1 Subfeatures to be tested	
##### 6.4.2 Test Cases	
### 7.	Detailed Test Cases	
#### 7.1	TM.CG.01	
#### 7.2	TM.EFV.01	
#### 7.3	TM.SG.01	
#### 7.4	TM.SG.02	
#### 7.5	TM.DG.01	
#### 7.6	GTM.CG.01	
#### 7.7	GTM.CG.02	
#### 7.8	GTM.CoG.01	
#### 7.9	GTM.SR.01	
#### 7.10	GTM.SR.02	
#### 7.11	GTM.NTD.02	
#### 7.12	API.I.01	
#### 7.13	API.I.02	
#### 7.14	API.T.01	
#### 7.15	API.T.02	
#### 7.16	CLI.EP.01	
#### 7.17	CLI.EP.02	
#### 7.18	CLI.EP.03	

# 1.	INTRODUCTION
## 1.1 	Version Control
[![image](https://i.resimyukle.xyz/JBaQdc.png)](https://resimyukle.xyz/resim/JBaQdc)
		
		

## 1.2 	Overview
All of the requirements which was specified in the srs document [1] will be tested.
## 1.3 	Scope
This document includes the test plan of use cases, test design specification and test cases corresponding to the test plan.

## 1.4 	Terminology

[![image](https://i.resimyukle.xyz/aIWbUJ.png)](https://resimyukle.xyz/resim/aIWbUJ)

# 2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
## 2.1 	Training Mode (TM)
In the training, main purpose is to take the raw values from sensor, then extracting features and lastly saving features to a JSON object. The capability of the meeting with these requirements will be tested.
## 2.2 	Gesture Testing Mode (GTM)
In the testing mode, main purpose is to create a new gesture by taking input from sensor and comparing it with the ones in training mode, to detect if this gesture is done before or not. So basically the comparison will be tested between gestures.
## 2.3 	API
Since there will be a api between the gesture recognition program and Unity 3d, the api should be tested.

## 2.4 	CLI
This project requires a simple command line interface which takes 2 arguments from user when the program is run. Also, CLI should return required output for action of the developer. The cli will be tested to be sure it works right.

# 3.	FEATURES NOT TO BE TESTED
The input which is taken from the sensor won’t be tested. Although these raw data will be used and has big importance for the project, the testing the sensor values is not in the projects scopes.
# 4.	ITEM PASS/FAIL CRITERIA
This section describes the general rule to use to decide when a test case passes and when it fails.
## 4.1 	Exit Criteria
The product will be considered as successful under these conditions :

* For training mode and CLI features : 
* *  100%of the test cases are executed.
* * 90%of the test cases passed.

* For testing mode and API features:
* *	100% of the test cases are executed.
* *	80% of the test cases passed.
*	All high and medium priority test cases passed.

# 5.	REFERENCES
[1] Gesture Recognizer Strap using Motion Sensor SRS V1.0, November 20, 2017 



# 6.	TEST DESIGN SPECIFICATIONS
## 6.1 	Training Mode
### 6.1.1 Subfeatures to be tested
#### 6.1.1.1	Create a Gesture(TM.CG)
User should be able to create a gesture by entering the train mode. The program should be able to detect start and end of the gesture correctly.
#### 6.1.1.2	Extracting Feature Vector(TM.EFV)
Program should be able to take sensor values 5 times at the training and creating a feature vector from them.
#### 6.1.1.3	Save Gesture(TM.SG)
After a gesture is created by the user, program saves the gesture in to a JSON object automatically.

#### 6.1.1.4	Delete Gesture(TM.DG)
User should be able to delete a gesture that is created before.
### 6.1.2 Test Cases
Here list all the related test cases for this feature
[![image](https://i.resimyukle.xyz/cC79zK.png)](https://resimyukle.xyz/resim/cC79zK)
## 6.2 	Gesture Testing Mode

### 6.2.1 Subfeatures to be tested
#### 6.2.1.1	Create a Gesture(GTM.CG)
For testing user should make a gesture. These gestures and the other gesture created by different constructor (with different parameters) so creation of gesture should be tested in also testing mode.

For unsuccessful creation case:
***

If the user makes a gesture which has duration more than 1 minute(current value on the code) , the all of the data can not be recorded. Therefore the program should recognize this and give a warning about it.
#### 6.2.1.2	Compare Gestures (GTM.CoG)
Program should be able to compare with the gesture which is newly created with the ones saved in JSON object.

#### 6.2.1.3	Show the Results (GTM.SR)
User should be able to see the result of testing after enters a gesture 

#### 6.2.1.4	No Training Data Case (GTM.NTD)
If there is no gesture has created at the training mode before and user pick the testing mode immediately, since there is no gesture recorded in JSON object, program should give an error about it.

### 6.2.2 Test Cases
Here list all the related test cases for this feature

[![image](https://i.resimyukle.xyz/WbBCfG.png)](https://resimyukle.xyz/resim/WbBCfG)


## 6.3 	API
### 6.3.1 Subfeatures to be tested
#### 6.3.1.1	Initialize the API (I)
User should be able to initialize api between unity 3d and the program by entering the init parameter at the start of the program.
#### 6.3.1.2	Terminate the API (T)
User should be able to terminate api between unit 3d and program, after initializing an api by entering the terminate command.

### 6.3.2 Test Cases
Here list all the related test cases for this feature

[![image](https://i.resimyukle.xyz/dKK6ML.png)](https://resimyukle.xyz/resim/dKK6ML)

## 6.4 	CLI
### 6.4.1 Subfeatures to be tested
#### 6.4.1.1	Execute the Program (CLI.EP)
User opens the clı. User writes the place of the program at the computer and should add at least  2 valid parameter. One is the port that sensor is connected by to the computer and the other must be a mode name.



For failure case:
***

If user write the right place of the program (means that computer finds the program and try to execute it ) but enters less than 2 parameters ,program should give an error about it. 


### 6.4.2 Test Cases
Here list all the related test cases for this feature
[![image](https://i.resimyukle.xyz/85NyJU.png)](https://resimyukle.xyz/resim/85NyJU)
# 7.	DETAILED TEST CASES
## 7.1 	TM.CG.01
[![image](https://i.resimyukle.xyz/8K1K1c.png)](https://resimyukle.xyz/resim/8K1K1c)
## 7.2 	TM.EFV.01
[![image](https://i.resimyukle.xyz/Jx9ebL.png)](https://resimyukle.xyz/resim/Jx9ebL)
## 7.3 	TM.SG.01
[![image](https://i.resimyukle.xyz/7NTbbe.png)](https://resimyukle.xyz/resim/7NTbbe)
## 7.4 	TM.SG.02
[![image](https://i.resimyukle.xyz/z9z438.png)](https://resimyukle.xyz/resim/z9z438)
## 7.5 	TM.DG.01
[![image](https://i.resimyukle.xyz/B4PfAH.png)](https://resimyukle.xyz/resim/B4PfAH)
## 7.6 	GTM.CG.01
[![image](https://i.resimyukle.xyz/98IPdf.png)](https://resimyukle.xyz/resim/98IPdf)
## 7.7 	GTM.CG.02
[![image](https://i.resimyukle.xyz/NcVP68.png)](https://resimyukle.xyz/resim/NcVP68)
## 7.8 	GTM.CoG.01
[![image](https://i.resimyukle.xyz/x3cNeW.png)](https://resimyukle.xyz/resim/x3cNeW)
## 7.9 	GTM.SR.01
[![image](https://i.resimyukle.xyz/KzG3US.png)](https://resimyukle.xyz/resim/KzG3US)
## 7.10 	GTM.SR.02
[![image](https://i.resimyukle.xyz/fM0fCI.png)](https://resimyukle.xyz/resim/fM0fCI)
## 7.11 	GTM.NTD.02
[![image](https://i.resimyukle.xyz/5OHBef.png)](https://resimyukle.xyz/resim/5OHBef)
## 7.12 	API.I.01
[![image](https://i.resimyukle.xyz/19S8TN.png)](https://resimyukle.xyz/resim/19S8TN)
## 7.13 	API.I.02
[![image](https://i.resimyukle.xyz/04BNdT.png)](https://resimyukle.xyz/resim/04BNdT)
## 7.14 	API.T.01
[![image](https://i.resimyukle.xyz/TNSyB8.png)](https://resimyukle.xyz/resim/TNSyB8)
## 7.15 	API.T.02
[![image](https://i.resimyukle.xyz/NULW9M.png)](https://resimyukle.xyz/resim/NULW9M)
## 7.16 	CLI.EP.01
[![image](https://i.resimyukle.xyz/VH3UJK.png)](https://resimyukle.xyz/resim/VH3UJK)
## 7.17 	CLI.EP.02
[![image](https://i.resimyukle.xyz/VS7AUG.png)](https://resimyukle.xyz/resim/VS7AUG)
## 7.18 	CLI.EP.03
[![image](https://i.resimyukle.xyz/8H5fRV.png)](https://resimyukle.xyz/resim/8H5fRV)