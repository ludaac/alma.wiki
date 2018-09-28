This is an Open Source project created by my friend Francisco Amezcua and me. We're both software developers living in Guadalajara, Mexico.

With all the hype of Internet of Things and embedded devices connected via Internet performing specific activities for home automation, we wanted to create a way to display them in a single dashboard.

This is a very early concept and everybody is encouraged to contribute.

Requirements:
+ Master / slave
+ Message encryption
+ Enabling / disabling slaves

Questions to answer:
* How to connect devices into the Master?
* What kind of messages are required to be send / ack'd?
* How the Master will know a device is alive / suspended / shutdown?
* How to update the software on the slaves?
* Using Ethernet? OTA is not recommended.
* How to store the data? In a database? File system?
* How to generate public / private keys for Master - slave communication?