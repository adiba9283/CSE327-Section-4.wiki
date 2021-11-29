# Software Requirements Specification 
## for 
# Student Learning Management System

<br>

**Prepared by**

Nafisa Anjum Bristy - 1731227042 <br>
Adiba Tabassum - 1812905642 <br>
Abdul Qaiyum Mohd. - 1821538642 <br>
Trina Pandit - 1912517642 <br>

<br>
<br>


### North South University
### Software Engineering (CSE – 327.4) <br>
**15 November 2021**

<br>

# Revision History


| Revision    | Date        | Author(s)  |Reason for changes                  |
| ----------- | ----------- | ---------- |------------------------------------|
|     1.0     |             |            |                                    |
|     2.0     |             |		 |	                              |
|     3.0     |             |		 |	                              |
 



<br>

# Chapter 1

## Introduction

In this era of technology, Learning Management System (LMS) has become an integral part of learning process. LMS is a web-based technology or software application that has been developed to override the problem of prevailing in the practicing manual system. LMS is used to plan, implement and assess a specific learning process. Sometimes users face trouble while using the existing LMS. If a well-organized LMS is designed that will facilitate the learning process for both learners and educators.

### 1.1	Purpose

The main purpose of “Learning Management System” website is to act as a platform for teachers and students that will provide tremendous benefits both for the students and teachers. It will be and user-friendly and well-organized website for the users. Through this LMS students will be able to submit assignment, view grades, get notifications for each of his tasks and the teacher will be able to assign assignment, grade assignments, provide course materials. Each teacher and student will have profile which will contain their personal as well as academic information. This website will track student’s performance and progress. It will save time and reduce cost for learning process.

### 1.2	Intended Audience

This Software Requirements Specification (SRS) document will provide an overview about LMS website. If anyone wants to know the functionalities, usage of this website he is recommended to check out this document. It will give a clear conception regarding the website. This document is fragmented into different sections to make it easier for anyone to perceive any particular section of the document. This document will be beneficial for all the people who are accessing “Learning Management System” website. It is mainly intended for:
* Developers
* Project Testers
* Educational Institutions

### 1.3	Intended Use

* Developers: Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features for any upgrade, find if there any non-essential features to delete.

* Project Testers: Project testers can use this SRS to test the website as per requirements. They will be able to taste it more efficiently since they will be able to get idea from SRS that where to look and what error they should check.

* Educational Institutions: Those who want to use this website for their academic purposes, they can go through the SRS to know what are the features of this website and how the features are going to be used by the students and teachers.

### 1.4	Product Scope

This web-based application will be developed for academic purposes. This will be a completely new application which will contain features to facilitate student’s learning and teacher’s teaching process.

Benefits of this web application:
* Teachers will be able to assign assignment, set due time, grade assignments.
* Teachers will be able to view submission list including the submission time of student.
* Teachers will be able to provide notification to the students.
* Teachers will be able to upload course materials.
* Teachers will be able to view student list 
* Teachers will get notification when students post any comment. 
* Students will be able to receive assignments including description and due time.
* Students will be able to receive their grade.
* Students will be notified when assignment is posted, grade is submitted.
* Both teachers and students will be able to access all the features in a well-organized way. Both teachers and students will be able to save time.

Objective of this web application:
* Enhance the leaning process. 
* Make learning system more organized, accessible and easier.

Goal for this web application:
* To develop a user friendly LMS so that both the students and teachers can efficiently use this website without facing any hassle.
* To save time of teachers and students.

### 1.5	Risk Definition

* Misuse of login information
* Natural disasters like storm, earthquake, floods etc. can hamper network connection. Due to unstable network connection, teachers and students might not be notified on time.
* If too much user wants to access at the same time, it can cause server traffic.
* Unavoidable issues like computer bug, power outage, handling error etc. can disrupt user’s accessibility.
 







# Chapter 2

## Overall Description

We are going to build a web-based application that will provide useful educational services to the users who are students and teachers. It will be a common platform for service takers (Students) and service provider (teachers, lab instructors, teaching assistances).
This is completely a new product and we are going to build it from scratch.
Though there are some websites like google classroom and canvas are available which are quite similar to our project but we will try to make our website more user friendly.

### 2.1	User Classes and Characteristics

This web-based application helps students and teachers who are interested to take classes online. This application is user friendly so anyone can use this application for their educational purpose. It will be an international website so teachers and student around the globe will able to conduct classes vis this platform.
* user can be a Teachers, Lab instructors, Teaching assistants.
* user can be students.
* users can be any educational institute.

### 2.2	User Needs

As we know we are going through a world pandemic situation and maintaining home quarantine; So, to continue the educational process we have to use online platforms where teachers will be able to take classes and students also able to join the class in the same time. Also, both of them will be able to communicate with each other at the same time. Though it will be online but it will be almost like offline class. There will be video camera option so both sides will be able to see each other. This website will also have the options for taking exams and monitoring them. 

### 2.3	Operating Environment

* Operating system: Any kind of OS which supports browsing.
* Database: SQLite.
* Platform: Python, Django Framework.

### 2.4	Constraints

* We have to develop the application in Python language.
* The developed system must work in the client’s operating environment, which is Windows.
* We have to finish the project within 2 months.

### 2.5	Assumptions

* Users can read and write in English.
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.
 







# Chapter 3

## Requirements

### 3.1	Functional Requirements

**1.** **As a user**  <br>
**I want to** login as a Teacher/Student  <br>
**so that,** I can use the platform to either teach/study respectively. <br>
User has to provide his/her email and password to log in.

**Confirmation**
* Valid user logged in and refer to home page.
* If the login information is not correct, display message- <br>
                    **“Incorrect email or password. Try again.”** 

<br>


**2.** **As a user** <br>
**I want to** edit my profile <br>
**so that,** I can change my profile information. 

**Confirmation**
* If a user provides changeable new information to update profile, display massage- <br>
                 **“Updated Successfully”**
* If a user provides unchangeable new information to update profile, previous
information remains same. Display message- <br>
                           **“You can’t change this information”**

<br>


**3.** **As a user** <br>
**I want to** upload an Assignment <br>
**so that,** I can evaluate the progression of the students in my course. 

**Confirmation**
* User has to upload either a PDF or a Docx file in the ‘Upload assignment’ section and click a button ‘Assign’. 
* If the user tries to upload the Assignment in an empty class, the system will not show the ‘Assign’ button and display **“Class Empty”**
* If the user tries to upload a file format which is not compatible, the file will not be uploaded and an error message- <br>
 **“Please upload a compatible document”** will be shown

<br>

**4.** **As a user** <br>
**I want to** submit an Assignment <br>
**so that,** I can get marks which will later on be available in my Grade list for all the courses.

**Confirmation**
* User has to upload the solution to the assignment in the section where the teacher has uploaded that very assignment within due time.
* If a user uploads after due time a message will be shown **“Late Submission”.**
* If a user submits properly a message **‘successfully submitted’** will be shown.
* If the file submitted by the user is not compatible or not in the right extension, the system will not accept the submission.

<br>

**5.** **As a user** <br>
**I want to** submit grades <br>
**so that,** I can tell the students how much marks they obtained in the assignments and exams.

**Confirmation**
* User (as a teacher) has to upload marks of the Assignment, Quiz and other assessments. There will be a slot to add marks right where the assessment was initially posted by the user.
* If the user submits grade properly a message **‘successfully submitted’** will be shown.
* If user gives marks using text other than integer number, then a message **"Error format"** will be shown. 
* If marks are submitted once they can be edited by user(teacher) later on.

<br>

**6.** **As a user** <br>
**I want to** check my grades <br>
**so that,** I can use the system to find out my marks on the exams and assignments.

**Confirmation**
* User (as a student) has to click on the Grades option to check his/her marks.
* User can check individual marks in every single exam as well as the combined Grade at the end of the final assessment. 
* If the user misses any kind of exam or any assignment, **"Absent"** or **"N/A"** will be shown instead of showing grades.
* If the user fails or drops the course, **“F”** or **“N/A”** will be shown respectively.

<br>

**7.** **As a user** <br>
**I want to** send message to specific students <br>
**so that,** I can contact them and tell them about their problems and issues clearly.

**Confirmation**
* User has to go in the Inbox option where they will get the list of students in their class. They will be able to text the students individual.
* There will be limitations of max 20 sentences. If the user writes messages which crosses 20 sentences, a message **"Max 20 sentences only"** will be shown.
* The user cannot only send a single letter to any students for example "k". A message **"You have to complete at least a sentence"** will be shown.

<br>

**8.** **As a user** <br>
**I want to** see the Students list <br>
**so that,** I can invite the students in my class. 

**Confirmation**
* User (teacher) will see a list of students enrolled for the certain course and send them an invite to join the class as well as accept students into the class if they send a request.
* If a user (student) cannot enroll in the class by the given invitation, user (teacher) can enroll them manually.
* If any student who is not enrolled in the certain course but still join the class, user(teacher) will be able to remove that student from the class.

<br>

**9.** **As a user** <br>
**I want to** see the Teacher's list <br>
**so that,** I can ask to join the class of my desired teacher.

**Confirmation**
* User (student) will be able to accept the Teachers invites and also see which teachers are taking the same course in different sections so, they can enroll for their sections.
* If user (student) enrolls in a wrong course, he/she will be able to leave that course.
* If needed user (student) will able to send mail to the teacher from the list.



**10.** **As a user** <br>
**I want to** use a notification system <br>
**so that,** I can tell the students about any emergency or sudden change of plans.

**Confirmation**
* User has to go in the Notice board option where they will get a slot to write the notice and post it.
* If notice is posted, the students under that teacher will be notified immediately.
* Also, there will be a comment section where the users will be able to ask questions or write their queries about the notice.


<br>


### 3.2	Non-Functional Requirements


**Performance Requirements:**
* The system must not accumulate high numbers of users without any fault.
Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

**Security Requirements:**
* System will use secure database.
* Normal users can just read or write information but they cannot edit or modify existing information.

**Error Handling:**
* OS must handle expected or non-expected errors in ways that prevent loss in information and long down time period.

**Safety Requirements:**
* System use must not cause any harm to human users. 

***


# Appendix A

## Glossary

**SRS:**	A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**LMS:** A learning management system (LMS) is a software application that manages educational courses, training programs, or learning and development programs through administration, documentation, tracking, reporting, automation, and delivery. The notion of a learning management system arose straight from e-Learning.
