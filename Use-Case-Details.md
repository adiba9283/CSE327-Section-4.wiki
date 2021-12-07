## Use Case Details

### Title: Login

**Actor:** Teacher, student, admin

**Scenario:**

1.	Teachers, student and admin view login page.
2.	Input their ID and password.
3.	Verify ID and password (Authentication).
4.	Forgot password?

**Exception:**

1.	Required page not found.
2.	No database connection.

**Precondition:**

1.	Teacher, student and admin have a device with internet connectivity.
2.	They have registered account.
3.	URL of login page from web browser.

**Postcondition:**

1.	Successful: Logged in to the system.
2.	Unsuccessful: Due to network error or internet connectivity, can’t login to the system.
3.	Exception: Stay in same page.


### Title: Edit Profile 

**Actor:** Teacher, student, admin

**Scenario:**

1.	Teachers, student and admin view profile page
2.	They select the information that they want to edit.
3.	Verify updatability
4.	Store updated information into database.

**Exception:**

1.	Required page not found.
2.	No database connection.


**Precondition:**

1.	Teachers, student and admin have valid and active profile.
2.	URL of profile page from web browser.

**Postcondition:**

1.	Successful: Information updated.
2.	Unsuccessful: 
•	Display message “You can’t change this information” for not updatable information and the profile information remains the same.
•	Due to network error, information have not updated.
3.	Exception: Stay in same page.

### Title: Create teacher, student account

**Actor:** Admin

**Scenario:**

1.	Admin view create account page
2.	Input teacher/student name, ID, password, picture, email, mobile, address, date of birth.
3.	Check user ID (Registered or not).
4.	Store new user account into database.

**Exception:**

1.	Required page not found.
2.	No data base connection.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Teachers, students have unique ID number.
3.	URL of create account page from web browser.

**Postcondition:**

1.	Successful: Account created.
2.	Unsuccessful: 
•	Due to network error or internet connectivity, account haven’t created.
•	Because of having already registered account, creating account is not possible.
3.	Exception: Stay in same page.

### Title: Delete account

**Actor:** Admin

**Scenario:**

1.	Admin view student list and teacher list with delete option 
2.	Click on delete option
3.	Remove user account from database

**Exception:**

1.	Required page not found.
2.	No database connection.

**Precondition:**

1.	Admin has a device with internet connectivity.
2.	Teachers, students have registered account.

**Postcondition:**

1.	Successful: Account deleted.
2.	Unsuccessful: Due to network error or internet connectivity, account haven’t deleted.
3.	Exception: Stay in same page.



### Title: Checking students list

**Actor:** Teacher, admin

**Scenario:**

1. Teachers and admin view People page.
2. Invite Students
3. Check the students list
4. Invite Students
 
**Exception:**

1. Non students are in the class

**Precondition:**

1. Teacher, student and admin have a device with internet connectivity.
2. They have registered account.
3. URL of People page from web browser.

**Postcondition:**

1. Successful: Inviting the students, checking the students list, removing others from class
2. Unsuccessful: Due to network error or internet connectivity, can’t load to the system.
3. Exception: Cannot remove students.

### Title: Checking Teacher’s list 
**Actor:** Student, admin

**Scenario:**

1. Student and admin view People page
2. Accept invitation
3. Check the teacher’s list
1. If needed student can send emails to the teacher

**Exception:**

1. Enter in a wrong class.

**Precondition:**

1. Teachers, student and admin have valid and active profile.
2. URL of profile page from web browser.

**Postcondition:**

1. Successful: Accepted the invitation, checking teacher’s list, leaving the classroom.
2. Unsuccessful: Due to network error or internet connectivity, can’t load to the system.
3. Exception: Cannot leave the class.

### Title: Notification system

**Actor:** Teacher, student and admin

**Scenario:**

1. Teacher posting notice about classes, exams, etc.
2. Students getting a notification about the notice

**Exception:**

1. Students and teacher both can comment on the post.

**Precondition:**

1. Teachers, student and admin have valid and active profile.
2. Teachers, students are both in the same class.
3. URL of create account page from web browser.


**Postcondition:**
1. Successful: Notice posted, teacher and student both can comment on the comment 
section. 
2. Unsuccessful: Due to network error or internet connectivity, teacher cannot post 
anything.
3. Exception: Cannot comment on the post.


### Title: Submit marks of enrolled students

**Actor: User -Teacher**

**Scenario:**

1.	User has to put a certain students obtained marks in the required section.
2.	If the required section is not showing any marks upload slot, it means the student has dropped the course.
3.	If the number of students is zero, the system will not show that class in the Marks submission page at all.

**Exception:**

1.	Too many server requests are not controllable for the server.
2.	Too many users at a same time can cause server traffic.
3.	User Input error.

**Precondition:**

1.	Users are taking full-fledged classes with multiple students.
2.	User uploading marks of students enrolled have completed the whole semester.
3.	Users have devices that support internet service.
4.	Users have internet connection.
5.	Users are familiar with uploading procedure.


**Post condition:**

1.	Successful: User can get the confirmation Marks submitted successfully.
2.	Unsuccessful: User can’t get the confirmation and an error message will pop up asking to try again.
3.	Exception: Stay in the same page if possible.


### Title: Check marks of a completed course

**Actor: User -Student**

**Scenario:**

1.	User has to login with his/her respective account and navigate to the Mark list page.
2.	User has to choose which course marks they want to see.
3.	If the marks are not accessible, the user should understand that their profile is yet to be updated by the instructor.

**Exception:**

1.	Too many server requests are not controllable for the server.
2.	Too much user at a same time can cause server traffic.
3.	User Input error.

**Precondition:**

1.	Users has to be a student enrolled under the faculty.
2.	Users have devices that support internet service.
3.	Users have internet connection.
4.	Users are familiar with web applications and use of the intuitive system.
5.	User is registered on the system.

**Postcondition:**

1.	Successful: User can see his/her marks successfully.
2.	Unsuccessful: Due to server problem user is unable to access the marks list page. User will see an error message saying try again.
3.	Exception: Stay in the same page if possible.


### Title: Send message from inbox.

**Actor: User -Teacher**

**Scenario:**

1.	User has to search the student based on their ID and name.
2.	User has to click on the students ID and type the message in the designated box.
3.	User can view previously sent messages if any.
4.	User can only send messages to students if they are enrolled into the users’ respective courses. 

**Exception:**

1.	Too many server requests are not controllable for the server.
2.	Too many message attempts at a time can cause server traffic.
3.	User Input error.

**Precondition:**

1.	Users have devices that support internet service.
2.	Users have internet connection.
3.	Users are familiar with web browsing and can interact with web application.
4.	User has to be registered on the system.

**Postcondition:**

1.	Successful: User can relay messages or information to students personally in a private manner.
2.	Unsuccessful: Due to server problem user cannot send the desired message. User can see an error message asking to try again.
3.	Exception: Stay in the same page if possible.


### Title: Assign a task for the students

**Actor: User -Teacher**

**Scenario:**

1.	User has to navigate himself/herself to the Upload assignment section and upload a pdf of the required assignment.
2.	If the required section is not showing any assignment upload slot, it means the student has dropped the course.
3.	If the number of students is zero, the system will not show that class in the Marks submission page at all.

**Exception:**

1.	Too many server requests are not controllable for the server.
2.	Too many users at a same time can cause server traffic.
3.	User Input error.

**Precondition:**

1.	Users are taking full-fledged classes with multiple students.
2.	User uploading assignment for students must be enrolled.
3.	Users have devices that support internet service.
4.	Users have internet connection.
5.	Users are familiar with uploading procedure.

**Post condition:**

1.	Successful: User gets confirmation that the Task has been posted successfully.
2.	Unsuccessful: User can’t get the confirmation and an error message will pop up asking to try again.
3.	Exception: Stay in the same page if possible.

### Title: Submission of a due assignment

**Actor: User -Student**

**Scenario:**

1.	User has to login with his/her respective account and navigate to the Class assignment section.
2.	User has to choose which assignment they want to submit.
3.	User has to upload the task in the designated place for the certain assignment.
4.	If the assignment is not uploading it means the due time is over.

**Exception:**

1.	Too many server requests are not controllable for the server.
2.	Too much user at a same time can cause server traffic.
3.	User Input error.

**Precondition:**

1.	Users has to be a student enrolled in the course.
2.	User has to upload within due time.
3.	Users have devices that support internet service.
4.	Users have internet connection.
5.	Users are familiar with web applications and use of the intuitive system.
6.	User is registered on the system.

**Postcondition:**

1.	Successful: User can see the submitted assignment notification.
2.	Unsuccessful: Due to server problem user is unable to access the submission page. User will see an error message saying try again.
3.	Exception: Stay in the same page if possible.


### Title: View submitted assignments and tasks

**Actor: User -Teacher**

**Scenario:**

1.	User has to look for the required Assignment submissions done by the students according to the sections and course.
2.	User has to click on the submitted tasks to evaluate them.
3.	User can view the question of the tasks along with the answers.
4.	If a student did not submit a task, their information will be highlighted alongside the other students. 

**Exception:**

1.	Too many server requests are not controllable for the server.
2.	Too many message attempts at a time can cause server traffic.
3.	User Input error.

**Precondition:**

1.	User has to assign a task beforehand for the students to then submit.
2.	Users have internet connection.
3.	Users are familiar with web browsing and can interact with web application.
4.	User has to be registered on the system.
5.	User has to conduct classes with students enrolled under them.

**Postcondition:**

1.	Successful: User can see the submitted assignments in order to evaluate and grade them.
2.	Unsuccessful: Due to server problem user cannot see the submitted assignments. User can see an error message asking to try again.
3.	Exception: Stay in the same page if possible.





