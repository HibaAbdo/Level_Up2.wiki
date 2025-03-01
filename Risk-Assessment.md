## Risk Assessment Table

| **Risk Code** | **Description of Risk** | **Impact (L, M, H, VH)** | **Probability (%)** | **Plan to Reduce Impact** |
|--------------|--------------------------|--------------------|----------------|--------------------------|
| **R1** | Unauthorized access or data loss due to weak security or backup failure. | VH | 5% | Implement multi-factor authentication, encrypt data, and conduct regular backups with recovery testing. |
| **R2** | Slow response times or unexpected errors due to poor performance or insufficient testing. | H | 10% | Optimize database queries, improve caching mechanisms, and conduct thorough performance testing. |
| **R3** | Compatibility issues with different browsers and devices. | H | 15% | Perform extensive compatibility testing to ensure support for all browsers and devices. |
| **R4** | Project scope creep or delays leading to excessive resource consumption. | M | 10% | Use Agile methodologies, define a clear project scope, and implement strict scheduling. |
| **R5** | Poor documentation and knowledge transfer leading to project maintenance difficulties. | M | 10% | Establish clear documentation standards and encourage knowledge-sharing sessions. |
| **R6** | Low user adoption due to inefficient design and usability issues. | M | 10% | Gather user feedback, improve UI/UX design, and conduct usability testing. |

## Probability vs. Impact Table

| **Probability (%)** | **Low Impact (L)** | **Medium Impact (M)** | **High Impact (H)** | **Very High Impact (VH)** |
|--------------------|----------------|----------------|----------------|----------------|
| **< 5%** | | | | **R1** |
| **5-10%** | | **R4, R5, R6** | **R2** | |
| **10-20%** | | | **R3** | |
| **20-50%** | | | | |
| **> 50%** | | | | |
