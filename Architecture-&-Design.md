This section outlines the architectural design and layered structure of the web application, providing an overview of the components and their interactions.

## ![system](https://github.com/user-attachments/assets/5ba77be5-fb24-4d47-a458-72a0f80095cc) System Overview

Level_Up2 is a **Tournament Management System**, designed as a **web application** to help Admin, Organizers and Arbiters **manage chess tournaments** efficiently.

- **Admin** is responsible for creating and managing organizers accounts.  
- **Organizers** can create tournaments, configure rules, manage arbiters, players and rounds, and validate submitted results.  
- **Arbiters** input round results, log player violations, and maintain match records.  
- **Guests (public users)** can view tournament standings, player rankings, and round pairings through a read-only interface.  

The system ensures **organized tournament management**, **real-time updates**, and **efficient collaboration among different user roles**.

---

## ![database (2)](https://github.com/user-attachments/assets/12331e70-8803-4ece-8652-c7ca86386332) Architecture - Three Tier Model
![WhatsApp Image 2025-04-28 at 22 01 15_80295544](https://github.com/user-attachments/assets/c6c69697-e9f6-4ef2-ad69-e97bbc7dde70)
[Architecture .pdf](https://github.com/user-attachments/files/19947229/Architecture.pdf)


The Tournament Management System is based on a clear three-layer architecture:

**Presentation Layer**
- Built with **React**.
- Provides role-based access for **Guests**, **Arbiters**, **Organizers**, and **Admins**.
- Real-time notifications handled via **Firebase**.

**Business Logic Layer**
- Implemented using **Java Spring Boot**.
- Handles **authentication**, **tournament management**, **match results**, and **violation tracking**.
- Integrates **JaVaFo.jar** for Swiss-system pairing generation.
- Exposes **HTTP REST APIs** using **JSON** format.

**Data Layer**
- Built on **MySQL** database.
- Stores information about tournaments, matches, players, rounds, and standings.
- Main tables: players, matches, tournaments, rounds, players_tournaments.

The frontend communicates securely with the backend via **HTTP/JSON**, and the backend interacts with the database using **SQL queries**.
External services like **Firebase** support **authentication** and **real-time messaging**.

---

## ![component](https://github.com/user-attachments/assets/fb0866a3-67d8-489d-9696-c853b98db017) Components

**User authentication:**
Available for Admins, Organizers, and Arbiters through the login screen.

**Admin Interface:**  
Enables the Admin to create new Organizers accounts in the system.

**Organizer Interface:**  
Enables Organizers to create and manage tournaments, import players and arbiters, configure rules and tie-breaking criteria, generate new rounds, and validate results submitted by Arbiters.  
Organizers can also generate reports and monitor tournament progress.

**Arbiter Interface:**  
Enables Arbiters to input round results, log players violations during matches, and add comments about the game.  
Arbiters are responsible for ensuring the integrity of match reporting and maintaining accurate records for each round.

**Guest Access (View Only):**  
Enables Guests (public users) to view tournament standings, player rankings, and round pairings through a read-only interface.  
This component provides transparency and real-time updates for spectators.

**Database:**  
Serves as the central storage for all web-application data.  
This includes user accounts, tournament configurations, rounds, results, player violations, and reports.  
The database ensures that all changes made through the interfaces are persisted in a consistent and structured manner.

---

## ![data](https://github.com/user-attachments/assets/f77262d9-a9cb-4128-b851-8c3a288c0cb9) Database Design

![Blank diagram (3)](https://github.com/user-attachments/assets/58e053eb-cb8e-447e-837c-38d24d232fbe)

---

| Collection Name | Attributes |
|:----------------|:-----------|
| Tournaments | id, age_category, date, duration, game_type, name, place, rounds, type |
| Players | id, birth_date, blitz_rd, blitz_rating, classical_rd, classical_rating, club, fide_blitz_rating, fide_classical_rating, fide_number, fide_rapid_rating, last_seen, name, number, rapid_rd, rapid_rating, registration_date, school, status|
| Players_Tournaments| player_id, tournament_id, sb, bhc, bhc1, bhc2, games_played, points, rank  |
| Rounds | id, round_number, tournament_id|
| Matches| id, match_date, result, black_player_id, white_player_id, round_id, tournament_id |


[Blank diagram (1).pdf](https://github.com/user-attachments/files/19948920/Blank.diagram.1.pdf)


<footer align="center">
  <img src="![logo-removebg-preview](https://github.com/user-attachments/assets/96f1d61f-9cf7-4a57-8f2b-a7513bef90b7)" 
       alt="شطرنج القدس" 
       width="120" />
</footer>
