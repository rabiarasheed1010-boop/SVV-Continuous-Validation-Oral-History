# SVV – Continuous Validation Evidence in CI Pipelines
## Digital Oral History Archive

### Lab objective
This lab defines measurable software quality criteria, automated validation checks, and evidence to preserve whenever developers submit code changes.

### System overview
The Digital Oral History Archive stores recorded interviews, manages interviewee publication permissions, and makes approved interviews available to the public.

### Quality problems identified
- Interviews may be published without permission.
- Private interviews may appear in public search results.
- Incomplete interview information may be accepted.
- Searching a large collection may be slow.
- Code changes may introduce unexpected failures.

### Repository contents
| File | Purpose |
|---|---|
| `Task1_Validation_Criteria.md` | Measurable quality criteria |
| `Task2_Automated_Validation_Checks.md` | Automated checks and their results |
| `Task3_Continuous_Validation_Evidence.md` | Evidence recorded by each CI run |

### How to upload this work to GitHub
1. Sign in to [GitHub](https://github.com/).
2. Select **New repository**.
3. Enter the repository name: `SVV-Continuous-Validation-Oral-History`.
4. Choose **Public** or **Private**, as instructed by your teacher.
5. Select **Create repository**.
6. On the repository page, select **Add file → Upload files**.
7. Upload these four Markdown files, keeping their filenames unchanged.
8. Select **Commit changes**.

### Important note about Task 2 results
The actual software and its CI pipeline were not provided with this lab question. Therefore, the Task 2 results are marked **Pending execution** rather than being presented as real test results. After implementing and running the tests, update the Actual result and Pass/Fail columns using the pipeline output.

### Conclusion
Continuous validation helps detect permission, privacy, data quality, performance, and software stability problems whenever code changes are submitted. Preserving test reports, commit identifiers, and pipeline status makes the validation process traceable.
