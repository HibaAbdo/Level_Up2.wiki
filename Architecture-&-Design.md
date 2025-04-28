This section outlines the architectural design and layered structure of the web application, providing an overview of the components and their interactions.

## System Overview

Level_Up2 is a **Tournament Management System**, designed as a **web application** to help Admin, Organizers and Arbiters **manage chess tournaments** efficiently.

- **Admin** is responsible for creating and managing organizers accounts.  
- **Organizers** can create tournaments, configure rules, manage arbiters, players and rounds, and validate submitted results.  
- **Arbiters** input round results, log player violations, and maintain match records.  
- **Guests (public users)** can view tournament standings, player rankings, and round pairings through a read-only interface.  

The system ensures **organized tournament management**, **real-time updates**, and **efficient collaboration among different user roles**.

---
## Architecture - Three Tier Model
[Architecture .pdf](https://github.com/user-attachments/files/19947229/Architecture.pdf)

![WhatsApp Image 2025-04-28 at 22 01 15_80295544](https://github.com/user-attachments/assets/c6c69697-e9f6-4ef2-ad69-e97bbc7dde70)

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

## Components

User authentication is available for Admins, Organizers, and Arbiters through the login screen.

---

**Admin Interface:**  
Enables the Admin to create new Organizer account in the system.

---

**Organizer Interface:**  
Enables the Organizer to create and manage tournaments, import players and arbiters, configure rules and tie-breaking criteria, generate new rounds, and validate results submitted by Arbiters.  
Organizers can also generate reports and monitor tournament progress.

---

**Arbiter Interface:**  
Enables the Arbiter to input round results, log player violations during matches, and add comments about the game.  
Arbiters are responsible for ensuring the integrity of match reporting and maintaining accurate records for each round.

---

**Guest Access (View Only):**  
Enables Guests (public users) to view tournament standings, player rankings, and round pairings through a read-only interface.  
This component provides transparency and real-time updates for spectators.

---

**Database:**  
Serves as the central storage for all application data.  
This includes user accounts, tournament configurations, rounds, results, player violations, and reports.  
The database ensures that all changes made through the interfaces are persisted in a consistent and structured manner.

---

## Data Flow

Admin, Organizers, and Arbiters interact with the system through their respective interfaces, performing various management and organizational tasks.

## Database Design

| Collection Name | Attributes |
|:----------------|:-----------|
| Users | user_id, username, email, password (hashed), role (Admin/Organizer/Arbiter), status (active/inactive) |
| Tournaments | tournament_id, name, start_date, end_date, rules, tie_breaking_criteria, organizer_id |
| Players | player_id, tournament_id, name, rating, federation |
| Rounds | round_id, tournament_id, round_number, date |
| Results | result_id, round_id, player1_id, player2_id, outcome (Win/Loss/Draw), arbiter_id |
| Violations | violation_id, player_id, round_id, description, arbiter_id, timestamp |
| Reports | report_id, tournament_id, created_by (Organizer), type (CSV/PDF), date_created |

![Blank diagram (2)](https://github.com/user-attachments/assets/62ea6fa2-4452-479d-a666-d286a09ad6e4)

[Blank diagram.pdf](https://github.com/user-attachments/files/19941148/Blank.diagram.pdf)
