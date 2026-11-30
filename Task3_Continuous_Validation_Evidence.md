# Task 3: Continuous Validation Evidence

Whenever the CI pipeline executes, it should generate and preserve the following evidence. This evidence helps the organization understand whether the software meets its quality requirements and makes each validation run traceable.

| Evidence required | Information to be recorded |
|---|---|
| Validation test results | Total number of tests executed, number passed, number failed, and number skipped. |
| Quality check outcomes | Each quality attribute checked, the related criterion, and whether the criterion was satisfied or not satisfied. |
| Failed validation conditions | Name of the failed test, expected result, actual result, error message, and relevant log details. |
| Software version | Git commit identifier (commit SHA), branch name, and, where applicable, release or version number. |
| Pipeline execution status | Whether the pipeline completed successfully or failed, along with the execution date and time. |
| Validation report | Overall summary of the run, including test totals, failed checks, quality status, and a final pass/fail conclusion. |

## Example of a validation evidence record

The following is an example format. The values must be filled using the real CI pipeline output.

| Evidence item | Example information |
|---|---|
| Software version | Commit: `a1b2c3d` (example identifier only) |
| Pipeline status | Success or Failure |
| Tests executed | 8 |
| Tests passed | 7 |
| Tests failed | 1 |
| Failed check | Public search displays a private interview |
| Expected result | Private interviews must not appear in public search results. |
| Actual result | Record the actual output from the test run. |
| Validation conclusion | Pass if all required checks pass; otherwise, Fail. |

## Where evidence should be stored
- Store automated test reports as CI pipeline artifacts.
- Preserve application and test logs for failed checks.
- Keep the commit SHA with every pipeline report.
- Retain evidence according to the organization's project and audit requirements.

## Conclusion
Continuous validation evidence provides a record of software quality after every code change. It helps developers find defects early, confirms whether quality criteria are met, and allows the organization to track the quality of each software version.
