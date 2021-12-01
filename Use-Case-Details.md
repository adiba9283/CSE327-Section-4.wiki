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


