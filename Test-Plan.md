# **Adroit System for Online Time Table and Announcement**

Timur ATİLA c1311006@student.cankaya.edu.tr

Özlem KILIÇ c1311030@student.cankaya.edu.tr

Hatice Nazlı KUŞ c1311037@student.cankaya.edu.tr

Utku KILAVUZ c1411031@student.cankaya.edu.tr

# 1.	INTRODUCTION
## 1.1 	Version Control
![](https://image.ibb.co/faYbhx/00.png)
		
		

## 1.2 	Overview
The functions of Adroit System for Online Time Table and Announcement Project’s users which are admins, teachers and students will be tested. These functions have already been determined in the software requirements specification document.
## 1.3 	Scope
This document encapsulates the test plan of the use cases and functions, test design specifications and the test cases correspond to test plan.

## 1.4 	Terminology

![](https://image.ibb.co/jfOsNx/001.png)

# 2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.

## 2.1 	Graphical User Interface (GUI)
In this project, graphical user interface (GUI) is divided into three parts which are touchscreen, mobile application and website. Every GUI component has smaller parts in it that will be tested such as buttons, textboxes, labels etc.

## 2.2 	Mobile Application (MA) 
Mobile application will be developed for teachers. Mobile application includes login panel, email panel, announcement panel and timetable panel. It will be expected from teachers that they will successfully login to their account, change their timetable, publish an announcement, check their emails and logout.

## 2.3 	Website (WS)
Website will be developed for teachers and admins. Website includes login panel, email panel, announcement panel and timetable panel for teachers. Also, admins can use login panel, verify panel and add a teacher panel. It will be expected from teachers that they will successfully login to their account, change their timetable, publish an announcement, check their emails, logout and will be expected from admins that they will successfully login to their account, add a teacher to the database, verify the device and logout.

# 3.	ITEM PASS/FAIL CRITERIA
## 3.1 	Exit Criteria
•	100% of the test cases are executed

•	95% of the test cases passed

•	All High and Medium Priority test cases passed

# 4.	REFERENCES
[1]. GitHub. (2018). Software Design Document. [online] Available at: https://github.com/CankayaUniversity/ceng-407-408-project-adroit-system-for-online-time-table-and-announcement/wiki/Software-Design-Document [Accessed 6 Mar. 2018].

[2]. GitHub. (2018). Software Requirements Specification Document. [online] Available at: https://github.com/CankayaUniversity/ceng-407-408-project-adroit-system-for-online-time-table-and-announcement/wiki/Software-Requirements-Specification [Accessed 6 Mar. 2018].
 
# 5.	TEST DESIGN SPECIFICATIONS
## 5.1 	Graphical User Interface (GUI)
### 5.1.1 Sub features to be tested
#### 5.1.1.1	Right Arrow Button on Touchscreen (GUI.R_BTN)
Students can navigate between the pages by using right arrow button.
#### 5.1.1.2	Left Arrow Button on Touchscreen (GUI.L_BTN)
Students can navigate between the pages by using left arrow button.
#### 5.1.1.3	Timetable Panel on Touchscreen (GUI.TP_TS)
Timetable of the teacher will be displayed to the students on the main page of the touchscreen. 
#### 5.1.1.4	Email Panel on Touchscreen (GUI.EP_TS)
Students can send an email to the teacher by selecting a template message and typing in their email address.
#### 5.1.1.5	Announcement Panel on Touchscreen (GUI.AP_TS)
Announcements published by the teacher will be displayed to the students on announcement panel.
#### 5.1.1.6	Login Button on Website (GUI.LGN_BTN_WS)
Admins and teachers have to login to the system by entering email and password for performing various actions by clicking login button.
#### 5.1.1.7	Check Email Button on Website (GUI.EM_BTN_WS)
Teachers can go to check emails page by clicking the check email button.
#### 5.1.1.8	Publish Announcement Button on Website (GUI.PA_BTN_WS)
Teachers can go to publish announcement page by clicking publish announcement button.
#### 5.1.1.9	Edit Timetable Button on Website (GUI.ET_BTN_WS)
Teachers can go to edit timetable page by clicking edit timetable button.
#### 5.1.1.10	Logout Button on Website (GUI.LG_BTN_WS)
Admins and Teachers can logout from the system by clicking logout button.
#### 5.1.1.11	Verify the Device Button on Website (GUI.VD_BTN_WS)
Admins can go to verify the device page by clicking verify the device button.
#### 5.1.1.12	Add a Teacher Button on Website (GUI.AT_BTN_WS)
Admins can go to add a teacher page by clicking add a teacher button.
#### 5.1.1.13	Login Button on Mobile Application (GUI.LGN_BTN_MA)
Teachers have to login to the system by entering email and password for performing various actions by clicking login button.
#### 5.1.1.14	Check Email Button on Mobile Application (GUI.EM_BTN_MA)
Teachers can go to check email page by clicking the check email button.
#### 5.1.1.15	Publish Announcement Button on Mobile Application (GUI.PA_BTN_MA)
Teachers can go to publish announcement page by clicking publish announcement button.
#### 5.1.1.16	Edit Timetable Button on Mobile Application (GUI.CT_BTN_MA)
Teachers can edit timetable page by clicking edit timetable button.
#### 5.1.1.17	Logout Button on Mobile Application (GUI.LG_BTN_MA)
Teachers can logout from the system by clicking logout button.

### 5.1.2 Test Cases

![](https://image.ibb.co/eRpk9c/1.png)
![](https://image.ibb.co/g0EfaH/Ekran_Al_nt_s2.png)
![](https://image.ibb.co/h53TUc/Ekran_Al_nt_s_3.png)
![](https://image.ibb.co/fFByUc/Ekran_Al_nt_s4.png)
![](https://image.ibb.co/fOH59c/Ekran_Al_nt5_s.png)

## 5.2 	Mobile Application (MA) 
### 5.2.1 Sub features to be tested
#### 5.2.1.1	Login (MA.LGN)
When entering the system, login page will appear. To access further features login operation must be successful.
#### 5.2.1.2	Email (MA.EM)
The name of the sender, time sent and the content of the email will be displayed to the teacher. Also, teachers can send replies to those emails. 
#### 5.2.1.3	Announcement (MA.AN)
Teachers can see all the announcements publish before and publish a new one.
#### 5.2.1.4	Timetable (MA.TT)
Teachers can see their current time table and make changes on it.
### 5.2.2 Test Cases

![](https://image.ibb.co/b5G42x/6.png)
![](https://image.ibb.co/dtk8Uc/7.png)

## 5.3 	Website (WS)
### 5.3.1 Sub features to be tested
#### 5.3.1.1	Login (WS.LGN)
When entering the system, login page will appear. To access further features login operation must be successful.
#### 5.3.1.2	Email (WS.EM)
The name of the sender, time sent and the content of the email will be displayed to the teacher. Also, teachers can send replies to those emails. 
#### 5.3.1.3	Announcement (WS.AN)
Teachers can see all the announcements publish before and publish a new one.
#### 5.3.1.4	Timetable (WS.TT)
Teachers can see their current time table and make changes on it.
#### 5.3.1.5	Add a Teacher (WS.AT)
Admins can add a teacher to the database for a device usage. 
#### 5.3.1.6	Verify the Device (WS.VD)
Admins can verify a newly registered device. 

### 5.3.2 Test Cases

![](https://image.ibb.co/f5T6FH/8.png)
![](https://image.ibb.co/kObtvH/9.png)

## 5.4 	Connection (CNC)
### 5.4.1 Sub features to be tested
#### 5.4.1.1	Database (CNC.DB)
To get certain information, database connection must be enabled.
#### 5.4.1.2	Web Server (CNC.WSVR)
To enable real time communication, connection to a web server with a protocol must be enabled.

![](https://image.ibb.co/kc92pc/10.png)

## 5.5 	Equipment (EQ)
### 5.5.1 Sub features to be tested
#### 5.5.1.1	Motion Sensor (EQ.MS)
The device will get into sleep mode when there is no one in front of it and it will start to operate if someone comes in front of it.
#### 5.5.1.2	Camera (EQ.CMR)
When someone chooses to send an email to the teacher, the camera will take the picture of him/her.

![](https://image.ibb.co/e68v9c/12.png)
# 6.	Detailed Test Cases
## 6.1 	GUI.R_BTN.01
![](https://image.ibb.co/fyWU2x/13.png)

## 6.2 	GUI.L_BTN.01
![](https://image.ibb.co/gPF09c/14.png)
## 6.3 	GUI.TP_TS.01
![](https://image.ibb.co/mfQNNx/15.png)
## 6.4 	GUI.EP_TS.01
![](https://image.ibb.co/ds3WFH/16.png)
## 6.5 	GUI.EP_TS.02
![](https://image.ibb.co/jom7pc/17.png)
## 6.6 	GUI.EP_TS.03
![](https://image.ibb.co/eTjGhx/18.png)
## 6.7 	GUI.AP_TS.01
![](https://image.ibb.co/kOme2x/19.png)
## 6.8 	GUI. LGN_BTN_WS.01
![](https://image.ibb.co/fObOUc/20.png)
## 6.9 	GUI. EM_BTN_WS.01
![](https://image.ibb.co/k19MFH/21.png)
## 6.10 	GUI.PA_BTN_WS.01

TC_ID	GUI.PA_BTN_WS.01
Purpose	Publish Announcements Page is opened on the website.
Requirements	4.1.1
Priority	High.
Estimated Time Needed	5 Seconds.
Dependency	The teacher is logged in to the system. 
Setup	The user homepage on the website is prepared.
Procedure		[A01] Login to the system.
	            [A02] Click the “Publish Announcements” Button.
		[V01] Observe that the Publish Announcements Page is appearing correctly.
Cleanup	Go back to user homepage.

6.11 	GUI. ET_BTN_WS.01

TC_ID	GUI. ET_BTN_WS.01
Purpose	Edit Timetable Page is opened on the website.
Requirements	4.1.1
Priority	High.
Estimated Time Needed	5 Seconds.
Dependency	The teacher is logged in to the system. 
Setup	The user homepage on the website is prepared.
Procedure		[A01] Login to the system.
	            [A02] Click the “Edit Timetable” Button.
		[V01] Observe that the Edit Timetable Page is appearing correctly.
Cleanup	Go back to user homepage.

6.12 	GUI. LG_BTN_WS.01

TC_ID	GUI. LG_BTN_WS.01
Purpose	Logout Page is opened on the website.
Requirements	4.1.1
Priority	Low.
Estimated Time Needed	2 Seconds.
Dependency	The teacher is logged in to the system. 
Setup	The user homepage on the website is prepared.
Procedure		[A01] Login to the system.
	            [A02] Click the “Logout” Button.
		[V01] Observe that the Home Page is appearing correctly.
Cleanup	-


6.13 	GUI. VD_BTN_WS.01

TC_ID	GUI. VD_BTN_WS.01
Purpose	Verify the Device Page is opened on the website.
Requirements	4.1.1
Priority	High.
Estimated Time Needed	5 Seconds.
Dependency	The admin is logged in to the system. 
Setup	The admin homepage on the website is prepared.
Procedure		[A01] Login to the system.
	            [A02] Click the “Verify the Device” Button.
		[V01] Observe that the Verify the Device Page is appearing correctly.
Cleanup	Go back to admin homepage.

6.14 	GUI. AT_BTN_WS.01

TC_ID	GUI. AT_BTN_WS.01
Purpose	Add a Teacher Page is opened on the website.
Requirements	4.1.1
Priority	High.
Estimated Time Needed	5 Seconds.
Dependency	The admin is logged in to the system. 
Setup	The admin homepage on the website is prepared.
Procedure		[A01] Login to the system.
	            [A02] Click the “Add a Teacher” Button.
		[V01] Observe that the Add a Teacher Page is appearing correctly.
Cleanup	Go back to admin homepage.

6.15 	GUI. LGN_BTN_MA.01

TC_ID	GUI. LGN_BTN_MA.01
Purpose	Email and password textboxes are displayed on the mobile application to the teacher.
Requirements	4.1.2
Priority	High.
Estimated Time Needed	2 Seconds.
Dependency	The application has been started.
Setup	The login page on the mobile application is prepared.
Procedure		[A01] Download the mobile application.
	            [A02] Open the mobile application.
	            [A03] Click the “Login” Button.
		[V01] Observe that the login page is appearing correctly.
Cleanup	Go back to homepage.



6.16 	GUI. EM_BTN_MA.01

TC_ID	GUI. EM_BTN_MA.01
Purpose	Email interface is opened on the mobile application.
Requirements	4.1.2
Priority	High.
Estimated Time Needed	2 Seconds.
Dependency	The teacher is logged in to the mobile application.
Setup	The user homepage on the mobile application is prepared.
Procedure		[A01] Login to the mobile application.
	            [A02] Click the “Check Email” Button.
		[V01] Observe that the Email interface is appearing correctly.
Cleanup	Go back to user homepage.

6.17 	GUI. PA_BTN_MA.01

TC_ID	GUI. PA_BTN_MA.01
Purpose	Publish Announcements interface is opened on the mobile application.
Requirements	4.1.2
Priority	High.
Estimated Time Needed	2 Seconds.
Dependency	The teacher is logged in to the mobile application.
Setup	The user homepage on the mobile application is prepared.
Procedure		[A01] Login to the mobile application.
	            [A02] Click the “Publish Announcements” Button.
		[V01] Observe that the Publish Announcements interface is appearing correctly.
Cleanup	Go back to user homepage.












6.18 	GUI. ET_BTN_MA.01

TC_ID	GUI. ET_BTN_MA.01
Purpose	Edit Timetable interface is opened on the mobile application.
Requirements	4.1.2
Priority	High.
Estimated Time Needed	2 Seconds.
Dependency	The teacher is logged in to the mobile application. 
Setup	The user homepage on the mobile application is prepared.
Procedure		[A01] Login to the system.
	            [A02] Click the “Edit Timetable” Button.
		[V01] Observe that the Edit Timetable interface is appearing correctly.
Cleanup	Go back to user homepage.
6.19 	GUI. LG_BTN_MA.01

TC_ID	GUI. LG_BTN_MA.01
Purpose	Logout interface is opened on the mobile application.
Requirements	4.1.2
Priority	Low.
Estimated Time Needed	2 Seconds.
Dependency	The teacher is logged in to the system. 
Setup	The user homepage on the mobile application is prepared.
Procedure		[A01] Login to the system.
	            [A02] Click the “Logout” Button.
		[V01] Observe that the Home Page is appearing correctly.
Cleanup	-


6.20 	MA.LGN.01

TC_ID	MA.LGN.01
Purpose	Enter valid email address and password.
Requirements	4.1.2
Priority	Low.
Estimated Time Needed	5 Seconds.
Dependency	Login button is clicked.
Setup	The Login interface is prepared.
Procedure		[A01] Enter an email address.
	            [A02] Enter a password.
	            [A03] Click the Login Button.
		[V01] Observe that the user homepage is appearing correctly.
Cleanup	Go back to homepage.


6.21 	MA.LGN.02


TC_ID	MA.LGN.02
Purpose	Enter valid password and invalid email address.
Requirements	4.1.2
Priority	Low.
Estimated Time Needed	5 Seconds.
Dependency	Login button is clicked.
Setup	The Login interface is prepared.
Procedure		[A01] Enter an email address.
	            [A02] Enter a password.
	            [A03] Click the Login Button.
		[V01] Observe that the warning message has been displayed.
Cleanup	Go back to homepage.

6.22 	MA.LGN.03
	
TC_ID	MA.LGN.03
Purpose	Enter invalid password and valid email address.
Requirements	4.1.2
Priority	Low.
Estimated Time Needed	5 Seconds.
Dependency	Login button is clicked.
Setup	The Login interface is prepared.
Procedure		[A01] Enter an email address.
	            [A02] Enter a password.
	            [A03] Click the Login Button.
		[V01] Observe that the warning message has been displayed.
Cleanup	Go back to homepage.


6.23 	MA.LGN.04
	
TC_ID	MA.LGN.04
Purpose	Enter invalid password and invalid email address.
Requirements	4.1.2
Priority	Low.
Estimated Time Needed	5 Seconds.
Dependency	Login button is clicked.
Setup	The Login interface is prepared.
Procedure		[A01] Enter an email address.
	            [A02] Enter a password.
	            [A03] Click the Login Button.
		[V01] Observe that the warning message has been displayed.
Cleanup	Go back to homepage.

6.24 	MA.EM.01

TC_ID	MA.EM.01
Purpose	All emails are displayed with the time sent, name of the sender and their content.
Requirements	4.1.2
Priority	High.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the mobile application.
Setup	The Email interface is prepared.
Procedure		[A01] Click the “Check Email” button on the user homepage.
		[V01] Observe that the all emails are appearing correctly.
Cleanup	Go back to user homepage.

6.25 	MA.AN.01

TC_ID	MA.AN.01
Purpose	All the published announcements with their dates are displayed.
Requirements	4.1.2
Priority	Medium.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the mobile application.
Setup	The Publish Announcement interface is prepared.
Procedure		[A01] Click the “Publish Announcement” button on the user homepage.
	            [A02] Click the “All Announcements” button.
		[V01] Observe that the all announcements are appearing correctly.
Cleanup	Go back to user homepage.

6.26 	MA.AN.02

TC_ID	MA.AN.02
Purpose	By using the textbox and the button, a new announcement is published.
Requirements	4.1.2
Priority	Medium.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the mobile application.
Setup	The Announcement interface is prepared.
Procedure		[A01] Click the “Publish Announcement” button on the user homepage.
	            [A02] Click the “Publish a New Announcement” button.
		[V01] Observe that the all announcements are appearing correctly.
Cleanup	Go back to user homepage.

6.27 	MA.TT.01

TC_ID	MA.TT.01
Purpose	Teacher’s timetable with lectures and times are displayed.
Requirements	4.1.2
Priority	High.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the mobile application.
Setup	The Timetable interface is prepared.
Procedure		[A01] Click the “Edit Timetable” button on the user homepage.
		[V01] Observe that the teacher’s timetable is appearing correctly.
Cleanup	Go back to user homepage.

6.28 	MA.TT.02

TC_ID	MA.TT.02
Purpose	By clicking on a box in the timetable, the teacher’s timetable is edited.
Requirements	4.1.2
Priority	Medium.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the mobile application.
Setup	The Timetable interface is prepared.
Procedure		[A01] Click the “Edit Timetable” button on the user homepage.
	            [A02] Click on any lecture hour.
	            [A03] Add or delete anything.
		[V01] Observe that the teacher’s new timetable is appearing correctly.
Cleanup	Go back to user homepage.

6.29 	WS.LGN.01

TC_ID	WS.LGN.01
Purpose	Enter valid email address and password.
Requirements	4.1.1
Priority	Low.
Estimated Time Needed	5 Seconds.
Dependency	Login button is clicked.
Setup	The Login Page is prepared.
Procedure		[A01] Enter an email address.
	            [A02] Enter a password.
	            [A03] Click the Login Button.
		[V01] Observe that the user homepage is appearing correctly.
Cleanup	Go back to homepage.

6.30 	WS.LGN 02

TC_ID	WS.LGN.02
Purpose	Enter valid password and invalid email address.
Requirements	4.1.1
Priority	Low.
Estimated Time Needed	5 Seconds.
Dependency	Login button is clicked.
Setup	The Login Page is prepared.
Procedure		[A01] Enter an email address.
	            [A02] Enter a password.
	            [A03] Click the Login Button.
		[V01] Observe that the warning message has been displayed.
Cleanup	Go back to homepage.

6.31 	WS.LGN.03
	
	
TC_ID	WS.LGN.03
Purpose	Enter invalid password and valid email address.
Requirements	4.1.1
Priority	Low.
Estimated Time Needed	5 Seconds.
Dependency	Login button is clicked.
Setup	The Login Page is prepared.
Procedure		[A01] Enter an email address.
	            [A02] Enter a password.
	            [A03] Click the Login Button.
		[V01] Observe that the warning message has been displayed.
Cleanup	Go back to homepage.

6.32 	WS.LGN.04
	
TC_ID	WS.LGN.04
Purpose	Enter invalid password and invalid email address.
Requirements	4.1.1
Priority	Low.
Estimated Time Needed	5 Seconds.
Dependency	Login button is clicked.
Setup	The Login Page is prepared.
Procedure		[A01] Enter an email address.
	            [A02] Enter a password.
	            [A03] Click the Login Button.
		[V01] Observe that the warning message has been displayed.
Cleanup	Go back to homepage.

6.33 	WS.EM.01

TC_ID	WS.EM.01
Purpose	All emails are displayed with the time sent, name of the sender and their content.
Requirements	4.1.1
Priority	High.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the website.
Setup	The Email Page is prepared.
Procedure		[A01] Click the “Check Email” button on the user homepage.
		[V01] Observe that the all emails are appearing correctly.
Cleanup	Go back to user homepage.

6.34 	WS.AN.01

TC_ID	WS.AN.01
Purpose	All the published announcements with their dates are displayed.
Requirements	4.1.1
Priority	Medium.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the website.
Setup	The Publish Announcement Page is prepared.
Procedure		[A01] Click the “Publish Announcement” button on the user homepage.
	            [A02] Click the “All Announcements” button.
		[V01] Observe that the all announcements are appearing correctly.
Cleanup	Go back to user homepage.

6.35 	WS.AN.02

TC_ID	WS.AN.02
Purpose	By using the textbox and the button, a new announcement is published.
Requirements	4.1.1
Priority	High.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the website
Setup	The Announcement Page is prepared.
Procedure		[A01] Click the “Publish Announcement” button on the user homepage.
	            [A02] Click the “Publish a New Announcement” button.
		[V01] Observe that the all announcements are appearing correctly.
Cleanup	Go back to user homepage.

6.36 	WS.TT.01

TC_ID	WS.TT.01
Purpose	Teacher’s timetable with lectures and times are displayed.
Requirements	4.1.1
Priority	High.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the website.
Setup	The Timetable Page is prepared.
Procedure		[A01] Click the “Edit Timetable” button on the user homepage.
		[V01] Observe that the teacher’s timetable is appearing correctly.
Cleanup	Go back to user homepage.

6.37 	WS.TT.02

TC_ID	WS.TT.02
Purpose	By clicking on a box in the timetable, the teacher’s timetable is edited.
Requirements	4.1.1
Priority	Medium.
Estimated Time Needed	10 Seconds.
Dependency	The teacher is logged in to the website.
Setup	The Timetable Page is prepared.
Procedure		[A01] Click the “Edit Timetable” button on the user homepage.
	            [A02] Click on any lecture hour.
	            [A03] Add or delete anything.
		[V01] Observe that the teacher’s new timetable is appearing correctly.
Cleanup	Go back to user homepage.



6.38 	WS.AT.01

TC_ID	WS.AT.01
Purpose	A teacher is added to the database.
Requirements	4.1.1
Priority	Low.
Estimated Time Needed	10 Seconds.
Dependency	The admin is logged in to the website.
Setup	The Adding Page is prepared.
Procedure		[A01] Click “Add a Teacher” button.
	            [A02] Select the teacher name in drop-down list.
	            [A03] Select a free device in drop-down list.
	            [A04] Click the Match button.
		[V01] Observe that the warning message is appearing correctly.
Cleanup	Go back to user homepage.

6.39 	WS.VD.01

TC_ID	WS.VD.01
Purpose	A newly registered device is verified.
Requirements	4.1.1
Priority	Low.
Estimated Time Needed	10 Seconds.
Dependency	The admin is logged in to the website.
Setup	The Verify the Device Page is prepared.
Procedure		[A01] Click “Verify the Device” button.
	            [A02] Enter the device ID.
		[V01] Observe that the warning message is appearing correctly.
Cleanup	Go back to user homepage.

6.40 	CNC.DB.01

TC_ID	CNC.DB.01
Purpose	Connection is enabled.
Requirements	4.1.3
Priority	High.
Estimated Time Needed	10 Seconds.
Dependency	-
Setup	The data is prepared.
Procedure		[A01] Start the system.
		[V01] Observe that the “Connection is established.” message is appearing.
Cleanup	-

6.41 	CNC.DB.02

TC_ID	CNC.DB.02
Purpose	Connection is failed.
Requirements	4.1.3
Priority	High.
Estimated Time Needed	10 Seconds.
Dependency	-
Setup	The data is prepared.
Procedure		[A01] Start the system.
		[V01] Observe that the “Connection is not established.” message is appearing.
Cleanup	-

6.42 	CNC.WSVR.01

TC_ID	CNC.WSVR.01
Purpose	Conneciton is enabled.
Requirements	4.1.3
Priority	High.
Estimated Time Needed	5 Seconds.
Dependency	The Raspberry Pi is running.
Setup	-
Procedure		[A01] Start the system.
		[V01] Observe that the “Connection is established.” message is appearing.
Cleanup	-

6.43 	CNC.WSVR.02

TC_ID	CNC.WSVR.02
Purpose	Conneciton is failed.
Requirements	4.1.3
Priority	High.
Estimated Time Needed	5 Seconds.
Dependency	The Raspberry Pi is running.
Setup	-
Procedure		[A01] Start the system.
		[V01] Observe that the “Connection is not established.” message is appearing.
Cleanup	-



6.44 	EQ.MS.01

TC_ID	EQ.MS.01
Purpose	There is no one in front of the device, the screen is closed.
Requirements	4.1.3
Priority		Medium.
Estimated Time Needed	-
Dependency	Device is running.
Setup	Motion sensor is implemented.
Procedure		[A01] Stay out of the range of the sensor.
		[V01] Observe that the screen is closed.
Cleanup	-



6.45 	EQ.MS.02

TC_ID	EQ.MS.02
Purpose	There is no one in front of the device, the screen is not closed.
Requirements	4.1.3
Priority		Medium.
Estimated Time Needed	-
Dependency	Device is running.
Setup	Motion sensor is implemented.
Procedure		[A01] Stay out of the range of the sensor.
		[V01] Observe that the screen is not closed.
Cleanup	-


6.46 	EQ.MS.03

TC_ID	EQ.MS.03
Purpose	There is someone in front of the device, the screen is opened.
Requirements	4.1.3
Priority		Medium.
Estimated Time Needed	-
Dependency	Device is running.
Setup	Motion sensor is implemented.
Procedure		[A01] Stay inside of the range of the sensor.
		[V01] Observe that the screen is opened.
Cleanup	-

6.47 	EQ.MS.04

TC_ID	EQ.MS.04
Purpose	There is someone in front of the device, the screen is not opened.
Requirements	4.1.3
Priority		High.
Estimated Time Needed	-
Dependency	Device is running.
Setup	Motion sensor is implemented.
Procedure		[A01] Stay inside of the range of the sensor.
		[V01] Observe that the screen is not opened.
Cleanup	-


6.48 	EQ.CMR.01

TC_ID	EQ.CMR.01
Purpose	The photograph is taken.
Requirements	4.1.3
Priority		Low.
Estimated Time Needed	3 Seconds.
Dependency	An Email Message template is choosen.
Setup	The camera is implemented.
Procedure		[A01] Click the right arrow button.
	            [A02] Enter the email address.
	            [A03] Choose an email message template.
		[V01] Observe that the photograph is taken.
Cleanup	Go back to main page.

6.49 	EQ.CMR.02

TC_ID	EQ.CMR.02
Purpose	The photograph is not taken.
Requirements	4.1.3
Priority		Low.
Estimated Time Needed	3 Seconds.
Dependency	An Email Message template is choosen.
Setup	The camera is implemented.
Procedure		[A01] Click the right arrow button.
	            [A02] Enter the email address.
	            [A03] Choose an email message template.
		[V01] Observe that the photograph is not taken.
Cleanup	Go back to main page.


