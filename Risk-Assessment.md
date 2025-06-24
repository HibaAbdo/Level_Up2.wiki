## Risk Assessment Table

### ![⚠️](https://github.com/user-attachments/assets/c2d3a557-935c-48ca-afc8-abe8a24d2883) Risk Assessment Table

| **Risk ID** | **Risk Description**                                                                                   | **Likelihood** | **Impact**                                     | **Probability (%)** | **Mitigation Strategy**                                                                                  | **Owner**           | **Status**     |
|---------|----------------------------------------------------------------------------------------------------|------------|---------------------------------------------|------------------|--------------------------------------------------------------------------------------------------------|------------------|-------------|
| **R1**      | Limited visibility into JaVaFo logic (black-box usage, hard to debug or modify)                    | Medium     | High                                       | 15%              | Rely on official documentation and test with different edge cases                                     | Backend Team     | Mitigated   |
| **R2**      | Lack of experience in frontend-backend integration                                                  | Medium     | High                                       | 10%              | Train team, use pair programming, divide responsibilities clearly                                     | Team Leader      | Mitigated   |
| **R3**      | Compatibility issues across different browsers and devices                                          | High       | High                                       | 15%              | Conduct extensive compatibility testing on multiple screen sizes and browsers                         | Frontend Team    | Open        |
| **R4**      | Unclear requirements and scope changes                                                              | Medium     | High                                       | 10%              | Continuously review requirements and document changes                                                  | Project Manager  | Mitigated   |
| **R5**      | TRF overwrite risk – files are overwritten without keeping backups                                 | Medium     | High – previous data may be lost           | 10%              | Create backup copy before overwriting TRF                                                             | Backend Team     | Open        |
| **R6**      | Navigation assumptions – UI assumes specific pages/buttons are always present                      | Low        | Low                                        | 5%               | Use conditional rendering and fallback routes                                                          | Frontend Team    | Open        |
| **R7**      | Incorrect user input can break round generation                      | Medium        | High                                        | 10%               | Use strict front-end validation and backend sanitization                                                          | Frontend + Backend    | Mitigated        |

---

## 📊 Probability vs. Impact Matrix

| **Probability (%)** | **Low Impact (L)** | **Medium Impact (M)** | **High Impact (H)**         | **Very High Impact (VH)** |
|---------------------|--------------------|------------------------|-----------------------------|----------------------------|
| **< 5%**            |                    |                        |                             |                            |
| **5–10%**           | R6                 |                        | R5                          |                            |
| **10–20%**          |                    |                        | R1, R2, R4, R7              |                            |
| **> 20%**           |                    |                        | R3                          |                            |




