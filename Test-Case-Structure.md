# ![teacher](https://github.com/user-attachments/assets/65ce8d09-1068-48cf-bd69-e9e57fdcda30) 1. Introduction
This document outlines the test plan for the Tournament Management System, focusing on key functionalities related to tournament creation, management, player handling, and round progression. The goal of these tests is to ensure the quality and stability of the software before release.

# ![testing (1)](https://github.com/user-attachments/assets/1fe3e071-03f3-42a9-9eb3-7c89f299a494) 2. Test Scope
The scope of this test includes:
* Tournament creation and setup.
* Player management (add, edit, delete, sort, add by list).
* Tournament settings modification and deletion.
* Round progression, match generation, and result assignment.

# ![bug](https://github.com/user-attachments/assets/a72379bd-5933-46ed-959b-d3ef6ea4c928) 3. Test Cases

| Test Case ID | Feature                     | Test Scenario                                        | Test Steps                                                                                         | Expected Result                                                |
|--------------|-----------------------------|------------------------------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| TC-03        | Edit player                 | Edit an existing player's name                       | Go to Players page → click the edit icon next to a player → edit the name → click Save             | The player’s name is updated successfully                      |
| TC-04        | Delete player               | Delete a player from the table                       | Go to Players page → click the delete icon next to a player → confirm deletion                     | The player is removed from the list                            |
| TC-05        | Save CSV                    | Save round results as CSV                            | Go to Rounds page → click the “💾 Save as CSV” button                                              | The file downloads correctly in proper format                  |
| TC-06        | Import tournament file      | Upload a tournament file in CSV format               | Go to tournament page → click Import → select CSV → click Upload                                   | Initially failed due to wrong formatting → fixed and succeeded |
| TC-07        | Generate next round         | Generate a new round after previous results filled   | Go to Rounds page → fill in results for each match → click “Next Round”                            | A new round is generated and displayed                         |
| TC-08        | Delete last round           | Remove the last round                                | Go to Rounds page → click “Delete Last Round”                                                      | The last round is removed from the table                       |
| TC-09        | Export rounds as CSV        | Export all rounds to a downloadable CSV              | Go to Rounds page → click “💾 Save as CSV”                                                         | All rounds are saved to CSV in correct format                  |
| TC-10        | View all rounds             | View all completed rounds                            | Go to Rounds page → click “All Rounds”                                                             | All round tables are displayed below                          |
| TC-11        | Fullscreen view             | Zoom into a full round table                         | Go to Rounds page → click the “🔍” button                                                          | A fullscreen modal appears showing the round                   |
| TC-13        | Logout                      | Log out the user                                     | Click “Logout” in the top navigation bar                                                           | User is redirected to guest homepage                           |
| TC-15        | Restore archived tournament | Bring back an archived tournament                    | Go to Archived Tournaments → click “Restore” on a tournament                                       | Tournament is added back to the My Tournaments list            |
| TC-16        | View guest standings        | Show standings in guest view                         | Go to Guest homepage → click “Standings”                                                           | Standings table appears with correct player order              |

