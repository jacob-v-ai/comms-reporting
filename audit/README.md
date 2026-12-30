# Audit trail

| Record | Location | What it captures |
| --- | --- | --- |
| [Session](templates/session.md) | `audit/sessions/YYYY-MM-DD/<session-id-or-time-slug>.md` | What Julian used Codex for, the outcome, and links to any changes or issues. |
| [Report or program](templates/workflow.md) | `audit/workflows/<report-or-program-slug>.md` | The report or program's purpose, how it runs, code entry points, current risk, and change history. |
| [Change](templates/change.md) | `audit/changes/YYYY-MM-DD-<change-slug>.md` | One distinct change, with the files and Git revisions involved, prior and resulting risks, and verification. |
| [Larger issue](issues/README.md) | `audit/issues/<issue-slug>.md` | A risk, incident, or decision that needs follow-up beyond one session. |

Use Julian's local start date for the session folder. Reuse the same session file if work continues on another day and date the follow-up in that file. If the Codex session ID is unavailable, use a unique name based on the local start time and task. Use the session file for investigations and reviews that produce no code changes.

Give each report one audit page covering the scripts, configuration, and dependencies it uses. Give an independently run program its own page when it performs a separate task, such as a Genesys bulk update. Document a program used only to produce a report on that report's page.

For each change, link back to its session and each affected report or program. If shared code affects multiple reports, use one change record and describe the impact on each. Add that record to each affected page's history and update the current assessment. Retain audit pages for retired reports and programs.

Use Git for code diffs. Record the actual before and after revisions when they exist, including whether the change started from a working tree with local edits. When a revision is pending, identify it as uncommitted and add the SHA in a dated follow-up once there is a matching commit. Preserve prior assessments in the change records. Mark unknown history, missing evidence, and unverified behavior explicitly.
