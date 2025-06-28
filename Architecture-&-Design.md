This section outlines the architectural design and layered structure of the web application, providing an overview of the components and their interactions.

## ![system](https://github.com/user-attachments/assets/5ba77be5-fb24-4d47-a458-72a0f80095cc) System Overview

Level_Up2 is a **Tournament Management System**, designed as a **web application** to help Organizers and Arbiters **manage chess tournaments** efficiently.

- **Organizers** is responsible for creating tournaments, configuring rules, managing arbiters, players and rounds, and validating submitted results.  
- **Arbiters** input round results, log player violations, and maintain match records.  
- **Guests (public users)** can view tournament standings, player rankings, and round pairings through a read-only interface.  

The system ensures **organized tournament management**, and **efficient collaboration among different user roles**.

---

## ![database (2)](https://github.com/user-attachments/assets/12331e70-8803-4ece-8652-c7ca86386332) Architecture - Three Tier Model
![WhatsApp Image 2025-04-28 at 22 01 15_80295544](https://github.com/user-attachments/assets/c6c69697-e9f6-4ef2-ad69-e97bbc7dde70)
[Architecture .pdf](https://github.com/user-attachments/files/19947229/Architecture.pdf)


The Tournament Management System is based on a clear three-layer architecture:

**Presentation Layer**
- Built with **React-Vite**.
- Provides role-based access for **Guests**, **Arbiters**, and **Organizers**.

**Business Logic Layer**
- Implemented using **Java Spring Boot**.
- Handles **authentication**, **tournament management**, **match results**, and **violation tracking**.
- Integrates **JaVaFo.jar** for Swiss-system pairing generation.
- Exposes **HTTP REST APIs** using **JSON** format.

**Data Layer**
- Built on **JPA** database.
- Stores information about tournaments, matches, players, rounds, and standings.
- Main tables: arbiters, players, matches, tournaments, rounds.

The frontend communicates securely with the backend via **HTTP/JSON**, and the backend interacts with the database using **SQL queries**.

---

## ![component](https://github.com/user-attachments/assets/fb0866a3-67d8-489d-9696-c853b98db017) Components

**User authentication:**
Available for Organizers, and Arbiters through the login screen.

**Organizer Interface:**  
Enables Organizers to create and manage tournaments, import players , configure rules and tie-breaking criteria, generate new rounds, and validate results submitted by Arbiters.  
Organizers can also monitor tournament progress.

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
| tournaments | id, name, country, city, start_date, end_date, rounds, number_of_players, type, bye_value, tie_breakers, arbiter_id, players|
| players | id, player_id, gender, name, rating, birth_year, country, fide_id, total_score, rank, confirm_attendance, tournament_id, white_player, black_player|
| arbiters| id, name, title, fide_id, tournament_id|
| rounds | id, round_number, tournament_id, matches|
| matches| id, table_number, white_player_id, black_player_id, result, round_id|


[Blank diagram (1).pdf](https://github.com/user-attachments/files/19948920/Blank.diagram.1.pdf)




flowchart LR
  subgraph Frontend [Presentation Layer]
    A[Guest<br/>(view-only)] -->|GET /api/standings, /api/pairings| B[React-Vite]
    C[Arbiter] -->|POST /api/results, /api/violations| B
    D[Organizer] -->|POST/PUT /api/tournaments<br/>/api/players<br/>/api/rounds| B
  end

  subgraph Backend [Business Logic Layer]
    B -->|HTTP/JSON| E[Spring Boot REST]
    E --> F[AuthService<br/>(JWT / Spring Security)]
    E --> G[TournamentService<br/>(CRUD + JaVaFo)]
    E --> H[PlayerService]
    E --> I[RoundService]
    E --> J[ViolationService]
  end

  subgraph Database [Data Layer]
    F -->|validate token| K[(users)]
    G -->|read/write| L[(tournaments)]
    H -->|read/write| M[(players)]
    I -->|read/write| N[(rounds & matches)]
    J -->|read/write| O[(violations)]
  end

  style Frontend fill:#f9f,stroke:#333,stroke-width:1px
  style Backend  fill:#cff,stroke:#333,stroke-width:1px
  style Database fill:#fcf,stroke:#333,stroke-width:1px

