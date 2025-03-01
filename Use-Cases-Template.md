# • Use Case: Log In 
### Name:   
          تسجيل دخول (log in ).

### Actors :
            Admin, Arbiter, Organizer. 

### Brief Description :
                        Admins, Arbiters, and Organizers securely log into the system to 
                        access their respective functionalities.

### Preconditions : 
• User has valid credentials.
• User is registered in the system.

### Basic Flow : 
1.User navigates to login page
2.User enters username and password
3.System validates credentials
4.System grants access based on user role
5.System redirects user to appropriate dashboard

### Alternative Flows : 
None.

### Exception  Flows : 
•Invalid credentials: System displays error message.

### Postconditions :
• User is authenticated
• User's session is established
• User is directed to role-specific interface

# • Create Organizer :
###Name: 
إنشاء منظم (create organizer)

###Actor: 
          Admin
### Brief Description: 
                       Admins create new Organizer accounts in the system to manage 
                       tournaments.
### Preconditions : 
• Admin is logged in.

### Basic Flow : 
1.Admin selects "إنشاء منظم "
2.Admin fills out organizer registration form
3.System creates new organizer account

### Alternative Flows: 
• Duplicate username: System prevents creation, shows error.

### Exception  Flows : 
•Invalid input: System highlights errors

### Postconditions:
•New organizer account is created
•Organizer is added to system's user directory

