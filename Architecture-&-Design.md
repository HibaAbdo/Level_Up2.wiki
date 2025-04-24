
# Architecture – Three Tier Model

The Tournament Management System is structured based on the three-tier architecture model:

## 1. Presentation Layer (שכבת ההצגה)
- Interacts directly with the users: Admin, Organizer, Arbiter, Guest.
- Responsibilities:
  - Display tournament data, forms, and results.
  - Collect input such as login credentials, round results, and player data.
- In our system:
  - "Log In", "Create Tournament", "Input Results", "View Standings", "View Pairs" are part of this layer.

## 2. Business Logic Layer (שכבת הלוגיקה)
- Handles all use case logic and validations:
  - Generates pairings using JaVaFo.
  - Validates input, processes violations, and enforces tournament rules.
- In our system:
  - "Generate New Round", "Approve/Reject Results", "Record Violations", "Generate Reports".

## 3. Data Layer (שכבת הנתונים)
- Interfaces with the database to store and retrieve:
  - User data, tournament configuration, results, and violations.
- In our system:
  - All use cases interact with the database – especially: "Input Results", "Generate Reports", "Create Organizer".

Each layer communicates with the one below it, ensuring modular, testable, and scalable structure.
