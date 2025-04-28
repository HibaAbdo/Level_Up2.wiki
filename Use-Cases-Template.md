<footer align="center">
  <img src="https://github.com/user-attachments/assets/f235c828-117c-40d2-bc19-987bfcce6469" 
       alt="شطرنج القدس" 
       width="120" />
</footer>


# > Use Case: Log In 

### Name: 
تسجيل دخول (log in)

### Actors:
Admin, Arbiter, Organizer

### Brief Description:
Admins, Arbiters, and Organizers securely log into the system to 
access their respective functionalities.

### Preconditions: 
*  User has valid credentials
*  User is registered in the system

### Basic Flow: 
1. User navigates to login page
2. User enters username and password
3. System validates credentials
4. System grants access based on user role
5. System redirects user to appropriate dashboard

### Alternative Flows: 
None

### Exception  Flows: 
* Invalid credentials: System displays error message 
"اسم المستخدم أو كلمة المرور غير صحيحة. الرجاء المحاولة مرة أخرى"
* User stays on login page with error message displayed.

### Postconditions:
*   User is authenticated
*   User's session is established
*   User is directed to role-specific interface

 # >  Use Case: Create Organizer

 ### Name: 
إنشاء منظم (create organizer)

### Actor: 
Admin

### Brief Description: 
Admins create new Organizer accounts in the system to manage 
tournaments

### Preconditions: 
*  Admin is logged in

### Basic Flow: 
1. Admin selects "إنشاء منظم "
2. Admin fills out organizer registration form
3. System creates new organizer account

### Alternative Flows: 
*  Duplicate username: System prevents creation, shows error.

### Exception Flows: 
*  Invalid input: System highlights errors and displays error message "اسم المستخدم موجود بالفعل. الرجاء اختيار اسم مستخدم آخر".
* User stays on Create Organizer page

### Postconditions:
*  New organizer account is created
*  Organizer is added to system's user directory


# >  Use Case: Create Tournament

### Name: 
إنشاء بطولة 

### Actor: 
Organizer

### Brief Description: 
Add players and arbiters data, set up tournament-specific rules, including tie-breaking criteria, during the setup phase.

### Preconditions:
* Organizer logged in

### Basic Flow:
1.  Organizer selects "إنشاء بطولة"
2.  Import players and arbiters information
3.  Define initial tournament rules, including:
  *    Playing system
  *    Number of rounds
  *    Points for win, loss, or draw
4.  Configure tie-breaking criteria
5.  Save rule set

### Alternate Flows:
*  Manual player or arbiter data entry

### Exception Flows:
None

### Post Conditions:
*   Players and Arbiters data added to the tournament
*   Tournament rules officially configured and tie-breaking mechanism established 
*   The system applies these configurations to all subsequent tournament calculations


# >  Use Case: Generate New Round

### Name: 
Round generation

### Actor:
 Organizer

### Brief Description:
 The Organizer initiates the generation of new pairings for the next round

### Preconditions:
*  Previous round completed
*  Results validated
*  JaVaFo system operational

### Basic Flow:
1.Initiate round generation
2.Trigger JaVaFo pairing process
3.New round pairings are displayed and assigned to Arbiters

### Alternate Flows:
*  Manual pairing adjustments
*  Handle bye assignments

### Exception Flows:
 None

### Post Conditions:
*  New round pairings generated
*  Arbiters can view their new assignments


# >  Use Case: Generate Reports

### Name:
 التقرير (Reports)

### Actor: 
Organizer

### Brief Description: 
The Organizer generates detailed reports on tournament progress, standings, and performance

### Preconditions:
*  Tournament completed

### Basic Flow:
1. Select report type
2. Choose reporting parameters
3. Generate comprehensive report
4. Export report in desired format (CSV, PDF)

Alternate Flows:
*  Historical data comparison

### Exception Flows:
None

### Post Conditions:
*  Report successfully created.
*  Report stored in system archive.
*  If exported, a file is downloaded to the Organizer's device


# >  Use Case: Approve/Reject/Edit Results

### Name:
 التحقق من صحة النتائج (Results Validation)

### Actor:
 Organizer

### Brief Description: 
Validate or edit round results submitted by Arbiters

### Preconditions:
Round results submitted by arbiter

### Basic Flow:
1. Review submitted round results
2. Approve or reject result or edit if needed
3. Provide explanation for rejection
4. Notify arbiter of the rejection

### Alternate Flows:
None

### Exception Flows:
None

### Post Conditions:
*  Result officially approved/rejected
*  Arbiter notified of rejection


# >  Use Case: View Assigned Players and Tables

### Name: 
عرض الطاولات 
 
### Actor:
 Arbiter

### Brief Description: 
The Arbiters can view the players and tables assigned to them during the tournament

### Preconditions:
*  Arbiter logged into the system
*  Tournament in progress
*  Tables and players must be assigned to the Arbiter

### Basic Flow:
1. The Arbiter navigates to the " عرض الطاولات" section
2. The Arbiter views the details of assigned tables and players

### Alternate Flows:
None

### Exception Flows:
None

### Post Conditions:
The Arbiters can view the players and tables assigned to them


# >  Use Case: Input Rounds Results

### Name: 
إرسال  (Submit)

### Actor: 
Arbiter

### Brief Description: 
The Arbiter records and submits the results of the round they supervise

### Preconditions:
*  The Arbiter is logged into the system
*  Round completed

### Basic Flow:
1. Enter round results (Win, Loss, Draw)
2. Submit results for validation

### Alternate Flows:
None

### Exception Flows:
* Incomplete  round results, The system displays the error message: "نتائج الجولة غير مكتملة. الرجاء تعبئة جميع الحقول المطلوبة."
* The Arbiter remains on the "Input Rounds Results" page. Missing or incorrect fields are highlighted, and the submission is blocked until corrections are made.

### Post Conditions:
*  Round results recorded
*  Pending organizer validation


# >  Use Case: Record Comments and Player Violations

### Name:
Violation and Comment Logging

### Actor: 
Arbiter

### Brief Description:
The Arbiter records comments about a round and logs player violations as per FIDE regulations

### Preconditions:
*  The Arbiter is logged into the system
*  Round in progress or completed
*  Violation observed

### Basic Flow:
1. Select a table
2. Add comments about the round
3. Identify specific violation type
4. Select player involved
5. Record violation details
6. Save records and Update the System

### Alternate Flows:
Multiple violations in single round

### Exception Flows:
None

### Post Conditions:
*  Violation and comments officially recorded
*  Player violation history updated
*  Notifications are sent to the Organizer if thresholds are exceeded


# >  Use Case: View Standings and Ratings

### Name:
عرض ترتيب اللاعبين(View players standings)

### Brief Description: 
Users can view the updated standings and ratings of players during or after the tournament

### Actor: 
Guest (Public)

### Preconditions:
*  The standings must be updated for at least one round
*  Ratings and  points  must be calculated based on approved round results

### Basic Flow:
1. User navigates to the "عرض ترتيب اللاعبين " section
2. System displays the updated standings, sorted based on tournament rules, results and tie-breaking criteria

### Alternate Flows:
None

### Exception Flows:
None

### Post Conditions:
The user views the standings and the ratings


# > Use Case: View Pairs

### Name:
 عرض المزاوجات (View pairs)

### Brief Description:
 Users can view players pairings for each round

### Actor: 
Guest(Public)

### Preconditions:
The pairs must be generated based on approved round results

### Basic Flow:
1. User navigates to the "عرض المزاوجات " section.
2. The system displays the pairings for the current round

### Alternate Flows:
View previous rounds pairs  with their results

### Exception Flows:
None

### Post Conditions:
User views the requested round pairings








