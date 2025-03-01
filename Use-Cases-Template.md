# • Use Case: Log In 
### Name:   
تسجيل دخول (log in ).

### Actors :
 Admin, Arbiter, Organizer. 

### Brief Description :
Admins, Arbiters, and Organizers securely log into the system to access their respective functionalities.

### Preconditions : 
• User has valid credentials.
• User is registered in the system.

### Basic Flow : 
1. User navigates to login page
2. User enters username and password
3. System validates credentials
4. System grants access based on user role
5. System redirects user to appropriate dashboard

### Alternative Flows : 
None.

### Exception  Flows : 
•Invalid credentials: System displays error message.

### Postconditions :
• User is authenticated
• User's session is established
• User is directed to role-specific interface

