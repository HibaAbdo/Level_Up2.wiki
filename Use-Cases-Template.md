# 🎯 Use Cases – Chess Tournament Management System

---

## ✅ Use Case: Log In

**Name:**  
Log In

**Actors:**  
Admin, Organizer, Arbiter

**Brief Description:**  
Registered users (Admin, Organizer, Arbiter) log in to the system using their username and password to access role-specific functionalities.

**Preconditions:**  
- The user is registered in the system  
- Credentials are valid  

**Basic Flow:**  
1. The user navigates to the login page  
2. The user enters their username and password  
3. The system validates the credentials  
4. The system determines the user's role  
5. The user is redirected to their dashboard  

**Alternate Flows:**  
None

**Exception Flows:**  
- Invalid credentials: The system displays the message:  
  *"The username or password is incorrect. Please try again."*  
- The user remains on the login page  

**Postconditions:**  
- Authentication is successful  
- The user session starts  
- Access to the appropriate dashboard is granted  

---

## ✅ Use Case: Create Tournament

**Name:**  
Create Tournament

**Actor:**  
Organizer

**Brief Description:**  
The Organizer creates a new tournament and configures its basic settings.

**Preconditions:**  
- The Organizer is logged in  

**Basic Flow:**  
1. The Organizer selects "Create Tournament"  
2. The Organizer enters tournament details (name, number of rounds, scoring system, tiebreak rules)  
3. The Organizer saves the configuration  

**Alternate Flows:**  
- Entering players manually or uploading a list  

**Exception Flows:**  
- Incomplete input: The system highlights the required fields  

**Postconditions:**  
- The tournament is created and settings are saved successfully  

---

## ✅ Use Case: Manage Players

**Name:**  
Manage Players

**Actor:**  
Organizer

**Brief Description:**  
Add players, confirm attendance, and manage player order.

**Preconditions:**  
- A tournament has been created  
- The Organizer is logged in  

**Basic Flow:**  
1. Add a single player or multiple players in bulk  
2. Confirm player attendance  
3. Sort players (randomly or by rating)  

**Alternate Flows:**  
- Remove a player before the tournament starts  

**Exception Flows:**  
- Incomplete data: The system displays an alert message  

**Postconditions:**  
- The player list and attendance statuses are updated  

---

## ✅ Use Case: Generate Round

**Name:**  
Generate New Round

**Actor:**  
Organizer

**Brief Description:**  
Generate the pairings for the next round using JaVaFo.

**Preconditions:**  
- The previous round is completed and approved  
- JaVaFo is available  

**Basic Flow:**  
1. The Organizer selects "Generate New Round"  
2. The system invokes JaVaFo to generate pairings  
3. The system displays the new pairings  

**Alternate Flows:**  
- Manually adjust pairings before confirming  

**Exception Flows:**  
- Pairing generation error: The system displays an alert  

**Postconditions:**  
- The new round pairings are saved  

---

## ✅ Use Case: Submit Round Results

**Name:**  
Submit Round Results

**Actor:**  
Arbiter

**Brief Description:**  
The Arbiter records the results of matches after the round is completed.

**Preconditions:**  
- The round has been completed  
- The Arbiter is logged in  

**Basic Flow:**  
1. The Arbiter opens the results page  
2. The Arbiter enters the results for all tables  
3. The Arbiter submits the results  

**Alternate Flows:**  
None

**Exception Flows:**  
- Incomplete results:  
  *"Round results are incomplete. Please fill in all required fields."*  

**Postconditions:**  
- Results are recorded and pending Organizer review  

---

## ✅ Use Case: Record Violations and Comments

**Name:**  
Record Violations and Comments

**Actor:**  
Arbiter

**Brief Description:**  
Record player violations or comments related to the round.

**Preconditions:**  
- The round is in progress or completed  
- The Arbiter is logged in  

**Basic Flow:**  
1. Select the table  
2. Select the player  
3. Record the violation type or comment  
4. Save the record  

**Alternate Flows:**  
- Record multiple violations in a single round  

**Exception Flows:**  
None

**Postconditions:**  
- Violation record is saved and player status is updated  

---

## ✅ Use Case: View Pairings

**Name:**  
View Pairings

**Actor:**  
Organizer, Arbiter, Guest

**Brief Description:**  
View current and past round pairings along with results.

**Preconditions:**  
- Pairings have been generated and approved  

**Basic Flow:**  
1. The user navigates to the pairings page  
2. The user selects the round  
3. The system displays the list of pairings and their statuses  

**Alternate Flows:**  
- View previous rounds  

**Exception Flows:**  
None

**Postconditions:**  
- The user can view the selected pairings  

---

## ✅ Use Case: View Standings

**Name:**  
View Standings

**Actor:**  
Organizer, Guest

**Brief Description:**  
View player rankings based on round results.

**Preconditions:**  
- At least one round result has been approved  

**Basic Flow:**  
1. The user opens the standings page  
2. The system displays standings sorted by points and tiebreak criteria  

**Alternate Flows:**  
None

**Exception Flows:**  
None

**Postconditions:**  
- The user can see the current rankings  

---

## ✅ Use Case: Archive Tournament

**Name:**  
Archive Tournament

**Actor:**  
Organizer

**Brief Description:**  
Move a completed tournament to the archive, where it is visible in the archived tournaments section.

**Preconditions:**  
- The tournament has been completed  

**Basic Flow:**  
1. The Organizer selects "Archive Tournament"  
2. The Organizer confirms the action  
3. The system saves the archived status  

**Alternate Flows:**  
None

**Exception Flows:**  
None

**Postconditions:**  
- The tournament is marked as archived  

---

## ✅ Use Case: Manage Tournament Settings

**Name:**  
Manage Tournament Settings

**Actor:**  
Organizer

**Brief Description:**  
Edit tournament settings (name, number of rounds, tiebreak rules) after creation.

**Preconditions:**  
- The tournament exists  
- The Organizer is logged in  

**Basic Flow:**  
1. Open the tournament settings page  
2. Update the required information  
3. Save the changes  

**Alternate Flows:**  
None

**Exception Flows:**  
- Invalid input: The system displays an alert  

**Postconditions:**  
- The tournament settings are updated  

---

## ✅ Use Case: Manage Forbidden and Predefined Pairs

**Name:**  
Manage Forbidden and Predefined Pairs

**Actor:**  
Organizer

**Brief Description:**  
Define pairs of players who cannot face each other (forbidden pairs) or pairs who must play (predefined pairs).

**Preconditions:**  
- The tournament has been created  

**Basic Flow:**  
1. Open the pairing management page  
2. Select the players to configure  
3. Save the configuration  

**Alternate Flows:**  
None

**Exception Flows:**  
- Selecting players not in the tournament: The system displays an alert  

**Postconditions:**  
- The pairing rules are updated in the database  

---


<footer align="center">
  <img src="https://github.com/user-attachments/assets/f235c828-117c-40d2-bc19-987bfcce6469" 
       alt="شطرنج القدس" 
       width="120" />
</footer>







