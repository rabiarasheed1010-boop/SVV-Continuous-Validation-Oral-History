# Task 1: Software Quality Validation Criteria

The following criteria are measurable and relate directly to the problems described in the Digital Oral History Archive scenario.

| Quality attribute | Validation criterion | Expected result |
|---|---|---|
| Functional correctness | Check that an interview cannot be published unless the interviewee's permission is recorded as approved. | The system publishes only interviews with approved permission. A publication request without permission is rejected. |
| Security | Check that private interviews are excluded from public search results. | Public users can see only interviews marked as public and approved for publication. Private interviews are not displayed. |
| Functional correctness | Check that required interview information, such as title, interviewee name, recording date, and recording file, is provided before saving. | The system rejects incomplete records and displays a validation message identifying missing information. |
| Reliability | Run the same valid save, permission, and search operations repeatedly (for example, 100 test iterations). | The operations complete without unexpected errors, crashes, or loss of saved data. |
| Performance | Measure the response time for a public search using a test collection of 10,000 interviews. | Search results are returned within 2 seconds under the defined test environment. |
| Maintainability | Run automated code-quality checks, such as linting and static analysis, on every code change. | No critical code-quality issues are reported, and the code follows the agreed project rules. |
| Usability | Check whether users receive clear messages when required information is missing or permission is not approved. | The system displays understandable messages explaining the problem and what the user needs to correct. |
| Security | Check that an ordinary public user cannot change publication permissions or access restricted interview records. | Unauthorized requests are denied, and restricted information is not disclosed. |

## Notes
- The 2-second search limit and 10,000-record dataset are proposed measurable targets for this lab. The organization should confirm them according to its actual needs and test environment.
- The reliability target of 100 iterations is also a proposed test target.
- Critical code-quality issues should block the pipeline until they are corrected.
