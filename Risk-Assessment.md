## Risk Assessment Table

### ![⚠️](https://github.com/user-attachments/assets/c2d3a557-935c-48ca-afc8-abe8a24d2883) Risk Assessment Table

| **Risk ID** | **Risk Description** | **Likelihood** | **Impact** | **Probability (%)** | **Mitigation Strategy** | **Owner** | **Status** |
|-------------|----------------------|----------------|------------|----------------------|--------------------------|-----------|------------|
| **R1** | Results may be submitted while incomplete, leading to incorrect standings. | High | High | 20% | Ensure all results are entered before enabling the "Next Round" or "Finish" button. | Frontend Team | In Progress |
| **R2** | Points calculation mismatch between white and black players. | Medium | High | 15% | Review the points logic to separate white/black scores clearly and add testing. | Frontend Team | Debugging |
| **R3** | Inconsistent UI across browsers/devices. | High | Medium | 15% | Use responsive CSS, test in Chrome, Safari, Edge. | Frontend Team | Open |
| **R4** | Bug in score sorting when number of rounds increases. | Medium | High | 10% | Tie round generation to max round count from user input. | Frontend Team | Open |
| **R5** | Backend integration delay due to unclear data model. | Medium | High | 20% | Design a clean and testable JSON structure early for results and violations. | Backend Team | Open |
| **R6** | Data loss on page refresh or app crash. | Low | High | 5% | Persist rounds and player state in `localStorage` after every update. | Frontend Team | Implemented |
| **R7** | Weak UX due to cluttered interface or complex flow. | Medium | Medium | 10% | Simplify forms, add tooltips, and collect user feedback during testing. | Frontend Team | Open |
| **R8** | Cumulative points miscalculated across rounds. | Medium | High | 10% | Keep round-specific and total scores clearly separated and updated properly. | Frontend Team | In Development |
| **R9** | Violation tracking logic may become buggy or inconsistent. | Low | Medium | 5% | Centralize violation logic, limit actions per player, test thoroughly. | Frontend Team | Improving |
| **R10** | Result payload format not compatible with backend API. | Medium | High | 10% | Design and agree on a unified data contract for match results and player status. | Backend Team | Coordinating |

---

## 📊 Probability vs. Impact Matrix

| **Probability (%)** | **Low Impact (L)** | **Medium Impact (M)** | **High Impact (H)** | **Very High Impact (VH)** |
|----------------------|---------------------|------------------------|----------------------|----------------------------|
| **< 5%**             |                     |                        |                      | R6                         |
| **5–10%**            |                     | R9                    | R8, R10              |                            |
| **10–20%**           |                     | R7                    | R2, R4, R5           |                            |
| **> 20%**            |                     |                        | R1, R3               |                            |


