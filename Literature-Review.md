# **Adroit System for Online Time Table and Announcement**

Timur ATİLA	                     		
c1311006@student.cankaya.edu.tr

Özlem KILIÇ
c1311030@student.cankaya.edu.tr

Hatice Nazlı KUŞ
c1311037@student.cankaya.edu.tr

Utku KILAVUZ
c1411031@student.cankaya.edu.tr 

# **Abstract**
In this project, schedule and announcements of teachers are shown to the students via an electronic screen. There is a mobile application and a web page which teachers can login and make changes in their screens. This system provides a better interaction between students and teachers and prevents paper waste. In this paper, this project’s main purpose, how and when it can be used, information about their components and how they operate, used techniques and why they were used are discussed and specified.   
# **1.Introduction**
In today’s universities, teachers’ announcements and timetables are hung on their doors. It leads to massive amounts of paper waste and those papers can be damaged easily therefore they become very hard to see and understand. Also, those papers are not a reliable way of announcing things. They can easily get lost or get tore apart. It can cause important announcements not to arrive to targeted students.
With this project, students can send a message to a teacher, navigate between the menus by using the touch screen and see the notes and grades listed by the teacher. Apart from that, a mobile application will be developed for the use of teachers which they will be logged in to their accounts to see the messages. In addition, there will be a bigger screen at the entrance of the Computer Engineering Department which will show the announcements about the department and activities. As hardware part of this project, a microcontroller and a touchscreen will be used. In the system, there will be one server and some web pages that will enable the communication with the hardware. Those web pages will get the data requested by the hardware from the database and list them. Moreover, the hardware will read those listed data. The purpose of this project is to update the schedule actively and display sudden announcements without losing time, eliminate the difficulty of updating the currently-used schedule tables, eliminate the risk of papers hung on the door getting damaged, prevent paper waste and ease the communication and interaction between teachers and students.

# **2.	Adroit System for Online Time Table and Announcement Literature**
## **2.1	. Using an Embedded System**
An embedded system is a computer system that is designed for control functions in big systems. Embedded systems form the part of a device which includes hardware and software in it. Efficiency is one of the most important things for the embedded systems. Criteria like power consumption, size of the code and execute time must be optimized for cost purposes. These systems are used to help the device that they have been embedded in to control, monitor and operate. 
Demands of keeping track of and controlling embedded systems has largely increased in the last ten years. To match those demands, embedded systems are connected to the internet which allows reaching to those embedded systems from browsers and applications. The best way to do it is to embed a web server inside an embedded system. [1]
Considering the needs of our project like connecting to a server and a database and the characteristics of embedded systems, we will use an embedded system and embedded web server in our project to enable necessary connections.
When approaching embedded systems architecture design from a software engineering point of view, several models can be applied to describe the cycle of embedded system design. Most of these models are based upon one or some combination of the following development models. [2]

•	The big-bang model

•	The code-and-fix model

•	The waterfall model

•	The spiral model

Microprocessors or microcontrollers which are programmed for processing several tasks form the core of the embedded systems. We are going to use Raspberry Pi for these purposes.

## 	**2.2. Raspberry Pi**
The Raspberry Pi is a small sized computer that can be used in electronics projects, and for many of the things that your desktop PC does, like spreadsheets, word processing, browsing the internet, and playing games. It also includes a HDMI inlet so, it can play high definition videos. It is created to see everyone who are interested in coding and computing use it. [3]
With input and output pins that Raspberry Pi have, sending and reading data from electronic systems can be done directly. Also, using infrared, wireless and Bluetooth technologies, it can communicate with other devices easily.
Raspberry Pi enables LCD touchscreen connections and C# and Phyton programming languages. Considering our project which includes database connection, GUI and touchscreen interaction, with the usage of Raspberry Pi, implementing those will be easier. Also, to be able to connect sensors to Raspberry Pi via pins will be possible.
There are many projects that are completed using Raspberry Pi. These projects include Making a Raspberry Pi supported computer, home automation using Raspberry Pi, operating the Raspberry Pi system using sunlight, etc.

## **2.3. Designing a User Interface (GUI)**
For an interface to be reliable, efficient, easy to use and understandable, the user must be able to interact with it quickly and easily. At the early stages of computer screens, papers were a better way of reading and representing information than electronic screens due to the technological limitations. [4] With today’s technology, those limitations are no longer active so; electronic screens with user interfaces are the best way to display information. With these developments, paper waste is prevented. Our user interfaces on the touchscreen, mobile application and web page will be implemented considering the qualities of an efficient interface.

## **2.4. Using a Touchscreen**
It is so common for a technological device such as cameras, mobile phones, remote controls, display screens etc. to have a touchscreen nowadays. Touch screens are popular because they enable a dynamic interaction by combining display and input functions and therefore eliminating buttons and switches. Touchscreens allows users to act more directly with the screen by touching, pushing, dragging. This direct interaction results into easier use, better user experience and acceptance and a faster input implementation. [5] 
To provide our users a better, easier interaction and usage, a touchscreen with a user interface will be implemented and connected to Raspberry Pi. This will allow users to adapt and use that system more easily and in a better and efficient way.

## **2.5. Motion Sensor**
All live beings spread energy to the environment they are present at that moment with infrared waves. Those waves cannot be seen by human eye, but it can be detected by the usage of a sensor. PIR (Passive infrared) sensor can be used to detect these energy spreads. When a human or an animal spreading an energy with infrared waves passes through the field of view of the sensor, the sensor detects the change in temperature and therefore can be used to detect motion. [6]
Motion sensors are easy to use, small, hard to wear out and cheap. Because of all these reasons, those sensors are very popular and common. They can be referred differently as PIR, "Passive Infrared", "Pyroelectric", or "IR motion" sensors. [7]
To preserve the battery power of our components and to reduce the carbon footprint, a motion sensor which will be connected to Raspberry Pi will be used. The circuit is very simple for this and does not even need to connect to a breadboard. [8] The details of the sensor can be seen in Figure 1 and Figure 2. 

![Figure 1](https://cdn.instructables.com/FDM/OQ9T/IWMQYBMH/FDMOQ9TIWMQYBMH.MEDIUM.jpg)
![Figure 2](https://cdn.instructables.com/F15/GYLI/IWMQYBMG/F15GYLIIWMQYBMG.MEDIUM.jpg)

## **2.6. Using Timetable**
In our project, we are going to use timetable for announcement part. In this way, announcements and schedules of instructors will be displayed on the screen. Each instructor will be able to connect to their screen and add their lectures, messages and announcements via a mobile application. A database system will be developed to store those kinds of information.
## **2.7. Designing and Implementing a Database**
With the growth use of computers, usage of database systems increased dramatically. Nowadays, databases are used in nearly every computational system as a critical element.
To keep track of instructors, their lectures, office hours, announcements and messages, a database will be implemented in our project. To enable real time data storage and communication, this database will be connected to a server.
To establish that real time connection, the user interface programs and application programs that run on the client side requires an access to the DBMS (Database Management System). The program establishes a connection to the DBMS (which is on the server side); once the connection is created, our user interface program will be ready to communicate with the DBMS. [9]
## **2.8. Information Pull and Push**
Increased number of sales of wireless devices and with the ability to track and record user information, how the information will be pushed and pulled became a major concern. Users may be given so much information that they didn’t want to receive or see. To prevent this, an information distribution method can be used. The method used is “PUSH” or “PULL”.
To define these terms:

• PULL: Information flow that is expected by the user;

• PUSH: Information flow that will be displayed and sent to the user. [10]

With the usage of a wireless network and a database in our project, it is important to send and get data to and from the database. With the help of this method, information can be get from and sent to the user in a flowing and non-disturbing way.



 
# **References**

**[1].** Kadoory, S. (2013). Design an Embedded Web Server for Road Traffic Monitoring. 21(6), p.47.

**[2].** Noergaard, T. (2005). Embedded systems architecture. Oxford: Newnes, pp.5-7.

**[3].** Raspberry Pi. (2017). Raspberry Pi FAQs. [online] Available at: https://www.raspberrypi.org/help/faqs/#introWhatIs 
[Accessed 29 Oct. 2017].

**[4].** Dillon, A. (2003) User Interface Design. MacMillan Encyclopedia of Cognitive Science, Vol. 4, London:MacMillan, 453-458.

**[5].** Poupyrev, I. and Maruyama, S. (2013). Tactile Interfaces for Small Touch Screens. p.1.

**[6].** Nao, P. (2017). PIR Sensor Interfacing With Raspberry Pi. [online] Instructables.com. Available at: http://www.instructables.com/id/PIR-Sensor-Interfacing-With-Raspberry-Pi/ [Accessed 17 Nov. 2017].

**[7].** Learn.adafruit.com. (2017). Overview | PIR Motion Sensor | Adafruit Learning System. [online] Available at: https://learn.adafruit.com/pir-passive-infrared-proximity-motion-sensor?view=all [Accessed 17 Nov. 2017].

**[8].** Watkiss, S. (2016). Learn electronics with Raspberry Pi. 7th ed. United Kingdom: Apress, p.92.

**[9].** Elmasri, R. and Navathe, S. (2007). Fundamentals of database systems. 7th ed. New Jersey: Pearson, p.4, p.80.

**[10].** Cheverst, K. and Smith, G. (2001). Exploring the notion of information push and pull with respect to the user intention and disruption. p.1.
