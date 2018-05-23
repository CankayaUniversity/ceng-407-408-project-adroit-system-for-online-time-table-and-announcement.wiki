# **User Manual**      
##  Table Of Contents

##  1.[Overview](#1-overview)   

##  2.[User Interface & How to Use](#2-how-to-use)   

##  2.1.[Website](#2.1-website)    

##  2.2.[Touchscreen](#2.2-touchscreen)    

##  2.3.[Mobile Application](#2.3-mobile-application)  
  
##  1. Overview

Adroit System for Online Time Table and Announcement is a real-time communication and an informative project that aims to replace the current paper-based announcement and time table methods. Another objective is to ease the communication between the teachers and students by using real-time communication. There will be different interfaces for students and teachers.
 
On students’ side, they will only be able to interact with the touchscreen. They will be able to send messages to the teacher by using already determined message templates to avoid objectionable content, see the teacher’s time table, announcements and if published.

On teachers’ side, by using the Wi-Fi connection between Raspberry Pi and their PC or mobile application, they will be able to make changes to their time table such as adding meetings, office hours, rendezvous for meeting students, publishing new announcements. To be able to do all these actions, teachers must login to their pre-determined accounts. These accounts will be created to prevent students using those abilities.

On admins’ side, by using the website, they will be able to add a teacher to the database and to verify the device.
# 2. User Interface & How to Use
## 2.1 Website
The website has been implemented for the use of teachers and admins. According to user type, the pages they use will change. First of all, all users have to login to the system by entering email and password for performing various actions by clicking login button (Figure 1). If user clicks on the remember me box, the user name will be automatically written on the next login. 


![Figure 1: Website- Login](https://i.imgur.com/sivIslN.png)   
_Figure 1: Website-Login_   


If you are a teacher, you will see and use this homepage (Figure 2). There are four buttons; timetable button, announcements button, email button and logout button. You can go to timetable page by clicking timetable button. You can go to announcement page by clicking announcement button. You can go to emails page by clicking the email button. You can logout from the system by clicking logout button.

![Figure 2: Website-TeacherHomepage ](https://i.imgur.com/6TrxkzO.png)   
_Figure 2: Website-TeacherHomepage_     


This page is the Timetable Page (Figure 3). You can add extra hours into your timetable by selecting day, hour and content. Also, you can delete all the added extra hours in Timetable page. By clicking homepage button, you come back to Teacher Homepage (Figure 2).   


![Figure 3: Website-Timetable ](https://i.imgur.com/IFYNq42.png)
_Figure 3: Website-Timetable_   


This page is the Announcement Page (Figure 4). You can see all the published announcements with their published date by clicking the all announcements button. If the ‘Last Day’ warning it appears for any announcement, it is the last day for this announcement before it expires.  
 

![Figure 4: Website- Announcement](https://i.imgur.com/O5pOVog.png)
_Figure 4: Website-Announcement_   


You can go to edit announcements page by clicking the edit announcement button. This page is the Edit Announcements Page (Figure 5). You can select any announcement to perform actions by clicking the select button appearing on the gridview. After clicking the select button, you can update your announcement content via textboxes and by clicking the update announcements button. After clicking the select button, you can choose not to perform any action by clicking the exit button appearing on the gridview. You can remove an announcement by clicking the remove button appearing on the gridview.   


![Figure 5: Website- EditAnnouncement](https://i.imgur.com/3fGzeA9.png)
_Figure 5: Website-EditAnnouncement_   


You can go to publish announcements page by clicking the new announcement button. This page is the New Announcement Page (Figure 6). You can publish a new announcement after filling the content textbox, selecting an expire date and clicking the publish button.   


![Figure 6: Website- NewAnnouncement](https://i.imgur.com/HVQdayM.png)
_Figure 6: Website-NewAnnouncement_   


You can go to emails page by clicking the email button. You can see the received emails by clicking the inbox button on the email page. This is the Inbox Page (Figure 7).  You can select any emails to perform actions by clicking the select button appearing on the gridview. You can go to Çankaya University Webmail service by clicking the webmail button.   


![Figure 7: Website- Email](https://i.imgur.com/t58X9o5.png)
_Figure 7: Website-Email_   


After clicking on the select button, you can reply an email by clicking the reply button appearing on the gridview. After clicking the reply button, you can send replies to the students by writing an email content and clicking the send button. After clicking the select button, you can choose not to perform any action by clicking the exit button appearing on the gridview. After selecting emails by clicking on the checkboxes, you can delete the selected emails by clicking the delete button. (Figure 8)   


![Figure 8: Website- ReplyEmail](https://i.imgur.com/AbRPipJ.png)
_Figure 8: Website-ReplyEmail_   


You can see the emails sent to the students by clicking the sent mail button. This is the Sent Mail Page (Figure 9). After selecting emails by clicking on the checkboxes, you can delete the selected emails by clicking the delete button.   


![Figure 9: Website- SentEmail](https://i.imgur.com/mSk1oSw.png)
_Figure 9: Website-SentEmail_   


You can see the deleted emails by clicking the trash button. This is the Trash Page (Figure 10). After selecting emails by clicking on the checkboxes, you can delete the selected emails permanently by clicking the delete button.   


![Figure 10: Website- TrashEmail](https://i.imgur.com/dkERk0X.png)
_Figure 10: Website-TrashEmail_ 

  
If you are an admin, you will see and use this homepage (Figure 11). There are three buttons; Verify the Device button, Add a Teacher button and Logout button. You can go to Verify the Device page by clicking Verify the Device button. You can go to Add a Teacher page by clicking Add a Teacher button.   


![Figure 11: Website- AdminHomepage](https://i.imgur.com/ja8fAhX.png)
_Figure 11: Website-AdminHomepage_   


You can go to verify the device page by clicking verify the device button. This is the Verify the Device Page (Figure 12). Device Id automatically comes up. You cannot change the Device Id. You can write new code for the device.    


![Figure 12: Website-VerifytheDevice](https://i.imgur.com/lXKl5xY.png)
_Figure 12: Website-VerifytheDevice_  


You can go to add a teacher page by clicking add a teacher button. This is the Add a Teacher Page (Figure 13). You can select a teacher and a device that are available. After these selections, by clicking the match button, you can match them.
 

![Figure 13: Website-AddTeacher](https://i.imgur.com/iRlVofA.png)
_Figure 13: Website-AddTeacher_   


## 2.2 Touchscreen
The website has been implemented for the use of students. If you are a student, you can use touchscreen to communicate with the teacher. You can navigate between the pages by using right arrow button and left arrow button. Timetable of the teacher displays to you on the main page of the touchscreen (Figure 14). If you click the right arrow button, you go to Email page. On the other hand, if you click the left arrow button, you go to Announcement page.


![Figure 14: Touchscreen- Timetable](https://i.imgur.com/YdWOEBV.png)    
_Figure 14: Touchscreen- Timetable_      


You can send an email to the teacher by selecting a template message and typing in their email address (Figure 15). You can select one of four template messages by clicking on the selected one. By clicking the numbers on the numpad, you can enter their student numbers. You can delete a number they entered by clicking the del button. You can delete all the entered numbers by clicking the res button. If you click the right arrow button, you go to Announcement page. On the other hand, if you click the left arrow button, you go to Timetable page.   


![Figure 15: Touchscreen-Email](https://i.imgur.com/P2jfcRA.png)    
_Figure 15: Touchscreen-Email_   


Announcements published by the teacher displays to you on announcement page (Figure 16). If you click the right arrow button, you go to Timetable page. On the other hand, if you click the left arrow button, you go to Email page.


![Figure 16: Touchscreen- Announcement](https://i.imgur.com/0jy9MXS.png)    
_Figure 16: Touchscreen- Announcement_   


## 2.3 Mobile Application
The mobile application has been implemented for the use of teacher. If you are a teacher, you can use mobile application to communicate with the students. You have to login to the system by entering email and password for performing various actions by clicking login button (Figure 17).  
 
 
![LoginPageMobile](https://image.ibb.co/hbadwT/mobile1_1.png)  
_Figure 17: Mobile Application-Login Page_   


There are four buttons; timetable button, announcements button, email button and logout button. You can go to timetable page by clicking timetable button. You can go to announcement page by clicking announcement button. You can go to emails page by clicking the email button. You can logout from the system by clicking logout button.(Figure 18).   


![Figure 18: Mobile Application-Teacher Homepage](https://image.ibb.co/iZQiVo/mobile2_1.png)   
_Figure 18: Mobile Application-Teacher Homepage_   


This page is the Timetable Page (Figure 19). You can add extra hours into your timetable by selecting day, hour and content. Also, you can delete all the edit extra hours in Timetable page. You can see your timetable for Tuesday by clicking the Tuesday button. You can see your timetable for Wednesday by clicking the Wednesday button. You can see your timetable for Thursday by clicking the Thursday button. You can see your timetable for Friday by clicking the Friday button(Figure 18).
  

![Figure 19: Mobile Application- TimeTable](https://image.ibb.co/iEMU38/mobile3_1.png)   
_Figure 19: Mobile Application- TimeTable_   


This is the Announcement Homepage (Figure 20). There are two buttons; Publish an Announcement button and Edit Announcement button. If you click the Publish an Announcement button, you are directed to Publish Announcement Page (Figure 21). On the other hand, if you click the Edit Announcement button, you are directed to Edit Announcement Page (Figure 22).


![Figure 20: Mobile Application- Announcement HomePage](https://image.ibb.co/gHYgGT/mobile4_1.png)       
_Figure 20: Mobile Application- Announcement HomePage_   


This is the Publish Announcement Page (Figure 21). You can publish a new announcement after entering a content, selecting an expiry date and clicking the publish button.


![Figure 21: Mobile Application- Publish Announcement Page](https://image.ibb.co/nDZowT/mobile4_2.png)       
_Figure 21: Mobile Application- Publish Announcement Page_   


This is the Edit Announcement Page (Figure 22). You can update a selected announcement by entering a new content and clicking on the update button. You can delete a selected announcement by clicking on the delete button.


![Figure 22: Mobile Application- Edit Announcement Page](https://image.ibb.co/fd1wi8/mobile4_3.png)       
_Figure 22: Mobile Application- Edit Announcement Page_   


This page is the Email Page (Figure 23). You can see all emails in this page. Also, you can send a message with reply button. 

 
![Figure 23: Mobile Application- Email Page](https://image.ibb.co/m9qTwT/mobile5_1.png)   
_Figure 23: Mobile Application- EmailPage_   


This page is the Reply Page(Figure 24). You can reply an email by typing in the sender’s email address, message subject and the message content with send button.


![Figure 24: Mobile Application- Email-Reply Page](https://image.ibb.co/i1jtVo/mobile5_2.png)    
_Figure 24: Mobile Application- Email-Reply Page_   




