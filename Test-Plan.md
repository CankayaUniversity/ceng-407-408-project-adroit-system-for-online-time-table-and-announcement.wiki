# **Adroit System for Online Time Table and Announcement**

Timur ATİLA c1311006@student.cankaya.edu.tr

Özlem KILIÇ c1311030@student.cankaya.edu.tr

Hatice Nazlı KUŞ c1311037@student.cankaya.edu.tr

Utku KILAVUZ c1411031@student.cankaya.edu.tr

# **Table Of Contents**

1.[INTRODUCTION](#1-introduction)

1.1	[Version Control](#11-version-control)

1.2	[Overview](#12-overview)

1.3	[Scope](#13-scope)

1.4	[Terminology](#14-terminology)

2.[FEATURES TO BE TESTED](#2-features-to-be-tested)

2.1	[Graphical User Interface (GUI)](#21-graphical-user-interface-(-gui-))

2.2	[Mobile Application (MA)](#22-mobile-application-(-ma-))

2.3	[Website (WS)](#23-website-(-ws-))

3.[ITEM PASS/FAIL CRITERIA](#3-item-pass-/-fail-criteria)

3.1	[Exit Criteria](#31-exit-criteria)

4.[REFERENCES](#4-references)

5.[TEST DESIGN SPECIFICATION](#5-test-design-specification)

5.1	[Graphical User Interface (GUI)](#51-graphical-user-interface-(-gui-))

5.1.1 [Sub Features to be Tested](#511-sub-features-to-be-tested)

5.1.2 [Test Cases](#512-test-cases)

5.2	[Mobile Application (MA)](#52-mobile-application-(-ma-))

5.2.1 [Sub Features to be Tested](#521-sub-features-to-be-tested)

5.2.2 [Test Cases](#522-test-cases)

5.3	[Website (WS)](#53-website-(-ws-))

5.3.1 [Sub Features to be Tested](#531-sub-features-to-be-tested)

5.3.2 [Test Cases](#532-test-cases)

5.4	[Connection (CNC)](#54-connection-(-cnc-))

5.4.1 [Sub Features to be Tested](#541-sub-features-to-be-tested)

5.5	[Equipment (EQ)](#55-equipment-(-eq-))

5.5.1 [Sub Features to be Tested](#551-sub-features-to-be-tested)

6.[DETAIL TEST CASES](#5-detailed-test-cases)

6.1	[GUI.R_BTN.01](#61-gui-.-r-_-btn-.-01)      
6.2	[GUI.L_BTN.01](#61-gui-.-r-_-btn-.-01)   
6.3	[GUI.TP_TS.01](#61-gui-.-r-_-btn-.-01)   
6.4	[GUI.EP_TS.01](#61-gui-.-r-_-btn-.-01)   
6.5	[GUI.EP_TS.02](#61-gui-.-r-_-btn-.-01)   
6.6	[GUI.EP_TS.03](#61-gui-.-r-_-btn-.-01)   
6.7	[GUI.EP_NP_TS.01](#61-gui-.-r-_-btn-.-01)   
6.8	[GUI.EP_NP_TS.02](#61-gui-.-r-_-btn-.-01)   
6.9	[GUI.EP_NP_DB_TS.01](#61-gui-.-r-_-btn-.-01)   
6.10	[GUI.EP_NP_DB_TS.02](#61-gui-.-r-_-btn-.-01)   
6.11	[GUI.EP_NP_RB_TS.01](#61-gui-.-r-_-btn-.-01)   
6.12	[GUI.EP_NP_RB_TS.02](#61-gui-.-r-_-btn-.-01)   
6.13	[GUI.EP_TB_TS.01](#61-gui-.-r-_-btn-.-01)   
6.14	[GUI.EP_TB_TS.02](#61-gui-.-r-_-btn-.-01)   
6.15	[GUI.AP_TS.01](#61-gui-.-r-_-btn-.-01)   
6.16	[GUI. LGN_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.17	[GUI. EM_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.18	[GUI.EM_INB_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.19	[GUI.IP_SLC_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.20	[GUI.IP_REP_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.21	[GUI.IP_SND_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.22	[GUI.IP_SND_BTN_WS.02](#61-gui-.-r-_-btn-.-01)   
6.23	[GUI.IP_SND_BTN_WS.03](#61-gui-.-r-_-btn-.-01)   
6.24	[GUI.IP_EXT_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.25	[GUI.IP_DEL_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.26	[GUI.IP_DEL_BTN_WS.02](#61-gui-.-r-_-btn-.-01)   
6.27	[GUI.EM_SM_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.28	[GUI.SM_DEL_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.29	[GUI.SM_DEL_BTN_WS.02](#61-gui-.-r-_-btn-.-01)   
6.30	[GUI.EM_TRS_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.31	[GUI.TRS_DEL_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.32	[GUI.TRS_DEL_BTN_WS.02](#61-gui-.-r-_-btn-.-01)   
6.33	[GUI.EM_WBM_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.34	[GUI.A_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.35	[GUI. T_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.36	[GUI.TP_ADD_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.37	[GUI.TP_ADD_BTN_WS.02](#61-gui-.-r-_-btn-.-01)   
6.38	[GUI.TP_ADD_BTN_WS.03](#61-gui-.-r-_-btn-.-01)   
6.39	[GUI.TP_ADD_BTN_WS.04](#61-gui-.-r-_-btn-.-01)   
6.40	[GUI.TP_RES_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.41	[GUI. LG_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.42	[GUI. VD_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.43	[GUI.VD_V_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.44	[GUI. AT_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.45	[GUI.AT_M_BTN_WS.01](#61-gui-.-r-_-btn-.-01)   
6.46	[GUI. LGN_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.47	[GUI. EM_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.48	[GUI.EP_REP_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.49	[GUI. A_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.50	[GUI.A_PA_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.51	[GUI.PA_P_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.52	[GUI.A_EDT_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.53	[GUI.EA_U_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.54	[GUI.EA_DEL_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.55	[GUI. T_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.56	[GUI.TP_T_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.57	[GUI.TP_W_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.58	[GUI.TP_TH_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.59	[GUI.TP_F_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.60	[GUI.TP_ADD_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.61	[GUI.TP_ADD_BTN_MA.02](#61-gui-.-r-_-btn-.-01)   
6.62	[GUI.TP_ADD_BTN_MA.03](#61-gui-.-r-_-btn-.-01)   
6.63	[GUI.TP_ADD_BTN_MA.04](#61-gui-.-r-_-btn-.-01)   
6.64	[GUI. LG_BTN_MA.01](#61-gui-.-r-_-btn-.-01)   
6.65	[MA.LGN.01](#61-gui-.-r-_-btn-.-01)   
6.66	[MA.LGN.02](#61-gui-.-r-_-btn-.-01)   
6.67	[MA.LGN.03](#61-gui-.-r-_-btn-.-01)   
6.68	[MA.LGN.04](#61-gui-.-r-_-btn-.-01)   
6.69	[MA.EM.01](#61-gui-.-r-_-btn-.-01)   
6.70	[MA.AN.01](#61-gui-.-r-_-btn-.-01)   
6.71	[MA.AN.02](#61-gui-.-r-_-btn-.-01)   
6.72	[MA.TT.01](#61-gui-.-r-_-btn-.-01)   
6.73	[MA.TT.02](#61-gui-.-r-_-btn-.-01)   
6.74	[WS.LGN.01](#61-gui-.-r-_-btn-.-01)   
6.75	[WS.LGN 02](#61-gui-.-r-_-btn-.-01)   
6.76	[WS.LGN.03](#61-gui-.-r-_-btn-.-01)   
6.77	[WS.LGN.04](#61-gui-.-r-_-btn-.-01)   
6.78	[WS.EM.01](#61-gui-.-r-_-btn-.-01)   
6.79	[WS.AN.01](#61-gui-.-r-_-btn-.-01)   
6.80	[WS.AN.02](#61-gui-.-r-_-btn-.-01)   
6.81	[WS.TT.01](#61-gui-.-r-_-btn-.-01)   
6.82	[WS.TT.02](#61-gui-.-r-_-btn-.-01)   
6.83	[WS.AT.01](#61-gui-.-r-_-btn-.-01)   
6.84	[WS.VD.01](#61-gui-.-r-_-btn-.-01)   
6.85	[CNC.DB.01](#61-gui-.-r-_-btn-.-01)   
6.86	[CNC.DB.02](#61-gui-.-r-_-btn-.-01)   
6.87	[CNC.WSVR.01](#61-gui-.-r-_-btn-.-01)   
6.88	[CNC.WSVR.02](#61-gui-.-r-_-btn-.-01)   
6.89	[EQ.MS.01](#61-gui-.-r-_-btn-.-01)   
6.90	[EQ.MS.02](#61-gui-.-r-_-btn-.-01)   
6.91	[EQ.MS.03](#61-gui-.-r-_-btn-.-01)   
6.92	[EQ.MS.04](#61-gui-.-r-_-btn-.-01)   
6.93	[EQ.CMR.01](#61-gui-.-r-_-btn-.-01)   
6.94	[EQ.CMR.02](#61-gui-.-r-_-btn-.-01)   

# 1.	INTRODUCTION
## 1.1 	Version Control
![](https://i.imgur.com/QZxAFSE.png)
		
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
 
# 5.	TEST DESIGN SPECIFICATION
## 5.1 	Graphical User Interface (GUI)
### 5.1.1 Sub Features to be Tested
#### 5.1.1.1	Right Arrow Button on Touchscreen (GUI.R_BTN)
Students can navigate between the pages by using right arrow button.
#### 5.1.1.2	Left Arrow Button on Touchscreen (GUI.L_BTN)
Students can navigate between the pages by using left arrow button.
#### 5.1.1.3	Timetable Panel on Touchscreen (GUI.TP_TS)
Timetable of the teacher will be displayed to the students on the main page of the touchscreen. 
#### 5.1.1.4	Email Panel on Touchscreen (GUI.EP_TS)
Students can send an email to the teacher by selecting a template message and typing in their email address.
#### 5.1.1.5	Template Button on Email Panel (GUI.EP_TB_TS)
Students can select one of four template messages by clicking on the selected one.
#### 5.1.1.6	Numpad on Email Panel (GUI.EP_NP_TS)
Students can enter their student numbers by clicking the numbers on the numpad.
#### 5.1.1.7	Del Button on Numpad on Email Panel (GUI.EP_NP_DB_TS)
Students can delete a number they entered by clicking the del button.
#### 5.1.1.8	Res Button on Numpad on Email Panel (GUI.EP_NP_RB_TS)
Students can delete all the entered numbers by clicking the res button.
#### 5.1.1.9	Announcement Panel on Touchscreen (GUI.AP_TS)
Announcements published by the teacher will be displayed to the students on announcement panel.
#### 5.1.1.10	Login Button on Website (GUI.LGN_BTN_WS)
Admins and teachers have to login to the system by entering email and password for performing various actions by clicking login button.
#### 5.1.1.11	Email Button on Website (GUI.EM_BTN_WS)
Teachers can go to emails page by clicking the email button.
#### 5.1.1.12	Inbox Button on Email Page (GUI.EM_INB_BTN_WS)
Teachers can see the received emails by clicking the inbox button on the email page.
#### 5.1.1.13	Select Button on Inbox Page (GUI.IP_SLC_BTN_WS)
Teachers can select any emails to perform actions by clicking the select button appearing on the gridview.
#### 5.1.1.14	Reply Button on Inbox Page (GUI.IP_REP_BTN_WS)
After clicking on the select button, teachers can reply an email by clicking the reply button appearing on the gridview.
#### 5.1.1.15	Send Button on Inbox Page (GUI.IP_SND_BTN_WS)
After clicking the reply button, the teachers can send replies to the students by writing an email content and clicking the send button.
#### 5.1.1.16	Exit Button on Inbox Page (GUI.IP_EXT_BTN_WS)
After clicking the select button, the teacher can choose not to perform any action by clicking the exit button appearing on the gridview.
#### 5.1.1.17	Delete Button on Inbox Page (GUI.IP_DEL_BTN_WS)
After selecting emails by clicking on the checkboxes, the teachers can delete the selected emails by clicking the delete button.
#### 5.1.1.18	Sent Mail Button on Email Page (GUI.EM_SM_BTN_WS)
Teachers can see the emails sent to the students by clicking the sent mail button.
#### 5.1.1.19	Delete Button on Sent Mail Page (GUI.SM_DEL_BTN_WS)
After selecting emails by clicking on the checkboxes, the teachers can delete the selected emails by clicking the delete button.
#### 5.1.1.20	Trash Button on Email Page (GUI.EM_TRS_BTN_WS)
Teachers can see the deleted emails by clicking the trash button.
#### 5.1.1.21	Delete Button on Trash Page (GUI.TRS_DEL_BTN_WS)
After selecting emails by clicking on the checkboxes, the teachers can delete the selected emails permanently by clicking the delete button.
#### 5.1.1.22	Webmail Button on Email Page (GUI.EM_WBM_BTN_WS)
Teachers can go to Çankaya University Webmail service by clicking the webmail button.
#### 5.1.1.23	Announcements Button on Website (GUI.A_BTN_WS)
Teachers can go to announcement page by clicking announcements button.
#### 5.1.1.24	All Announcements Button on Announcements Page (GUI.A_AA_BTN_WS)
Teachers can see all the published announcements by clicking the all announcements button.
#### 5.1.1.25	Edit Announcements Button on Announcements Page (GUI.A_EA_BTN_WS)
Teachers can go to edit announcements page by clicking the edit announcement button.
#### 5.1.1.26	Select Button on Edit Announcements Page (GUI.EA_SLC_BTN_WS)
Teachers can select any announcement to perform actions by clicking the select button appearing on the grid view.
#### 5.1.1.27	Update Announcement Button on Edit Announcements Page (GUI.EA_UA_BTN_WS)
After clicking the select button, teachers can update their announcement content via textboxes and by clicking the update announcements button.
#### 5.1.1.28	Exit Button on Edit Announcements Page (GUI.EA_EXT_BTN_WS)
After clicking the select button, the teacher can choose not to perform any action by clicking the exit button appearing on the gridview.
#### 5.1.1.29	Remove Button on Edit Announcements Page (GUI.EA_RM_BTN_WS)
Teachers can remove an announcement by clicking the remove button appearing on the gridview.
#### 5.1.1.30	New Announcement Button on Announcements Page (GUI.A_NA_BTN_WS)
Teachers can go to publish announcements page by clicking the new announcement button.
#### 5.1.1.31	Publish Button on New Announcement Page (GUI.NA_PBL_BTN_WS)
Teachers can publish a new announcement after filling the content textbox, selecting an expire date and clicking the publish button.
#### 5.1.1.32	Timetable Button on Website (GUI.T_BTN_WS)
Teachers can go to timetable page by clicking timetable button.
#### 5.1.1.33	Add Button on Timetable Page (GUI.TP_ADD_BTN_WS)
Teachers can add extra hours to their timetables by selecting the day, hour and the extra item from the drop-down lists and clicking on the add button.
#### 5.1.1.34	Reset Button on Timetable Page (GUI.TP_RES_BTN_WS)
Teachers can delete all the added extra hours by clicking the reset button.
#### 5.1.1.35	Logout Button on Website (GUI.LG_BTN_WS)
Admins and Teachers can logout from the system by clicking logout button.
#### 5.1.1.36	Verify the Device Button on Website (GUI.VD_BTN_WS)
Admins can go to verify the device page by clicking verify the device button.
#### 5.1.1.37	Verify Button on Verify the Device Page (GUI.VD_V_BTN_WS)
Admins can verify a device by typing in a code for the device by clicking the verify button.
#### 5.1.1.38	Add a Teacher Button on Website (GUI.AT_BTN_WS)
Admins can go to add a teacher page by clicking add a teacher button.
#### 5.1.1.39	Match Button on Add a Teacher Page (GUI.AT_M_BTN_WS)
Admins can match available teachers and devices by selecting a teacher and a device from dropdown lists and clicking the match button.
#### 5.1.1.40	Homepage Button on Website (GUI.HP_BTN_WS)
Teachers and admins can go to their respective homepages by clicking the homepage button.
#### 5.1.1.41	Login Button on Mobile Application (GUI.LGN_BTN_MA)
Teachers have to login to the system by entering email and password for performing various actions by clicking login button.
#### 5.1.1.42	Check Email Button on Mobile Application (GUI.EM_BTN_MA)
Teachers can go to check email page by clicking the check email button.
#### 5.1.1.43	Reply Button on Email Page (GUI.EP_REP_BTN_MA)
Teachers can reply an email by typing in the sender’s email address and the message content.
#### 5.1.1.44	Announcements Button on Mobile Application (GUI.A_BTN_MA)
Teachers can go to announcements page by clicking announcements button.
#### 5.1.1.45	Publish an Announcement Button on Announcement Page (GUI.A_PA_BTN_MA)
Teachers can go to publish an announcement page by clicking publish an announcement button.
#### 5.1.1.46	Publish Button on Publish an Announcement Page (GUI.PA_P_BTN_MA)
Teachers can publish a new announcement after entering a content, selecting an expiry date and clicking the publish button.
#### 5.1.1.47	Edit Announcement Button on Announcement Page (GUI.A_EDT_BTN_MA)
Teachers can go to edit announcement page by clicking edit announcement button.
#### 5.1.1.48	Update Button on Edit Announcement Page (GUI.EA_U_BTN_MA)
Teachers can update a selected announcement by entering a new content and clicking on the update button.
#### 5.1.1.49	Delete Button on Edit Announcement Page (GUI.EA_DEL_BTN_MA)
Teachers can delete a selected announcement by clicking on the delete button.
#### 5.1.1.50	Timetable Button on Mobile Application (GUI.T_BTN_MA)
Teachers can go to timetable page by clicking timetable button.
#### 5.1.1.51	Tuesday Button on Timetable Page (GUI.TP_T_BTN_MA)
Teachers can see their timetable for Tuesday by clicking the Tuesday button.
#### 5.1.1.52	Wednesday Button on Timetable Page (GUI.TP_W_BTN_MA)
Teachers can see their timetable for Wednesday by clicking the Wednesday button.
#### 5.1.1.53	Thursday Button on Timetable Page (GUI.TP_TH_BTN_MA)
Teachers can see their timetable for Thursday by clicking the Thursday button.
#### 5.1.1.54	Friday Button on Timetable Page (GUI.TP_F_BTN_MA)
Teachers can see their timetable for Friday by clicking the Friday button.
#### 5.1.1.55	Add Button on Timetable Page (GUI.TP_ADD_BTN_MA)
Teachers can add extra hours to their timetables by selecting the day, hour and the extra item from the drop-down lists and clicking on the add button.
#### 5.1.1.56	Logout Button on Mobile Application (GUI.LG_BTN_MA)
Teachers can logout from the system by clicking logout button.

### 5.1.2 Test Cases

![](https://imgur.com/a/WcD0Zqt)
![](https://i.imgur.com/2EmgN72.png)
![](https://i.imgur.com/uHxuMrB.png)
![](https://i.imgur.com/fxC2XKr.png)
![](https://i.imgur.com/xoT9DBh.png)
![](https://i.imgur.com/ZARPM8d.png)
![](https://i.imgur.com/1556WjM.png)
![](https://i.imgur.com/CSS6UqX.png)
![](https://i.imgur.com/o2HPVb9.png)
![](https://i.imgur.com/zcwKWrD.png)
![](https://i.imgur.com/NZsM4Vo.png)
![](https://i.imgur.com/IIgavqF.png)
![](https://i.imgur.com/vdxkYE8.png)
![](https://i.imgur.com/HK1TsWA.png)
![](https://i.imgur.com/eeVG8jp.png)


## 5.2 	Mobile Application (MA) 
### 5.2.1 Sub Features to be Tested
#### 5.2.1.1	Login (MA.LGN)
When entering the system, login page will appear. To access further features login operation must be successful.
#### 5.2.1.2	Email (MA.EM)
The name of the sender, time sent and the content of the email will be displayed to the teacher. Also, teachers can send replies to those emails. 
#### 5.2.1.3	Announcement (MA.AN)
Teachers can see all the announcements publish before and publish a new one.
#### 5.2.1.4	Timetable (MA.TT)
Teachers can see their current time table and make changes on it.
### 5.2.2 Test Cases

![](https://i.imgur.com/8Zom5CN.png)
![](https://i.imgur.com/6xaU57n.png)

## 5.3 	Website (WS)
### 5.3.1 Sub Features to be Tested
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

![](https://i.imgur.com/RqhjcGp.png)
![](https://i.imgur.com/Mmp4Efh.png)

## 5.4 	Connection (CNC)
### 5.4.1 Sub Features to be Tested
#### 5.4.1.1	Database (CNC.DB)
To get certain information, database connection must be enabled.
#### 5.4.1.2	Web Server (CNC.WSVR)
To enable real time communication, connection to a web server with a protocol must be enabled.

![](https://i.imgur.com/5b9XhU2.png)

## 5.5 	Equipment (EQ)
### 5.5.1 Sub features to be tested
#### 5.5.1.1	Motion Sensor (EQ.MS)
The device will get into sleep mode when there is no one in front of it and it will start to operate if someone comes in front of it.
#### 5.5.1.2	Camera (EQ.CMR)
When someone chooses to send an email to the teacher, the camera will take the picture of him/her.

![](https://i.imgur.com/dqNapba.png)
# 6.	DETAIL TEST CASES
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
## 6.7 GUI.EP_NP_TS.01
![](https://i.imgur.com/KDMLtEA.png)
## 6.8 	GUI.EP_NP_TS.02
![](https://i.imgur.com/tsxJdj9.png)
## 6.9 	GUI.EP_NP_DB_TS.01
![](https://i.imgur.com/xtDM9qU.png)
## 6.10 	GUI.EP_NP_DB_TS.02
![](https://i.imgur.com/ZWAly1b.png)
## 6.11 	GUI.EP_NP_RB_TS.01
![](https://i.imgur.com/F2HMDZ3.png)
## 6.12 	GUI.EP_NP_RB_TS.02
![](https://i.imgur.com/gWYFBM0.png)
## 6.13 	GUI.EP_TB_TS.01
![](https://i.imgur.com/x6nJBFt.png)
## 6.14 	GUI.EP_TB_TS.02
![](https://i.imgur.com/lgnjDhR.png)
## 6.15 	GUI.AP_TS.01
![](https://i.imgur.com/jECjQFw.png) 
## 6.16 	GUI. LGN_BTN_WS.01
![](https://i.imgur.com/sb70MkG.png)
## 6.17 	GUI. EM_BTN_WS.01
![](https://i.imgur.com/sOsmKOP.png)
## 6.18 	GUI.EM_INB_BTN_WS.01
![](https://i.imgur.com/1reYAKf.png)
## 6.19 	GUI.IP_SLC_BTN_WS.01
![](https://i.imgur.com/hB8WdUj.png)
## 6.20 	GUI.IP_REP_BTN_WS.01
![](https://i.imgur.com/4v7yAPm.png)
## 6.21 	GUI.IP_SND_BTN_WS.01
![](https://i.imgur.com/iE2Ctil.png)
## 6.22 	GUI.IP_SND_BTN_WS.02
![](https://i.imgur.com/BHYXtk8.png)
## 6.23 	GUI.IP_SND_BTN_WS.03
![](https://i.imgur.com/DVP8dkI.png)
## 6.24 	GUI.IP_EXT_BTN_WS.01
![](https://i.imgur.com/No7zMCM.png)
## 6.25 	GUI.IP_DEL_BTN_WS.01
![](https://i.imgur.com/owyfXaP.png)
## 6.26 	GUI.IP_DEL_BTN_WS.02
![](https://i.imgur.com/LNKLQvE.png)
## 6.27 	GUI.EM_SM_BTN_WS.01
![](https://i.imgur.com/eVyCVlv.png) 
## 6.28 	GUI.SM_DEL_BTN_WS.01
![](https://i.imgur.com/MJArW4V.png)
## 6.29 	GUI.SM_DEL_BTN_WS.02
![](https://i.imgur.com/OxU7GGA.png)
## 6.30 	GUI.EM_TRS_BTN_WS.01
![](https://i.imgur.com/Ky7rc7g.png)
## 6.31 	GUI.TRS_DEL_BTN_WS.01
![](https://i.imgur.com/NL5H7rJ.png)
## 6.32 	GUI.TRS_DEL_BTN_WS.02
![](https://i.imgur.com/AWk51d6.png)
## 6.33 	GUI.EM_WBM_BTN_WS.01
![](https://i.imgur.com/Ni0XYkv.png)
## 6.34 	GUI.A_BTN_WS.01
![](https://i.imgur.com/Q7hSYrB.png)
## 6.35 	GUI. T_BTN_WS.01
![](https://i.imgur.com/oJtFS7m.png)
## 6.36 	GUI.TP_ADD_BTN_WS.01
![](https://i.imgur.com/7bnTisL.png)
## 6.37 	GUI.TP_ADD_BTN_WS.02
![](https://i.imgur.com/5mFHYE2.png)
## 6.38 	GUI.TP_ADD_BTN_WS.03
![](https://i.imgur.com/m9cb3VS.png)
## 6.39 	GUI.TP_ADD_BTN_WS.04
![](https://image.ibb.co/kLmJfo/60.png)
## 6.40 	GUI.TP_RES_BTN_WS.01
![](https://image.ibb.co/iQo9mT/61.png)
## 6.41 	GUI. LG_BTN_WS.01
![](https://image.ibb.co/m0uh6T/62.png)
## 6.42 	GUI. VD_BTN_WS.01
![](https://image.ibb.co/iomvRT/63.png)
## 6.43 	GUI.VD_V_BTN_WS.01
![](https://image.ibb.co/eLHr0o/64.png)
## 6.44 	GUI.AT_BTN_WS.01
![](https://image.ibb.co/iDJLt8/65.png)
## 6.45 	GUI.AT_M_BTN_WS.01
![](https://image.ibb.co/f1AYD8/66.png)
## 6.46 	GUI.LGN_BTN_MA.01
![](https://image.ibb.co/k4eh6T/67.png)
## 6.47 	GUI.EM_BTN_MA.01
![](https://image.ibb.co/iwSoD8/68.png)
## 6.48 	GUI.EP_REP_BTN_MA.01
![](https://image.ibb.co/neNoD8/69.png)
## 6.49 	GUI.A_BTN_MA.01
![](https://image.ibb.co/eKkQt8/70.png)
## 6.50 	GUI.A_PA_BTN_MA.01
![](https://image.ibb.co/daSYfo/71.png)
## 6.51 	GUI.PA_P_BTN_MA.01
![](https://image.ibb.co/j3WWY8/72.png)
## 6.52 	GUI.A_EDT_BTN_MA.01
![](https://image.ibb.co/kyaKLo/73.png)
## 6.53 	GUI.EA_U_BTN_MA.01
![](https://image.ibb.co/bz0VRT/74.png)
## 6.54 	GUI.EA_DEL_BTN_MA.01
![](https://image.ibb.co/hAEeLo/75.png)
## 6.55 	GUI. T_BTN_MA.01
![](https://image.ibb.co/kaAfRT/76.png)
## 6.56 	GUI.TP_T_BTN_MA.01
![](https://image.ibb.co/mf6Ft8/77.png)
## 6.57 	GUI.TP_W_BTN_MA.01
![](https://image.ibb.co/hTyTD8/78.png)
## 6.58 	GUI.TP_TH_BTN_MA.01
![](https://image.ibb.co/bN6LRT/79.png)
## 6.59 	GUI.TP_F_BTN_MA.01
![](https://image.ibb.co/c1X5t8/80.png)
## 6.60 	GUI.TP_ADD_BTN_MA.01
![](https://image.ibb.co/f2uDfo/81.png)
## 6.61 	GUI.TP_ADD_BTN_MA.02
![](https://image.ibb.co/hjkKLo/82.png)
## 6.62 	GUI.TP_ADD_BTN_MA.03
![](https://image.ibb.co/eACMY8/83.png)
## 6.63 	GUI.TP_ADD_BTN_MA.04
![](https://image.ibb.co/kqU1Y8/84.png)
## 6.64 	GUI. LG_BTN_MA.01
![](https://image.ibb.co/epSzLo/85.png)
## 6.65 	MA.LGN.01
![](https://image.ibb.co/d4vVRT/86.png)
## 6.66 	MA.LGN.02
![](https://image.ibb.co/mofat8/87.png)
## 6.67 	MA.LGN.03
![](https://image.ibb.co/iryjmT/88.png)
## 6.68 	MA.LGN.04
![](https://image.ibb.co/ibJ60o/89.png)	
## 6.69 	MA.EM.01
![](https://image.ibb.co/ikZeLo/90.png)
## 6.70 	MA.AN.01
![](https://image.ibb.co/gaAat8/91.png)
## 6.71 	MA.AN.02
![](https://image.ibb.co/f8s5t8/92.png)
## 6.72 	MA.TT.01
![](https://image.ibb.co/fVFfRT/93.png)
## 6.73 	MA.TT.02
![](https://image.ibb.co/ib1yD8/94.png)
## 6.74 	WS.LGN.01
![](https://image.ibb.co/bRQ3fo/95.png)
## 6.75 	WS.LGN 02
![](https://image.ibb.co/ds4w0o/96.png)
## 6.76 	WS.LGN.03
 ![](https://image.ibb.co/mVpkt8/97.png)
## 6.77 	WS.LGN.04
![](https://image.ibb.co/m7R9Lo/98.png)	
## 6.78 	WS.EM.01
![](https://image.ibb.co/hmsifo/99.png)
## 6.79 	WS.AN.01
![](https://image.ibb.co/m94qRT/100.png)
## 6.80 	WS.AN.02
![](https://image.ibb.co/jrxoD8/101.png)
## 6.81 	WS.TT.01
![](https://image.ibb.co/cZdvt8/102.png)
## 6.82 	WS.TT.02
![](https://image.ibb.co/bQxYfo/103.png)
## 6.83 	WS.AT.01
![](https://image.ibb.co/n0rb0o/104.png)
## 6.84 	WS.VD.01
![](https://image.ibb.co/diWyD8/105.png)
## 6.85 	CNC.DB.01
![](https://image.ibb.co/ntuw0o/106.png)
## 6.86 	CNC.DB.02
![](https://image.ibb.co/jgm9Lo/107.png)
## 6.87 	CNC.WSVR.01
![](https://image.ibb.co/f5UULo/108.png)
## 6.88 	CNC.WSVR.02
![](https://image.ibb.co/kzTOfo/109.png)
## 6.89 	EQ.MS.01
![](https://image.ibb.co/cmVfRT/110.png)
## 6.90 	EQ.MS.02
![](https://image.ibb.co/eyRLRT/111.png)
## 6.91 	EQ.MS.03
![](https://image.ibb.co/gvx5t8/112.png)
## 6.92 	EQ.MS.04
![](https://image.ibb.co/mgD0RT/113.png)
## 6.93 	EQ.CMR.01
![](https://image.ibb.co/juypLo/114.png)
## 6.94 	EQ.CMR.02
![](https://image.ibb.co/mMLQt8/115.png)