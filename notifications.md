# Notification Architecture

This document explains the notification pattern used in drop zones and why it matters.

---

## Design principles

**Plain text only.** No emojis, no Markdown bold or italics. Plain text is scannable, works everywhere, and won't break on platform differences.

**Send only when there's something to report.** Every notification has an explicit skip condition. Never send "nothing happened" or "everything is normal." A notification means the user needs to know something.

**Batch within a run.** If your job processes three files, send one notification with three items, not three separate notifications. Batching keeps your chat channel readable.

**Non-blocking.** All notifications are wrapped in try/except. If Slack is down, a rate limit is hit, or permission is denied, the notification fails gracefully and the job continues. A notification failure must never abort the job.

**Self-identifying header.** Every message begins with a title in Title Case on its own line. `[Title Case Title]` appears before the body so the source is immediately visible without opening the message.

---

## Message format

Every notification follows this shape:

```
[Title Case Title]

[Body: one line per item, be specific]
[Second item if applicable]

- Claude, [bespoke 2 to 5 word signature]
[optional footer: path to output or log file]
```

Blank lines separate the title from the body and the body from the signature. The signature and footer are adjacent with no blank line between them.

The header should be specific to your job. Examples: `[Document Summarization]`, `[CSV Normalization Complete]`, `[Invoice Digest]`.

The body lists what was done: processed items, counts, action items, anything the user needs to act on. Avoid repeating information other notifications already covered. Include names, amounts, order numbers, dates, anything specific.

The signature is a short, bespoke line (2 to 5 words) that falls back to a signature pool if you run out of creative ones. Examples: `- Claude, files processed`, `- Claude, normalization done`, `- Claude, report ready`.

The footer is the path to the relevant output, log, or summary file. Use workspace-relative paths (e.g., `Drop Zone/Output/YYYY-MM-DD/summary.md`), not internal session paths.

---

## When to send: end-of-run summaries

Send an end-of-run summary when:

- Files were processed and output was generated
- An anomaly or flag was detected that warrants investigation
- The job completed with a notable pattern (e.g., "all items skipped because of missing field X")

Don't send when:

- The inbox was empty
- All files were skipped due to expected conditions (file type mismatch, already processed)
- Nothing went wrong and nothing was found

The notification is optional. If your drop zone doesn't need to notify (e.g., it's a data pipeline that only matters to you), omit this step entirely.

---

## Critical alerts: P0 and P1

P0 and P1 alerts are separate from end-of-run summaries. They fire immediately when the job detects a critical failure, before the job exits.

**P0 (Immediate action required):**
- Security threats (e.g., prompt injection detected in input)
- Data loss (a file was deleted accidentally)
- State corruption (state.json is malformed and unrecoverable)
- Accidental overwrite of important data

**P1 (Action needed soon):**
- Job could not complete (critical error midway through)
- Browser or external tool unreachable after retries
- State file or tracker corrupted (recoverable but needs attention)
- Something in the Claude workflow is fundamentally broken

**Not used for:**
- Empty inbox, organic skips, transient mount failures
- Single-item errors that don't affect the rest of the run
- Expected conditions (file type mismatch, rate limits that resolve)

Format a P0/P1 alert as:

```
[P0] Job Name
or
[P1] Job Name

Severity: [P0/P1]
Job: [drop zone name]
Time: [ISO timestamp]
Issue: [what went wrong in one sentence]
Details: [what happened, leading conditions, error output, stack trace if relevant]
Impact: [what this breaks, what data is at risk, what stops working]
Recommended Action: [what the user should do: check a file, restore a backup, inspect the log, etc.]

- Claude, P0 Alert
[Log file path]
```

Wrap in try/except. If sending the alert fails, log it and continue to exit. The job has already detected a critical issue; a notification failure is secondary.

---

## Privacy guardrail

**The notification must never include file content, personal data, or raw input text.** Notifications go to a chat channel that may be shared or logged. Include only high-level summaries: counts, filenames, processing status, action items.

Examples of what not to include:
- The content of a PDF that was summarized
- The raw CSV data
- Parsed values from a form
- Email addresses or phone numbers from input files
- Financial amounts or account numbers
- Any sensitive field from the processed data

Instead, reference the output file where the full details live: `See Drop Zone/Output/report.txt for details.`

---

## How to add notifications to your drop zone

1. **Define the trigger.** What exact condition warrants sending a notification? Write this as an if-statement: `if processed_count > 0`, or `if critical_flag_detected`, or `if output_generated`. Be specific.

2. **Choose the header.** Use Title Case, match your job's name or purpose. Examples: `[Document Summarization]`, `[CSV Normalization]`, `[Log Analysis]`. No dates or timestamps in the header; Slack provides those.

3. **Write the body.** One line per item. Include the minimum the user needs to act or decide. Be specific: names, counts, dates, urgency levels. Avoid generic statements like "processing complete." Instead, tell the user what was actually done.

4. **Add the signature.** A bespoke 2 to 5 word line that's witty or descriptive. Examples: `- Claude, summaries ready`, `- Claude, files normalized`, `- Claude, analysis complete`. The dash and space are part of the format.

5. **Add a footer** if relevant. The path to the output file or log where the user can see full details. Omit the footer if the notification itself contains all the necessary detail.

6. **Wrap in try/except.** Catch any exception (network error, permission denied, rate limit) and log it. Never raise or exit on notification failure.

7. **Test before scheduling.** Run the job manually once with a test file in Inbox, and verify that the notification arrives in your channel with correct formatting and content.

---

## Notification registry template

When you add a notification to your drop zone, document it in a table like this (keep it in your SKILL.md or in a comment for reference):

| Trigger | Header | Schedule | Notes |
|---------|--------|----------|-------|
| Files processed | `[Drop Zone Title]` | On each run | Plain-text summary, batch within run |
| P0/P1 critical issue | `[P0] Drop Zone` / `[P1] Drop Zone` | Immediately on detection | Severity, issue, impact, recommended action |

---

## Debugging notification issues

**Notification didn't arrive.** Check that the channel ID is correct in your SKILL.md and that your Cowork Slack connector is authenticated. Run the job manually with the session open to see any error output.

**Notification has the wrong format.** Check that blank lines are placed correctly (after the header, after the body). Verify the signature is on its own line with a dash and space before it. Test with a manual run.

**Notification includes sensitive data.** Review your SKILL.md to find where the sensitive field is being added. Replace it with a reference to the output file or a high-level summary instead.

**Too many notifications.** You may be sending one per item instead of batching. Refactor to collect all items into a list, then send one message with all items at the end of the run.
