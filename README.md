## User Stories

1. **US-1:**
   *As an authorized user, I want to log in securely so that I can access the system according to my role.*

2. **US-2:**
   *As a warden, I want to view the dashboard so that I can monitor hostel activities.*

3. **US-3:**
   *As a warden, I want to add and manage student details so that student records remain updated.*

4. **US-4:**
   *As a watchman, I want to record student entry details so that student entry can be tracked.*

5. **US-5:**
   *As a watchman, I want to record student exit details so that student exit can be tracked.*

6. **US-6:**
   *As a warden, I want to view student entry and exit records so that I can monitor student movements.*

7. **US-7:**
   *As a rector, I want to manage user accounts so that only authorized staff can access the system.*

##Acceptance Criteria

1 **US-1: User Login**
Given the authorized user is on the login page.
When the user enters a valid username and password.
Then the system should allow the user to log in according to their role.

2 **US-2: Warden Dashboard**
Given the warden is logged in.
When the warden opens the dashboard.
Then the system should display hostel activities and student records.

3 **US-3: Manage Student Details**
Given the warden is logged in.
When the warden adds, updates or deletes student details.
Then the system should save the changes in the database.

4 **US-4: Record Student Entry**
Given the watchman is logged in.
When the watchman records a student's entry.
Then the system should save the student entry details with date and time.

5 **US-5: Record Student Exit**
Given the watchman is logged in.
When the watchman records a student's exit.
Then the system should save the student exit details with date and time.

6 **US-6: View Student Entry and Exit Records**
Given the warden is logged in.
When the warden opens student entry and exit records.
Then the system should display student movement details.

7 **US-7: Manage Staff Accounts**
Given the rector is logged in.
When the rector adds, updates or deletes staff accounts.
Then the system should save the changes and manage staff access.

