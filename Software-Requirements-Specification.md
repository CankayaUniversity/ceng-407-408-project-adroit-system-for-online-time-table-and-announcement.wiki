# **Adroit System for Online Time Table and Announcement**

Timur ATİLA c1311006@student.cankaya.edu.tr

Özlem KILIÇ c1311030@student.cankaya.edu.tr

Hatice Nazlı KUŞ c1311037@student.cankaya.edu.tr

Utku KILAVUZ c1411031@student.cankaya.edu.tr



# **Table Of Contents**

1.[Introduction](#1-introduction)

1.1.[Purpose](#11-purpose)

1.2.[Scope Of Project](#12-scope-of-project)

2.[Overall Description](#2-overall-description)

2.1.	[Product Perspective](#21-product-perspective)

2.2.	[User Classes and Characteristics](#22-user-classes-and-characteristics)

2.2.1.	[Student](#221-student)

2.2.2.	[Teacher](#222-teacher)

2.2.3.	[Admin](#223-admin)

2.3.	[Operating Environment](#23-operating-environment)

3.[External Interface Requirements](#3-external-interface-requirements)

3.1.	[User Interfaces](#31-user-interfaces)

3.2.	[Hardware Interfaces](#32-hardware-interfaces)

3.3.	[Software Interfaces](#33-software-interfaces)

4.[System Features](#4-system-features)

4.1.	[Functional Requirements](#41-functional-requirements)

4.1.1.	[Website Use Case](#411-website-use-case)

4.1.2.	[Mobile Application Use Case](#412-mobile-application-use-case)

4.1.3.	[Touchscreen Use Case](#413-touchscreen-use-case)

4.2.	[Performance Requirement](#42-performance-requirement)

4.3.	[Security Requirements](#43-security-requirements)

4.4.	[Software Quality Attributes](#44-software-quality-attributes)

4.4.1.	[Adaptability](#441-adaptability)

4.4.2.	[Portability](#442-portability)

4.4.3.	[Usability](#443-usability)

# **List Of Figures**

* Figure 1: Website Use Case
* Figure 2: Mobile Application Use Case
* Figure 3: Touchscreen Use Case

# 1. Introduction
## 1.1. Purpose
The purpose of this document is describing the project which is called Adroit System for Online Time Table and Announcement. This project aims to update the schedule actively and display sudden announcements without losing time, eliminate the difficulty of updating the currently-used schedule tables, eliminate the risk of papers hung on the door getting damaged, prevent paper waste and ease the communication and interaction between teachers and students. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, the SRS document explains how teachers and students interact with the project. This document explains how concerns of the stakeholders are met.

## 1.2. Scope Of Project
Most of the students have difficulty in reaching teachers while they are out of their office, and in practice announcements and time tables of teachers hung on their doors. Although it practical to just have the printout of time table, over the time it can easily be damaged and also, they are hard to update. Because of these reasons, the interaction between teachers and students may become difficult. In addition to this, at any time, a sudden update on a teacher’s time table or condition may appear and it may not reach to the students in time. This project can solve these problems with real time interaction between the teacher and the touchscreen via a website or mobile application.

The purpose of Adroit System for Online Time Table and Announcement Project is to design a system with a touchscreen, driven and controlled by embedded system, and a mobile application which will include a GUI that will enable the tracing of schedules and announcement. To increase the level of usability and practicability, as an embedded system Raspberry Pi and a Touchscreen will be used. These two components can be connected easily to each other and because of the Raspberry Pi’s functionality which allows users to use different kind of programming languages, a GUI can be implemented and displayed on the touchscreen for the use of students.

For the use of teachers, a mobile application and a website will be implemented to allow teachers to perform specific actions.

For the use of admins, a website will be implemented to allow admins to perform specific actions.

# 2. Overall Desriction
## 2.1. Product Perspective
Adroit System for Online Time Table and Announcement is a real-time communication and an informative project that aims to replace the current paper-based announcement and time table methods. Another objective is to ease the communication between the teachers and students by using real-time communication. There will be different interfaces for students and teachers.

On students’ side, they will only be able to interact with the touchscreen. They will be able to send messages to the teacher by using already determined message templates to avoid objectionable content, see the teacher’s time table, announcements and if published.

On teachers’ side, by using the Wi-Fi connection between Raspberry Pi and their PC or mobile application, they will be able to make changes to their time table such as adding meetings, office hours, rendezvous for meeting students, publishing new announcements. To be able to do all these actions, teachers must login to their pre-determined accounts. These accounts will be created to prevent students using those abilities.

## 2.2. User Classes and Characteristics
### 2.2.1. Student
2.2.1.1.Students must be studying in Çankaya University.

2.2.1.2.Student must be able to read and understand the English language since the touchscreen will be in English language.

2.2.1.3.Student must have the knowledge for how to use a touchscreen.

### 2.2.2. Teacher
2.2.2.1. Teacher must be a teacher in Cankaya University.

2.2.2.2. Teacher must be able to read and understand the English language since the interface for teachers will be in English language.

2.2.2.3. Teacher must know how to use a computer.

2.2.2.4. Teacher must know how to use a mobile application

###  2.2.3. Admin
2.2.3.1. Admin must be an employee in Çankaya University.

2.2.3.2. Admin must know how to use a database.

2.2.3.3. Admin must know how to use a computer.
 
## 2.3. Operating Environment
This project will run on Raspberry Pi and a touchscreen which will be connected to each other. Python programming language will be used to design and implement a user interface. On the database side, MySQL will be used to design and implement the necessary entities, tables and relations. The touchscreen will be hung on the teacher’s door. Apart from that, the mobile application will run on Android Platform.

# 3. External Interface Requirements
## 3.1. User Interfaces
The interface of the touchscreen will include teacher’s time table, buttons and menu transitions which the student will be able to navigate through.
## 3.2. Hardware Interfaces 
The project requires a Raspberry Pi and touchscreen. It also requires necessary cable connections between Raspberry Pi and touchscreen to enable visualization.
## 3.3. Software Interfaces 
A database connection is required to read/write data about teachers, their time tables, announcements and messages.

# 4. System Features
## 4.1. Functional Requirements
### 4.1.1. Website Use Case

* Login as Teacher
* Edit Time Table
* Check Announcements
* Edit an Announcement
* Publish an Announcement
* Check Emails
* Send an Email
* Login as Admin
* Add a Teacher to the Database
* Verify the Device
* Logout 

#### 4.1.1.1. Diagram
![](https://image.ibb.co/fX6ULo/Website.jpg)

_Figure 1:_ Website Use Case

#### 4.1.1.2. Brief Description

* Login as Teacher: Teacher should login to his/her account before performing any actions.
* Edit Time Table: After the login, the teacher can modify his/her time table.
* Check Announcements: After the login, the teacher can check all announcements
* Edit an Announcement: After the login, the teacher can edit any announcement.
* Publish an Announcement: After the login, the teacher can publish a new announcement.
* Check Emails: After the login, the teacher can check the received emails.
* Send an Email: After the login, the teacher can reply any received emails.
* Login as Admin: Admin should login to his/her account before performing any actions.
* Verify the Device: After the login, the admin can verify a newly registered device.
* Add a Teacher to the Database: After the login, the admin can add a teacher to the database.
* Logout: Teacher or Admin can logout any time after login.
 
#### 4.1.1.3. Initial Step by Step Description
****1.** Login as Teacher**

1.1. Teacher shall login to the system using e-mail address and password.

1.1.1. If the password is invalid for the e-mail address, error message is displayed under the login button for 5 seconds.

1.1.2. If the login is successful, teacher is redirected to the actions menu in a second.

****2.** Edit Time Table**

2.1. Teacher shall modify his/her time table.

2.1.1. The teacher shall add a new meeting or an additional course to his/her time table which is displayed in the middle of the screen.

2.1.2. The teacher shall remove an existing course or meeting from his/her time table which is displayed in the middle of the screen.

****3.** Check Announcements**

3.1. Teacher shall check all published announcements. 

3.1.1. If there are no announcements, a message will be displayed in the middle of the screen.

****4.** Edit an Announcement**

4.1. Teacher shall modify his/her published announcements

4.1.1.	The teacher shall update his/her published announcement information.

4.1.2.	The teacher shall remove his/her published announcement.

****5.** Publish an Announcement**

5.1. The teacher shall publish a new announcement which will be on display for a period of time that the teacher chose.


****6.** Check Emails**

6.1. The Teacher shall check the received emails which will be refreshed every 10 seconds.

6.1.1. If there are no emails, a message will be displayed in the middle of the screen.

****7.** Send an Email**

7.1. Teacher shall reply any emails sent by the students.

****8.** Login as Admin**

8.1. Admin shall login to the system using e-mail address and password.

8.1.1. If the password is invalid for the e-mail address, error message is displayed under the login button for 5 seconds.

8.1.2. If the login is successful, admin is redirected to the actions menu in a second.

****9.** Verify the Device**

9.1. The admin shall verify a newly registered device which will be verify for a term.

****10.** Add a Teacher to the Database**

10.1. The admin shall add a teacher to the database who will be active for one term.

****11.** Logout**

11.1. Admin and Teacher shall exit from the system.

11.1.1. A message will be displayed for 3 seconds to show the logout is successful.

### 4.1.2. Mobile Application Use Case	
* Login
* Edit Timetable
* Check Emails
* Send an Email
* Publish an Announcement
* Edit Announcements
* Check Announcements
* Logout

#### 4.1.2.1. Diagram
![](https://image.ibb.co/mXUoD8/Mobile_Use_Case.jpg)

_Figure 2:_ Mobile Application Use Case

#### 4.1.2.2. Brief Description

* Login: Teacher should login to his/her account before performing any actions.
* Edit Time Table: After the login, the teacher can modify his/her time table.
* Check Emails: After the login, the teacher can check the received emails from students.
* Send an Email: After the login, the teacher can reply any received emails.
* Publish an Announcement: After the login, the teacher can publish a new announcement.
* Edit Announcements: After the login, the teacher can edit any announcement.
* Check Announcements: After the login, the teacher can check all announcements.
* Logout: Teacher or Admin can logout any time after login.


#### 4.1.2.3. Initial Step by Step Description

****1.** Login**

1.1. Teacher shall login to the system using e-mail address and password.

1.1.1. If the password is invalid for the e-mail address, error message is displayed under the login button for 5 seconds.

1.1.2. If the login is successful, teacher is redirected to the actions menu in a second.

****2.** Edit Time Table**

2.1. Teacher shall modify his/her time table.

2.1.1. The teacher shall add a new meeting or an additional course to his/her time table which is displayed in the middle of the screen.

2.1.2. The teacher shall remove an existing course or meeting from his/her time table which is displayed in the middle of the screen.

****3.** Check Emails**

3.1. The Teacher shall check the received emails which will be refreshed every 10 seconds.

3.1.1. If there are no emails, a message will be displayed in the middle of the screen.

****4.** Send an Email** 
 
4.1.	Teacher shall reply any emails sent by the students.

4.1.1.	After filling the email content textbox, the teacher shall click on the send button.

4.1.2.	If the email cannot be sent in 5 seconds, a message will be displayed on the screen.

****5.** Publish an Announcement**

5.1. The teacher shall publish a new announcement which will be on display for a period of time that the teacher chose.

****6.** Check Announcements **

6.1.	Teacher shall check all published announcements. 

6.1.1.	If there are no announcements, a message will be displayed in the middle of the screen.

****7.** Edit an Announcement **

7.1. Teacher shall modify his/her published announcements.

7.1.1. The teacher shall update his/her published announcement information.

7.1.2. The teacher shall remove his/her published announcement.

**8. Logout**

8.1. Teacher shall exit from the system.

8.1.1. A message will be displayed for 3 seconds to show the logout is successful.

### 4.1.3. Touchscreen Use Case	

* Check Announcements
* Check the Teacher’s Timetable
* Send an Email
* Fill the Email Address
* Take a Picture
* Navigate Between the Menus


#### 4.1.3.1. Diagram
![](https://image.ibb.co/iaPemT/Touchscreen.jpg)

_Figure 3:_ Touchscreen Use Case

#### 4.1.3.2. Brief Description

* Check Announcements: Students can check published announcements by the teacher.
* Fill the Email Address: To be able to send a message, the student must enter his/her e- mail address.
* Check the Teacher’s Timetable: Student can check teacher’s timetable.
* Send an Email: Students can send messages to teachers using already determined message templates.
* Take a Picture: After filling the email address, the student must confirm to take his/her photograph for sending an email.
* Navigate Between the Menus: The student can navigate between different menus to perform different actions.

#### 4.1.3.3. Initial Step by Step Description

**1. Check Announcements**

1.1. Student shall check the announcements published by the teacher.

1.1.1. If there are no announcements, a message will be displayed in the middle of the screen.

**2. Fill the Email Address**

2.1. Student shall fill the textbox placed in the top-left corner of the screen with his/her email address.

**3. Check the Teacher’s Timetable**
 
3.1.	Student shall check teacher’s timetable.

**4. Send an Email**

4.1. Student shall send a message to the teacher.

4.1.1. If the filled email address is invalid, an error message will be displayed under the textbox for 5 seconds.

4.1.2. The student shall choose one of the already determined message templates to send it to the teacher.

**5. Take a Picture**

5.1.	Student shall take a picture in front of touchscreen.

5.1.1.	After filling the email address, the student must confirm to take his/her photograph for sending an email in 

**6. Navigate Between the Menus**

6.1. Student shall change the pages by using the right and left arrows placed on the right and left-hand sides of the screen.

## 4.2. Performance Requirement
The touchscreen’s response time must be immediate to increase usability. Also, the connections between Raspberry Pi, touchscreen, database server, webpage and web servers must be smooth without any latency to prevent the loss of data and keep the flow of usage going.

## 4.3. Security Requirements
The messages which will be sent to the teacher will only include templates determined by the admin to prevent inappropriate messages. To be able to send a message to the teacher, the student must enter his/her e-mail and password before sending an e-mail.

## 4.4. Software Quality Attributes

### 4.4.1. Adaptability
Since there will be three different roles for this project, the system will adapt itself for the use of those different roles by asking for approvals. 

### 4.4.2. Portability
* Adroit System for Online Time Table and Announcement is implemented using Raspberry Pi.
* The project can mainly be used with Raspberry Pi but other microcomputers or microprocessors like Arduino can also be used for implementing this project.

### 4.4.3. Usability
* There are 3 different user roles that can use this system.

* Teachers have 3 different actions to perform which requires a login operation.
     
     o	Edit Timetable.
     
     o	Publish announcements.

     o	Check received messages.

* Students have 3 different actions to perform.

     o	Send a message to the teacher which requires an authentication with e-mail and password.

     o	Check announcements.

     o	Navigate between the menus using the touchscreen.

* Admins have 2 different actions to perform which requires a login operation.

     o	Add a teacher to the database.

     o	Verify a newly registered device.
 
# 5. Appendix C: To Be Determined List

* Communication Interfaces
* Safety Requirements
* Software Quality Requirements

   o	Flexibility

   o	Interoperability

   o	Maintainability

   o	Portability

   o	Reliability

   o	Reusability

   o	Robustness

   o	Testability

