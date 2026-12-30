# Communications Reporting instructions

## Reporting code

- Keep Python scripts and their run instructions together in this repository. Describe how to run and verify each report and what a backup operator needs.
- Use synthetic or approved sample data when developing or testing. Keep live credentials and customer exports out of the Codex workspace and Git history.
- Use the approved execution environment for live jobs.

## Audit trail

- Before handing back Julian's Codex work, update the [audit trail](audit/README.md). Use one Markdown file per session, one per report or standalone program, and one per distinct code change.
- Record sessions that only investigated or reviewed work. For changes, link the session and affected report or program audits. Identify the changed files and Git revisions, assess risk before and after for each affected report or program, and record what was verified.
- Record only sessions and changes you can verify. Use a session reference when available and mark unknown details as unknown. Keep raw transcripts, credentials, and customer data out of the audit files.
