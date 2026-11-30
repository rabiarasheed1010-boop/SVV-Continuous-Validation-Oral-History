# Task 2: Automated Validation Checks

The following automated tests are designed to check the quality criteria from Task 1. They should execute automatically whenever a developer submits a code change, such as through a pull request or a push to the main branch.

| Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|
| Functional correctness | Submit a publication request for an interview whose permission status is not approved. | The system rejects the request and does not publish the interview. | Pending execution – record the response from the CI test run. | Pending |
| Security | Search for a private interview using the public search function. | The private interview is not included in the public results. | Pending execution – record whether the private interview appeared. | Pending |
| Functional correctness | Try to save an interview with one or more required fields missing. | The system rejects the incomplete record and identifies the missing field(s). | Pending execution – record the validation response. | Pending |
| Reliability | Execute valid save, permission-check, and search operations 100 times using automated tests. | All operations complete without unexpected failures or data loss. | Pending execution – record successful and failed iterations. | Pending |
| Performance | Search a test database containing 10,000 interview records and measure response time. | Search completes within the target of 2 seconds in the defined test environment. | Pending execution – record the measured response time. | Pending |
| Maintainability | Run the project's configured linter and static-analysis tools. | No critical code-quality issues are reported. | Pending execution – record the tool report and issue count. | Pending |
| Usability | Submit an incomplete interview form and check the displayed validation message. | A clear message explains which required information is missing. | Pending execution – record the message shown by the application. | Pending |
| Security | Send a request from a public-user account to change an interview's permission or access a restricted record. | The system denies the unauthorized request and does not reveal restricted data. | Pending execution – record the response and access-control result. | Pending |

## How these checks work in a CI pipeline
1. A developer pushes code or creates a pull request.
2. The CI pipeline checks out the latest code.
3. The pipeline installs the required dependencies.
4. Automated functional, security, reliability, performance, and code-quality tests execute.
5. The pipeline records each test result.
6. If a required check fails, the pipeline reports failure so the developer can investigate and fix the problem.
7. The pipeline preserves the test report and the commit identifier.

## Result recording
The Actual result and Pass/Fail columns are intentionally marked **Pending** because no application source code or pipeline execution output was supplied. After running the tests:
- Write the observed result in the Actual result column.
- Write **Pass** if the observed result meets the expected result.
- Write **Fail** if it does not.
- Keep **Pending** only for checks that have not yet been executed.

A test should not be marked Pass merely because it has been designed.
