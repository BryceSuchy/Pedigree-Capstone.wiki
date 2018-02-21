Project Specification Document
Pedigree Technologies
 
Adam Beyer
Bryce Suchy
Kevin Fagan
Thomas Kistler

	
	


Table of Contents
Section	Page
1.	Project Vision and Objectives	4
1.1	Project Scope and Vision	4
1.2	Project Goals and Objectives	4
2.	Project Planning	5
2.1	Project Lifecycle	5
2.2	Project Setup	5
2.3	Stakeholders	5
2.4	Project Resources	5
2.5	Assumptions	6
3.	Project Tracking	7
3.1	Tracking	7
3.2	Communication Plan	7
3.3	Deliverables	8
3.4	Project Metrics	8
4.	Requirements (User Stories)	9
4.1	Overall Description	9
4.2	Users and Roles	9
4.3	Use Case Diagrams	9
4.4	User Stories (Requirements)	10
4.5	Constraints and Limitations	16
5.	Design	17
5.1	Introduction	17
5.2	Scope	17
5.3	High-Level Component Design	17
5.4	Class Diagram	18
5.5	Activity Diagrams	18
5.6	Sequence Diagram	18
5.7	Alternative Designs and Design Rationale	19
6.	User Interface	20
6.1	UI Description	20
6.2	UI Mockup	20
7.	Project Closure	13
7.1	Goals / Vision	13
7.2	Delivered Solution	13
7.3	Remaining Work	13
8.	Definitions and Acronyms	14




1.	Project Vision and Objectives
1.1	Project Scope and Vision
Pedigree provides a sensor and service to their customers to view different statistics about vehicles and other devices on their OneView software. Currently this software has about a minute delay on data collection. We would like to provide a Bluetooth application that will allow real time collection and viewing of the statistics provided by the sensor. We will provide an android app that will be able to be used in the field for quick and useful real time analysis. The final delivery will be at the final presentation in early May.

1.2	Project Goals and Objectives

#
Goal or Objective
1
Make the system extensible – Provide Bluetooth API for flexible/customized data
retrieval in the app.
2
Provide good documentation.
3
Make the system very easy to use - users would agree that minimal to no training is needed
4
Modify interface to allow data to be expressed in an intuitive nature


2.	Project Planning
2.1	Project Lifecycle 
We will be using an Agile approach for this project. We will have 2 week sprints with mentor meetings at the end of the 2 weeks.

2.2	Project Setup

#
Decision Description
1
We’ll be developing using Android Studio and Java, using Git for version control
2
Coding standard: default Android Studio code format

2.3	Stakeholders

Stakeholder
Role
Josh DeCock
Sponsor
Will Shulstad
Mentor
Dustin Kerber
Mentor
Alex Radermacher
Instructor
Dean Knudson
Capstone Program Advisor
Adam Beyer
Team Member
Bryce Suchy
Team Member
Kevin Fagan
Team Member
Thomas Kistler
Team Member
Technicians
End Users

2.4	Project Resources

Resource
Resource Description
Quantity
Simulator
A car simulator to allow for bluetooth testing for the sensors, provided by Pedigree
1
Sensor
Car sensor used to test bluetooth communication between the machine/simulator and Android app
4
Capstone Team
Our team of students who will be the primary developers of the project.
4
Josh DeCock
The mentor who will be able to provide us with technical assistance.
3
Android Device
An Android phone or tablet will be used as test hardware for the mobile version of the software. (Team members personal devices)
4

2.5	Assumptions

#
Assumption
1
The capstone team and the sponsors will meet biweekly
2
A device will be provided by Pedigree for simulations within a week or two
3
Team members will learn and familiarize themselves with Android Studio
4
Team will be provided with well documented code
