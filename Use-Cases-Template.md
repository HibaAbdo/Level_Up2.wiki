# * Use Case: "Log In" 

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
•Invalid credentials: System displays error message

### Postconditions:
*  User is authenticated
*  User's session is established
*  User is directed to role-specific interface

# * Use Case: "Create Organizer"

### Name: 
إنشاء منظم (create organizer)

### Actor: 
Admin

### Brief Description: 
Admins create new Organizer accounts in the system to manage 
tournaments

### Preconditions: 
• Admin is logged in

### Basic Flow: 
1. Admin selects "إنشاء منظم "
2. Admin fills out organizer registration form
3. System creates new organizer account

### Alternative Flows: 
• Duplicate username: System prevents creation, shows error.

### Exception Flows: 
• Invalid input: System highlights errors

### Postconditions:
*  New organizer account is created
*  Organizer is added to system's user directory


# * Use Case: "Create Tournament"

### Name: 
إنشاء بطولة 

### Actor: 
Organizer

### Brief Description: 
Add players and arbiters data, set up tournament-specific rules, including tie-breaking criteria, during the setup phase.

### Preconditions:
• Organizer logged in

### Basic Flow:
1.  Organizer selects "إنشاء بطولة"
2.  Import players and arbiters information
3.  Define initial tournament rules, including:
*   Playing system
*    Number of rounds
*    Points for win, loss, or draw
4.  Configure tie-breaking criteria
5.  Save rule set

### Alternate Flows:
• Manual player or arbiter data entry

### Exception Flows:
None

### Post Conditions:
*  Players and Arbiters data added to the tournament
*  Tournament rules officially configured and tie-breaking mechanism established 
*  The system applies these configurations to all subsequent tournament calculations


# * Use Case: "Generate New Round"

### Name: 
Round generation

### Actor:
 Organizer

### Brief Description:
 The Organizer initiates the generation of new pairings for the next round

### Preconditions:
* Previous round completed
* Results validated
* JaVaFo system operational

### Basic Flow:
1.Initiate round generation
2.Trigger JaVaFo pairing process
3.New round pairings are displayed and assigned to Arbiters

### Alternate Flows:
* Manual pairing adjustments
* Handle bye assignments

### Exception Flows:
 None

### Post Conditions:
* New round pairings generated
* Arbiters can view their new assignments


# * Use Case: "Generate Reports"

### Name:
 التقرير (Reports)

### Actor: 
Organizer

### Brief Description: 
The Organizer generates detailed reports on tournament progress, standings, and performance

### Preconditions:
* Tournament completed

### Basic Flow:
1. Select report type
2. Choose reporting parameters
3. Generate comprehensive report
4. Export report in desired format (CSV, PDF)

Alternate Flows:
* Historical data comparison

### Exception Flows:
None

### Post Conditions:
* Report successfully created.
* Report stored in system archive.
* If exported, a file is downloaded to the Organizer's device






