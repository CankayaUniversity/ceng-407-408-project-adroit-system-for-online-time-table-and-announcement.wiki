# **Adroit System for Online Time Table and Announcement**

Timur ATİLA c1311006@student.cankaya.edu.tr

Özlem KILIÇ c1311030@student.cankaya.edu.tr

Hatice Nazlı KUŞ c1311037@student.cankaya.edu.tr

Utku KILAVUZ c1411031@student.cankaya.edu.tr



# **Table Of Contents**

1.[Introduction](#1-introduction)

1.1.	[Purpose](#11-purpose)

1.2.	[Scope](#12-scope)

1.3.	[Glossary](#13-glossary)

1.4.	[Overview of Document](#14-overview-of-document)

1.5.	[Motivation](#14-motivation)

2.[Architecture Design](#2-architecture-design)

2.1.	[Simulation Design Approach](#21-simulation-design-approach)

2.1.1.  [Class Diagram](#211-class-diagram)

2.2.	[Architecture Design of Project](#22-architecture-design-of-project)

2.2.1.	[Profile Management](#221-profile-management)

2.2.2.	[Touchscreen Display](#222-touchscreen-display)

2.3.	[Activity Diagram](#23-activity-diagram)

2.4.    [Work Load Table](#24-work-load-table)

3.[Use Case Realization](#3-use-case-realization)

3.1.	[Brief Description of Block Diagram](#31-brief-description-of-block-diagram)

3.1.1.  [GUI Design](#311-gui-design)

3.1.2.  [Sensor Design](#312-sensor-design)

3.1.3.  [Database Design](#313-database-design)

4.[Human Interface Design](#4-human-interface-design)

4.1.	[Overview of User Interface](#41-overview-of-user-interface)

5.[References](#5-references)

# **List Of Figures**

* Figure 1: Class Diagram of the Project
* Figure 2: Activity Diagram of Touchscreen Usage
* Figure 3: Gantt Chart of Work Plan   
* Figure 4: Block Diagram of Project Components
* Figure 5: Main Page with Timetable Panel
* Figure 6: E-Mail Screen and Panel
* Figure 7: Announcements Screen and Panel
* Figure 8: Login Page in Websitw
* Figure 9: Teacher Home Page
* Figure 10: Timetable Page
* Figure 11: Announcements Page
* Figure 12: Edit Announcements Page
* Figure 13: New Announcement Page
* Figure 14: Inbox Page
* Figure 15: Reply Page
* Figure 16: Sent Mail Page
* Figure 17: Trash Page
* Figure 18: Admin Home Page
* Figure 19: Verify the Device Page
* Figure 20: Add a Teacher Page
* Figure 21: Login Page in Mobile Application
* Figure 22: Teacher Home Page
* Figure 23: Timetable Page
* Figure 24: Announcement Home Page
* Figure 25: Publish Announcement Page
* Figure 26: Edit Announcement Page
* Figure 27: Email Page
* Figure 28: Email-Reply Page

# 1.	INTRODUCTION
## 1.1	Purpose

The purpose of this Software Design Document is providing the details of project Adroit System for Online Time Table and Announcement how and when it can be used, information about their components and how they operate, used techniques and why they were used are discussed and specified.

 The expected audience is teachers of Computer Engineering Department of Çankaya University and all the students in Çankaya University. We aim to provide a real time communication environment which enables an easier communications between teachers and students. 

 The purpose of this project is to update the schedule actively and display sudden announcements without losing time, eliminate the difficulty of updating the currently-used schedule tables, eliminate the risk of papers hung on the door getting damaged, prevent paper waste and ease the communication and interaction between teachers and students.
In order to provide a better comprehension, this SDD includes various diagrams such as UML diagram of the project, activity diagram and block diagram.

## 1.2	Scope

This document contains a complete description of the design of Adroit System for Online Time Table and Announcement.
In the architecture, a touchscreen will be connected to a touchscreen to design a GUI using Python. Python is an object-oriented programming language that allows developers to design an easy to use and modern GUI with its functions.

 A website will be implemented for the use of teachers and admins which will be designed using ASP.NET. ASP.NET is a server side web development language. With ASP.NET language apart from static pages, dynamic web pages can also be implemented. In the ASP.NET, there is not always request to the server so, it is more secure and fast.

 The database connection will be enabled using MySQL for all the components. Also, all the entities, tables and relations will be available at Digital Ocean Server Platform for remote access. Moreover, a mobile application will be developed for Android platform. 

Raspberry Pi will be used which is used by many developers because of its functionality, usability and robustness. There are various programming languages that can be used within Raspberry Pi. It is also a great source for designing a user interface and connection with a touchscreen. Furthermore, it can be programmed in Linux, Windows and Mac OS. 

For the tracking of the data MySQL will be used as DBMS. A DBMS is a software that defines, creates, uses and changes the databases. MySQL is one of the most popular database management system in the world. With MySQL, data can be managed in different ways and complicated results can be returned using stored procedures. So, desired data can be obtained. 

## 1.3	Glossary

|Term|	Definition|
|------|----------|
|BLOCK DIAGRAM	|The type of schema which the components in the system are displayed in blocks.|
|TOUCHSCREEN 	|It is a display and an input device. Its screen is sensitive to the pressure so; inputs are taken by touching the buttons on the screen. | 
|RASPBERRY PI	|It is a credit-card sized computer which includes audio, video, LAN, USB and HDMI ports and it can be connected to multiple hardware devices such as touchscreens.[1] |
|STAKEHOLDERS	|Any person who has contribution in the project.| 
|SDD	|Software Design Document.|
|UML DIAGRAM	|It is a modelling language which is used in Software Engineering.|

## 1.4	Overview of Document

The remaining chapters and their contents are listed below.

Section 2 is the Architectural Design which describes the project development phase. Also it contains class diagram of the system and architecture design of the project which describes users’ functions and variables. Additionally, this section includes activity diagram of Touchscreen Usage.
Section 3 is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained.
Section 4 is Human Interface Design. In this section, we have shown user interfaces of the components of the project.

## 1.5	Motivation

We are a group of students in computer engineering department who are interested in microcomputers, embedded systems, software design and implementation. We all have taken the course of microprocessors, software engineering, database management system, object oriented programming and web development. We aim to ease the communication between teachers and students when teachers out of office, provide a better, faster and more reliable source for announcements. We have chosen Raspberry Pi as our microcontroller. With the intention of increasing our knowledge on embedded systems, we will learn how to connect to web and database servers. For the visualization of our project we will use a touchscreen which will be connected to Raspberry Pi. 

# 2.	ARCHITECTURE DESIGN

## 2.1	Simulation Design Approach
### 2.1.1	Class Diagram

![Figure 6 : Class Diagram of the Project](https://image.ibb.co/niuXO8/class_Diagram.jpg)

_Figure 1 :_ Class Diagram of the Project   

Figure 1 displays information about connections between the systems within the project. System Class is the main system function which contains other systems. It is responsible for connections between other systems such as Admin, Teacher, Student and Device. Admin class represents the admins who use the system. Teacher class is for the registered teachers that use the Mobile Application and Website interfaces of the system. Student class is for the Çankaya University students that use Touchscreen interface of the system. Device class is for the registered devices in the Computer Engineering Department.

## 2.2	Architecture Design of Project

### 2.2.1 Profile Management
**Summary:** This system is used by teachers, students and admins. Teachers can login to their accounts using the system. In addition to this, admin can add a new teacher or a course and verify a newly registered device.

**Actor:** Teacher, admin

**Precondition:** User must run the website or the mobile applications.

**Basic Sequence:**
1.	User and the device must be verified if s/he doesn’t have an account.
2.	User shall login to the system by entering his/her username and password.
3.	Admin can add a teacher to the database by selecting add a teacher button from admin menu.
4.	Admin can verify a device which is registered recently by selecting verify a device button from admin menu.
5.	Teacher can edit his/her timetable by adding or removing lectures.
6.	Teacher can publish an announcement by selecting the publish announcement button from teacher menu.
7.	User can log out from the system by selecting log out button.

**Exception:** Database connection can be failed.

**Post Conditions:** Changes made by the admin will be saved to the related tables. Published announcements will appear on the related screens on the touchscreen.

**Priority:** High

### 2.2.2 Touchscreen Display

**Summary:** Student can see the teacher’s timetable, check the announcements and send an email to the teacher.

**Actor:** Student

**Precondition:** Student must enter his/her e-mail address to send message. Other actions does not require any preconditions.  

**Basic Sequence:**
1.	Student can check the teacher’s timetable which is placed on the main page of the touchscreen.
2.	Student can check the published announcements by clicking the left arrow button.
3.	Student can send an e-mail to the teacher by selecting a template, entering their email addresses and allowing the device to take their pictures from the screen.

**Exception:** None

**Post Conditions:** The touchscreen automatically returns to the main page if the screen remains untouched for 60 seconds.

**Priority:** Medium

## 2.3 Activity Diagram

![Figure 1: Activity Diagram of Touchscreen Usage](https://image.ibb.co/c7AWmb/activity.jpg)  
_Figure 2:_ Activity Diagram of Touchscreen Usage    

Figure 2 shows how the interaction between the touchscreen and students occurs as an activity diagram. The student shall click on right or left arrow button on the screen or none of them. If he/she chooses not to click anything, the timetable stays on the screen. If the student presses the right arrow button, e-mail page appears on the screen. If he/she presses the right arrow button while on the e-mail page, the touchscreen returns to the main page. If the left arrow is pressed, the page goes to the announcements screen.

## 2.4 Work Load Table
![workloadtable](https://i.imgur.com/3yLvY7E.png)   
_Figure 3:_ Gantt Chart of Work Plan   
Gantt Chart in Figure 3 represents whole development plan of the project. 

# 3. USE CASE REALIZATIONS

**Adroit System for Online Time Table and Announcement Project**

![block](https://image.ibb.co/gKPMGT/Project_Components.jpg)   

_Figure 4:_ Block Diagram of Project Components 

## 3.1 Brief Description of Block Diagram
Components of the Adroit System for Online Timetable and Announcements Project are shown in the Figure 4. All designed systems of the project are displayed in the block diagram in this figure. There are three main components of the system which have their own sub- systems.

### 3.1.1 GUI Design

GUI design is responsible for interaction between the students, teachers, admins and the system. There are three sub-systems in this design which are Touchscreen GUI, Mobile Application GUI and Website GUI. These three sub-systems are divided into other sub-systems. Touchscreen GUI consists of Timetable Panel, Announcements Panel and E-Mail Panel. Website GUI include Teacher Pages, Admin Pages and Login Page. The Mobile Application GUI is only for the teachers. That GUI include Teacher Pages and Login Page. To be able to navigate between various pages, there are arrow buttons which user can press to go from one page to another. On the top of the screen, the teacher’s title, name and surname are shown.	


### 3.1.2 Sensor Design

Sensor Design is responsible for the management of the power of the components and reducing the carbon footprint of the components. When a student comes in front of the screen, the sensor will sense the motion and activate the touchscreen. With the help of this motion sensor, energy saving will be provided.

### 3.1.3 Database Design

Database design is responsible for the data that will be read, written and kept track of. The information about teachers, admins, students and components will be stored in the database. This design includes entities, tables and relations.

# 4. Human Interface Design
## 4.1. Overview of User Interface

For an effective interaction between the users and the system, a user interface is crucial. Our project consists of three different user interface designs. Touchscreen, Website and Mobile Application. These three divides into sub-parts in themselves. Timetable Panel is placed on the main page which show the students the teacher’s timetable and schedule (Figure 5). 

![main](https://image.ibb.co/gUkTwT/touch1.png)   
_Figure 5:_ Main Page with Timetable Panel

When the right arrow button is pressed, e-mail page is opened and e-mail panel appears on the screen (Figure 6). Student can select a message template and send it to the teacher after entering his/her e-mail address. 

![email](https://image.ibb.co/btVBGT/touch2.png)   
_Figure 6:_ E-Mail Screen and Panel  

If the right arrow is pressed again in this page, announcement page is opened and both announcements panels appear on the screen (Figure 7). Student can check published announcements. Moreover, if the left arrow button is pressed while the system is on the main page, announcements page is opened. If again the left arrow is pressed on the announcements page, e-mail page is opened.

![announcement](https://image.ibb.co/khuMGT/touch3.png)   
_Figure 7:_ Announcements Screen and Panel  

In the website, Teacher Pages include specific designs for teachers to login, check, publish and edit announcements, check the received e-mails and reply them, edit his/her timetable and logout. Admin Pages include specific designs for admins to login, add a teacher to the database and verify a newly registered device.

![Figure 8: Login Page in Website](https://preview.ibb.co/kfsGko/weblog.png)   
_Figure 8:_ Login Page in Website

All users have to login to the system by entering email and password for performing various actions by clicking login button (Figure 8). If user clicks on the remember me box, the user name will be automatically written on the next login. 

![figure8](https://image.ibb.co/e4xDy8/webthom.png)   
_Figure 9:_ Teacher Home Page

There are four buttons on the teacher home page (Figure 9). You can go to timetable page by clicking timetable button. You can go to announcement page by clicking announcement button. You can go to emails page by clicking the email button. You can logout from the system by clicking logout button.

![figure9](https://image.ibb.co/dO0oWT/webtimet.png)      
_Figure 10:_ Timetable Page

This page is the Timetable Page (Figure 9). You can add extra hours into your timetable by selecting day, hour and content. Also, you can delete all the added extra hours in Timetable page. 

![figure11](https://preview.ibb.co/e2a5BT/webann.png)    
_Figure 11:_ Announcements Page

This page is the Announcement Page (Figure 11). You can see all the published announcements with their published date by clicking the all announcements button. If the ‘Last Day’ warning it appears for any announcement, it is the last day for this announcement before it expires.

![figure12](https://preview.ibb.co/dj7P5o/webupann.png)       
_Figure 12:_ Edit Announcements Page

This page is the Edit Announcements Page (Figure 12). You can select any announcement to perform actions by clicking the select button appearing on the gridview. After clicking the select button, you can update your announcement content via textboxes and by clicking the update announcements button. After clicking the select button, you can choose not to perform any action by clicking the exit button appearing on the gridview. You can remove an announcement by clicking the remove button appearing on the gridview.

![figure13](https://image.ibb.co/mMG6J8/webnewann.png)       
_Figure 13:_ New Announcement Page

This page is the New Announcement Page (Figure 13). You can publish a new announcement after filling the content textbox, selecting an expiry date and clicking the publish button.

![figure14](https://preview.ibb.co/iuVcQo/webemail.png)      
_Figure 14:_ Inbox Page

This is the Inbox Page (Figure 14)You can select any emails to perform actions by clicking the select button appearing on the gridview. You can go to Çankaya University Webmail service by clicking the webmail button.

![figure15](https://preview.ibb.co/nC0fBT/webemailreply.png)     
_Figure 15:_ Reply Page

After clicking on the select button, you can reply an email by clicking the reply button appearing on the gridview. After clicking the reply button, you can send replies to the students by writing an email content and clicking the send button. After clicking the select button, you can choose not to perform any action by clicking the exit button appearing on the gridview. After selecting emails by clicking on the checkboxes, you can delete the selected emails by clicking the delete button (Figure 15).

![figure16](https://preview.ibb.co/nO7Gko/websent.png)      
_Figure 16:_ Sent Mail Page

This is the Sent Mail Page (Figure 16). After selecting emails by clicking on the checkboxes, you can delete the selected emails by clicking the delete button.

![figure17](https://preview.ibb.co/hOkad8/webtrash.png)        
_Figure 17:_ Trash Page

This is the Trash Page (Figure 17). After selecting emails by clicking on the checkboxes, you can delete the selected emails permanently by clicking the delete button.

![figure18](https://preview.ibb.co/niLmko/webadmin.png)        
_Figure 18:_ Admin Home Page

This is the admin homepage (Figure 18). There are three buttons; Verify the Device button, Add a Teacher button and Logout button. You can go to Verify the Device page by clicking Verify the Device button. You can go to Add a Teacher page by clicking Add a Teacher button.

![figure19](https://image.ibb.co/eazJy8/webverify.png)        
_Figure 19:_ Verify Device Page

This is the Verify the Device Page (Figure 19). Device Id automatically comes up. You cannot change the Device Id. You can write new code for the device.

![figure20](https://preview.ibb.co/frm3WT/webadd.png)       
_Figure 20:_ Add a Teacher Page

This is the Add a Teacher Page (Figure 20). You can select a teacher and a device that are available. After these selections, by clicking the match button, you can match them.

In the Mobile Application, Teacher Pages include specific designs for teachers to login, check, publish and edit announcements, check the received e-mails and reply them, edit his/her timetable and logout.

![figure21](https://image.ibb.co/hmR6J8/mobile1_1.png)

_Figure 21:_ Login Page on Mobile Application

You have to login to the system by entering email and password for performing various actions by clicking login button (Figure 21).

![figure22](https://image.ibb.co/dH6Uo8/mobile2_1.png)

_Figure 22:_ Teacher Home Page

There are four buttons; timetable button, announcements button, email button and logout button. You can go to timetable page by clicking timetable button. You can go to announcement page by clicking announcement button. You can go to emails page by clicking the email button. You can logout from the system by clicking logout button (Figure 22).

![figure23](https://image.ibb.co/jOh8gT/mobile3_1.png)

_Figure 23: Timetable Page

This page is the Timetable Page (Figure 23). You can add extra hours into your timetable by selecting day, hour and content. Also, you can delete all the edit extra hours in Timetable page. You can see your timetable for Tuesday by clicking the Tuesday button. You can see your timetable for Wednesday by clicking the Wednesday button. You can see your timetable for Thursday by clicking the Thursday button. You can see your timetable for Friday by clicking the Friday button.

![figure24](https://image.ibb.co/jsrjMT/mobile4_1.png)

_Figure 23:_ Announcement Home Page

This is the Announcement Homepage (Figure 24). There are two buttons; Publish an Announcement button and Edit Announcement button.

![figure25](https://image.ibb.co/c7Xxao/mobile4_2.png)

_Figure 25:_ Publish Announcement Page

This is the Publish Announcement Page (Figure 25). You can publish a new announcement after entering a content, selecting an expiry date and clicking the publish button.

![figure26](https://image.ibb.co/bMr11T/mobile4_3.png)

_Figure 26:_ Edit Announcement Page

This is the Edit Announcement Page (Figure 26). You can update a selected announcement by entering a new content and clicking on the update button. You can delete a selected announcement by clicking on the delete button. 

![figure27](https://image.ibb.co/hUvpo8/mobile5_1.png)

_Figure 27:_ Email Page

This page is the Email Page (Figure 27). You can see all emails in this page. Also, you can send a message with reply button.

![figure28](https://image.ibb.co/fPJQT8/mobile5_2.png)

_Figure 28:_ Login Page on Mobile Application

This page is the Email Reply Page (Figure 28). You can reply an email by typing in the sender’s email address, message subject and the message content with send button.

# 5. REFERENCES
  
[1]	Watkiss, S. (2016). Learn electronics with Raspberry Pi. 7th ed. United Kingdom: Apress, p.92.



