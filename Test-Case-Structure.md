# ![teacher](https://github.com/user-attachments/assets/65ce8d09-1068-48cf-bd69-e9e57fdcda30) 1. Introduction
This document outlines the test plan for the Tournament Management System, focusing on key functionalities related to tournament creation, management, player handling, and round progression. The goal of these tests is to ensure the quality and stability of the software before release.

# ![testing (1)](https://github.com/user-attachments/assets/1fe3e071-03f3-42a9-9eb3-7c89f299a494) 2. Test Scope
The scope of this test includes:
* Tournament creation and setup.
* Player management (add, edit, delete, sort, add by list).
* Tournament settings modification and deletion.
* Round progression, match generation, and result assignment.

# ![bug](https://github.com/user-attachments/assets/a72379bd-5933-46ed-959b-d3ef6ea4c928) 3. Test Cases

| Test Case ID | Feature                          | Test Scenario                                                            | Test Steps                                                                                   | Expected Result                                                              | Actual Result                     | Status       |
|--------------|----------------------------------|---------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|-----------------------------------|--------------|
| TC01         | Mobile Compatibility             | Test layout on small mobile screens                                      | Open app on phone → navigate between pages                                                   | Layout is responsive and usable across all screen sizes| Initially broken, now fixed       | ✅ Pass       |
| TC02         | TRF File Format Compliance       | Generate TRF file correctly                                    | Generate TRF file with correct format                                                          | Tournament is parsed and rounds generated                                   | Failed due to format    | ❌ Fail |
| TC-03        | TRF File Format Compliance       | Load correct frame and fill values                             | Start tournament → Select TRF frame → Check round creation                                                    | Round is created with proper formatting and valid values          | ✅ Pass |
| TC04         | Create Players                   | Create player manually using modal                                       | Click "Add Player" → enter name & fide number → click Save                                       | Player appears in list                                                      | Works as expected                  | ✅ Pass       |
| TC05         | Import Players from List         | Create multiple players from text area                                    | Open "Add Players by List" → paste names → click Create                                     | All players added                                                           | Works as expected                  | ✅ Pass       |
| TC06         | Generate Pairings (Rounds Page)  | Generate next round only when all results filled                         | Fill match results → click “Next Round”                                                     | New round generated                                                         | Works as expected                  | ✅ Pass       |
| TC07         | Archived Tournament Recovery     | Restore a previously archived tournament                                 | Go to "Archived" → click restore                                                             | Tournament reappears in active list                                          | Works as expected                  | ✅ Pass       |
| TC08         | API Integration (Backend)        | Send request to `/api/flow/next-round` to generate next round            | Fill TRF → send POST request → receive JSON of pairings                                     | Pairings returned with correct format                                       | Works as expected                  | ✅ Pass       |
| TC09         | Load Players to Rounds           | Rounds should use real players not placeholder names                     | Add players from UI → click "Next Round"                                                    | Matches generated with actual player names                                  | Initially used placeholders → fixed | ❌ Fail → ✅ Pass |
| TC-10        | Violation Handling               | Add violations to a player                                     | Go to Rounds → Click violation square → Add violation → Save                                                 | Violation appears on the player slot                              | ✅ Pass |
| TC-11        | Guest Homepage                   | View standings as guest                                        | Access homepage without login → Click “View Standings”                                                       | Standings table is displayed read-only                            | ✅ Pass |
| TC-16        | Backend Result Recording         | Send results to backend for storage                            | POST to /api/record/results with match results                                                               | Response 200 OK and data saved                                    | ✅ Pass |


