# Code0 QA Assessment - Prajwal Awaghade

Software Test Engineer Intern | Frigga Cloud

## Scope and repository

- Product under test: CodeZero AI IDE (frigga.code0), version 2.3.5; internal build 2.3.5+53 (944a9ce).
- **Selected public GitHub repository:** [PRAJWAL405/Shopverse](https://github.com/PRAJWAL405/Shopverse).
- Branch: master.
- HEAD recorded during verification: [e90cfa72ca27a6b32f0121fcdb9d2b3baaa07591](https://github.com/PRAJWAL405/Shopverse/commit/e90cfa72ca27a6b32f0121fcdb9d2b3baaa07591).
- Test environment: Windows 11 Home Single Language 26H2 (x64), VS Code 1.151.1, GitHub Copilot CLI 1.0.129.
- Shopverse is used as source material only. This is a QA assessment of Code0, not a separate QA assessment of Shopverse. The recorded HEAD is the verification snapshot, not proof that every historical AI response used exactly that commit or an unchanged working tree.

## Submission index

| Requirement | File |
| --- | --- |
| Environment and setup report | [01_Environment_and_Setup_Report.pdf](01_Environment_and_Setup_Report.pdf) |
| Selected public GitHub repository | [Shopverse](https://github.com/PRAJWAL405/Shopverse) |
| 25 executed test cases | [02_Test_Cases.xlsx](02_Test_Cases.xlsx) |
| Scenario coverage matrix | [03_Scenario_Coverage_Matrix.xlsx](03_Scenario_Coverage_Matrix.xlsx) |
| Individual bug reports | [04_Bug_Reports.xlsx](04_Bug_Reports.xlsx) |
| Screenshots and recordings | [Complete submission package (ZIP)](Prajwal_Awaghade_Code0_QA_Assessment.zip) (also embedded in the bug report and setup report) |
| Code0 usage reflection (5 examples) | [05_Code0_Usage_Reflection.pdf](05_Code0_Usage_Reflection.pdf) |

## Execution summary

| Metric | Result |
| --- | ---: |
| Total test cases | 25 |
| Passed | 21 |
| Failed | 2 |
| Blocked | 2 |
| Pass rate (passed / total) | 84% |
| Conclusive results (pass or fail / total) | 92% |
| Required scenario groups mapped | 8/8 |
| Documented defects | 3 |

## Defect summary

| ID | Finding | Severity | Status |
| --- | --- | --- | --- |
| BUG-01 | Indexing remains unavailable; dedicated Functions and Graph workflows cannot load catalogue data | Major | Open; root cause not confirmed |
| BUG-02 | Incorrect source line in one of three repeated configuration queries | Minor | Open; intermittent |
| BUG-03 | Nonexistent OrderService.checkout() method cited as an alternative in two negative queries | Minor | Open; repeated |

TC-04 failed during indexing; TC-16 and TC-17 were blocked by catalogue unavailability. TC-18 failed because of an incorrect source citation. TC-20 and TC-21 passed their primary absence-detection checks but exposed the separate supplementary method error (BUG-03). Chat and Git Tree remained usable. No product fix has been verified; the missing Copilot dependency was an external setup issue and recovery was observed.

## Complete submission

[Download all reports and supporting evidence as a ZIP](Prajwal_Awaghade_Code0_QA_Assessment.zip). The ZIP includes the original folder structure for offline review.

## Evidence notes

The Screenshots folder inside the ZIP contains the same seven labeled images embedded in the defect workbook, including previously cropped images used to omit unrelated source or editor content. Evidence IDs match the defect workbook. The environment report contains the Windows and installed extension screenshots and editor version transcript.

The log file contains selected original CodeZero Output lines relevant to BUG-01, not the full raw log. The 32.9-second screen recording retains the original timeline and CodeZero views; unrelated right-side chat UI was cropped and audio removed for submission. It shows Graph around 3 seconds, Functions around 7 seconds and Git Tree around 20 seconds. The original recording is identified in the defect workbook.

The exact indexing root cause remains unconfirmed. The captured failure and blocked workflows require retesting when the catalogue is available. Suggestions for usability improvement and feature requests are separately classified in the bug workbook.
