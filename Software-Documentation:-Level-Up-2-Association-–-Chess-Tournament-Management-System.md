# Software Documentation: Level Up 2 Association – Chess Tournament Management System

---

## 1. Introduction

- Goal:  
An online system that allows organizing chess tournaments using the Swiss system, including automatic pairings, result entry, and player management.

- Target Audience:  
Tournament organizers, referees, chess players.

- Important:  
The system is primarily designed to work in mobile phone browsers (Mobile Web App).

---

## 2. System Requirements

- Hardware Requirements:  
No special requirements. The system is adapted for use in mobile phone browsers but can also run in desktop browsers.

- Software Requirements:  
The system was developed using the following technologies:  
  - Java (Spring Boot), JaVaFo pairing engine: Backend  
  - React (Vite): Frontend  
  - Database: H2 (memory), with option to expand to MySQL  
  - The system is supported on modern mobile browsers (e.g., Chrome and Safari) as well as desktop browsers (Chrome, Firefox)

---

## 3. Installation Instructions

- Website Link:  
At this stage, there is no hosted version, as per the association's request. The system will be distributed only after development is complete (e.g., connection to a real database and other requirements) – for now, it must be run locally.

- Local Installation:  
1. Run `mvn clean package`  
2. Run `java -jar target/tournament_system-0.0.1-SNAPSHOT.jar`  
3. Open the Frontend – run `npm install` and then `npm run dev`  
4. The interface will open at: `http://localhost:5173`

---

## 4. User Instructions

**Organizer**  
- Manage New Tournament:  
  1. Log in with username and password (the system identifies the user type based on database permissions)  
  2. Click on "Create Tournament"  
  3. Enter details: name, location, dates, chief referee, number of players, number of rounds  
  4. Click on "Create"

- Add Players:  
  - Manually  
  - Upload from list  
  - Confirm player attendance: click on "Confirm Attendance" to update which players actually showed up

- Pair Round:  
  - Click on "Next Round"  
  - After pairing, results can be entered

- Enter Results:  
  1. Select round  
  2. Select result for each game  
  3. Manage violations:  
     - If needed, up to 3 violations can be entered using clickable boxes next to each result  
     - Each box opens a window to select violation type and add a note if needed  
     - Violations are saved in the player’s profile in the database

- Permission Management:  
  - Only an organizer can add referees via the "Referees" page in the side menu (menu appears only to organizer)  
  - Additional referee gets access only to the tournament assigned

**Referee**  
- After receiving access permission, can go to the referee page and:  
  - Enter results  
  - Enter violations  
  - View tables

**Guest**  
- Unregistered user can only view:  
  - Round pairings for existing rounds  
  - Results and standings table  
  - Cannot enter results, add players, or make changes

---

## 5. Frequently Asked Questions and Troubleshooting

- What if no pairing appears?  
  Make sure players have been entered and have appropriate scores for the next round.

- How to delete or update a result entered by mistake?  
  Go to the desired round in the dashboard, click on the match, and choose a new result or remove the existing one. Only the organizer can edit results.

- What if a player was added by mistake or didn’t actually show up?  
  Mark the player as "absent" via the attendance confirmation page before pairing the round.

- Why can’t the user log in?  
  Check that the username and password are correct, and that the user is defined in the system with appropriate permissions (organizer or referee).

---

## 6. Support

- No official support.
---
[תיעוד התוכנה.pdf](https://github.com/user-attachments/files/21300740/default.pdf)

