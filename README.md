# Cowork Drop Zones

A pattern for building automated file-processing pipelines with Claude Cowork.

---

## What this is

A drop zone is a folder pair: an **Inbox** where you drop files, and an **Output** where processed results appear. A scheduled Claude job watches the Inbox, processes whatever it finds, and writes results to Output. You never open a terminal. You never click "run." You drop a file and walk away.

This repo documents the pattern — how to structure your folders, how to write the SKILL.md that drives the job, and how to think about the design decisions involved. It's a starting point, not a copy-paste template. Every drop zone is different because every processing task is different.

---

## Four use cases this pattern fits well

**Document summarization.** Drop PDFs or Word docs into an Inbox; get plain-text summaries in Output. Useful for reading queues, research archives, or any situation where you accumulate more to read than you have time for.

**Data normalization.** Drop exported CSVs from different sources; get a single normalized file in Output. The job handles column mapping, type coercion, and deduplication so you don't have to.

**Log or report triage.** Drop daily log exports or analytics reports into Inbox; get a digest with flagged anomalies in Output. The job looks for patterns you care about and surfaces them without you having to scan the raw data.

**Content transformation.** Drop files in one format; get them in another. Markdown to HTML, CSV to JSON, raw notes to structured outlines — the transformation logic lives in SKILL.md and can be as simple or complex as the task requires.

---

## How it works

```
Inbox/          ← you drop files here
Output/         ← processed results appear here
SKILL.md        ← instructions Claude follows each run
state.json      ← tracks which files have been processed
```

A Cowork scheduled task fires on your chosen interval. Claude reads SKILL.md for instructions, checks state.json to find unprocessed files in Inbox, processes them, writes results to Output, and updates state.json. Files already processed are skipped on the next run.

The scheduled task is connected to this folder in Cowork. SKILL.md is the only source of instructions for the job — nothing else controls its behavior.

---

## Notifications

Most drop zones benefit from sending a plain-text summary to a chat channel (Slack, Discord, or similar) when a run produces a meaningful result. The notification is optional, but it's a useful pattern: you drop files and walk away, then get a message when there's something to act on. Silent success is confusing; silent failure is dangerous.

The notification architecture has two parts. End-of-run summaries capture what the job processed: which files were handled, what output was generated, any skipped items. These are plain-text messages, batched once per run, sent only when there's something to report. They're non-blocking: if the notification fails, the job continues.

Separate from those end-of-run summaries is a critical-alert layer for P0 and P1 issues: security threats, data loss, state corruption, or any failure that breaks the job. These fire immediately when detected, before the job exits. They get priority visibility in your chat channel.

See SETUP.md for how to configure your notification channel, and SKILL-TEMPLATE.md for the code patterns.

---

## Security note

Security is a first-class concern when building automated jobs that run on a schedule and touch files on your machine. Plan your security posture before you write SKILL.md — what the job is allowed to read, what it's allowed to write, what constitutes a valid input file, and what should cause an abort. It's much harder to retrofit these guardrails after the fact. The implementation details of any security hardening you add are best left undocumented in public-facing files.

---

## This is a starting point

The files in this repo sketch the pattern. Your actual drop zone will have a SKILL.md specific to your task, a state.json specific to your file naming conventions, and Output files specific to your domain. Read DESIGN.md to understand the reasoning behind the structure, then adapt it to what you're actually building.
