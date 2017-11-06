# **Literature Review** 
## **Abstract**

In this project, schedule and announcements of teachers are shown to the students via an electronic screen. This system provides interaction between students and teachers. For instance, students can send a message to a teacher, navigate between the menus by using the touch screen and see the notes and grades listed by the teacher. Apart from that, a mobile application will be developed for the use of teachers which they will be logged in to their accounts to see the messages. In addition, there will be a bigger screen at the entrance of the Computer Engineering Department which will show the announcements about the department and activities. As hardware part of this project, a microcontroller and a touchscreen will be used. In the system, there will be one server and some web pages that will enable the communication with the hardware. Those web pages will get the data requested by the hardware from the database and list them. Moreover, the hardware will read those listed data. The purpose of this project is to update the schedule actively and display sudden announcements without losing time, eliminate the difficulty of updating the currently-used schedule tables, eliminate the risk of papers hung on the door getting damaged, prevent paper waste and ease the communication and interaction between teachers and students.

## **1. Adroit System for Online Time Table and Announcement Literature**
### **1.1. Using an Embedded System**
An embedded system is a computer system that is designed for control functions in big systems. Embedded systems form the part of a device which includes hardware and software in it. Efficiency is one of the most important things for the embedded systems. Criteria like power consumption, size of the code and execute time must be optimized for cost purposes. These systems are used to help the device that they have been embedded in to control, monitor and operate. Because of all these reasons, we are going to use embedded systems for our project.
When approaching embedded systems architecture design from a software engineering point of view, several models can be applied to describe the cycle of embedded system design. Most of these models are based upon one or some combination of the following development models. [1]

    •	The big-bang model

    •	The code-and-fix model

    •	The waterfall model

    •	The spiral model

Microprocessors or microcontrollers which are programmed for processing several tasks form the core of the embedded systems. We are going to use Raspberry Pi for these purposes.

### **1.2.	Raspberry Pi**
The Raspberry Pi is a small sized computer that can be used in electronics projects, and for many of the things that your desktop PC does, like spreadsheets, word processing, browsing the internet, and playing games. It also includes a HDMI inlet so, it can play high definition videos. It is created to see everyone who are interested in coding and computing use it. [2]
With input and output pins that Raspberry Pi have, sending and reading data from electronic systems can be done directly. Also, using infrared, wireless and Bluetooth technologies, it can communicate with other devices easily.
Raspberry Pi enables LCD touchscreen connections and C# and Phyton programming languages. Considering our project which includes database connection, GUI and touchscreen interaction, with the usage of Raspberry Pi, implementing those will be easier. Also, to be able to connect sensors to Raspberry Pi via pins will be possible.
There are many projects that are completed using Raspberry Pi. These projects include Making a Raspberry Pi supported computer, home automation using Raspberry Pi, operating the Raspberry Pi system using sunlight, etc.

### **1.3.	Using Timetable**
In our project, we are going to use timetable for announcement part. In this way, announcements and schedules of instructors will be displayed on the screen. Each instructor will be able to connect to their screen and add their lectures, messages and announcements via a mobile application. A database system will be developed to store those kinds of information.

### **1.4.	Designing and Implementing a Database**
With the growth use of computers, usage of database systems increased dramatically. Nowadays, databases are used in nearly every computational system as a critical element. [3]
To keep track of instructors, their lectures, office hours, announcements and messages, a database will be implemented in our project. To enable real time data storage and communication, this database will be connected to a server.
To establish that real time connection, the user interface programs and application programs that run on the client side requires an access to the DBMS (Database Management System). The program establishes a connection to the DBMS (which is on the server side); once the connection is created, our user interface program will be ready to communicate with the DBMS. [4]

## **References**

[1].	Noergaard, T. (2005). Embedded systems architecture. Oxford: Newnes, pp.5-7.

[2].	Raspberry Pi. (2017). Raspberry Pi FAQs. [online] Available at: https://www.raspberrypi.org/help/faqs/#introWhatIs [Accessed 29 Oct. 2017].

[3].	Elmasri, R. and Navathe, S. (2007). Fundamentals of database systems. 7th ed. New Jersey: Pearson, p.4.

[4].	Elmasri, R. and Navathe, S. (2007). Fundamentals of database systems. 7th ed. New Jersey: Pearson, p.80.

