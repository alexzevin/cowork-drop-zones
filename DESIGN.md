# Design Notes

Why the drop zone pattern is structured the way it is.

---

## Why two folders instead of one

A single folder where files go in and processed versions come out sounds simpler, but it creates ambiguity. Is a file in the folder an input waiting to be processed, or an output that's already been processed? The job has to guess, and guessing leads to either re-processing files or skipping new ones.

Separate Inbox and Output folders eliminate the ambiguity entirely. Inbox is always inputs. Output is always results. The state file tracks what's been processed without the folder structure having to do double duty.

The separation also makes it easy to inspect the system at a glance. If Inbox has files and Output doesn't, the job hasn't run yet. If both have files, it has. If Inbox is empty and Output has files, everything is working.

---

## Why a state file instead of moving or deleting processed files

The obvious alternative to a state file is to move processed files from Inbox to an Archive folder, or delete them. This works, but it has two problems.

First, it makes reruns harder. If Output is wrong or the job logic changes, you'd need to restore files from Archive to Inbox to reprocess them. With a state file, you just clear the relevant entry and rerun.

Second, deletion is irreversible. An automated job that permanently removes files is a much higher-stakes system than one that only writes. A bug in the deletion logic can cause real data loss. The state file approach keeps all your original inputs intact.

The cost is a small amount of bookkeeping in state.json. The benefit is a more recoverable, inspectable system.

---

## Why SKILL.md is the exclusive source of instructions

The job runs unattended on a schedule. It has no human in the loop to clarify ambiguous instructions or override bad behavior. This makes instruction clarity more important than it is in interactive use.

SKILL.md being the single, explicit source of instructions means you know exactly what the job will do. You don't have to reason about whether something in a processed file might be interpreted as a command. You don't have to worry about the job's behavior drifting based on the content of its inputs. The instructions are static, version-controlled, and in a file you control.

This also makes debugging straightforward. If the job does something unexpected, the explanation is either in SKILL.md or in the specific input that triggered it — not in some ambient context the job accumulated over time.

---

## Why processing is sequential, not parallel

Processing files in parallel is faster, but it creates several problems for an automated job.

State file writes become a concurrency hazard. If two parallel operations both read the current state, make changes, and write back, one of them overwrites the other's changes. You'd need locking, which adds complexity.

Errors are harder to attribute. When something goes wrong in a parallel run, which file caused it? Sequential processing means each file's result is recorded before the next one starts, making failures easy to pin to a specific input.

For the volume of files a drop zone typically handles — tens, maybe hundreds of files per run — sequential processing is fast enough. If you're processing thousands of files and latency matters, you need a different architecture than this pattern.

---

## Why the scheduled task runs at the interval it does

The right interval depends entirely on your use case.

Hourly is appropriate when inputs arrive throughout the day and you want results quickly. Daily is appropriate when inputs are batched (e.g., a nightly export) or when the processing is heavy and running it more often wastes resources.

Shorter intervals aren't always better. Every run has overhead: reading state, scanning Inbox, writing Output. If Inbox is usually empty, you're paying that overhead for nothing. Match the interval to how often you actually drop files.

---

## Why notifications matter

Scheduled jobs run unattended. You don't watch them run. This creates a visibility problem: when a job completes silently, you have no idea whether it succeeded or failed, whether it found anything to process, or whether something went wrong halfway through.

End-of-run summaries solve the first part. A plain-text notification tells you what the job processed, which files were handled, and what the next steps are. This turns a silent background process into something you stay informed about. You don't have to check the logs or the Output folder; the message comes to you.

The second part is alerting on critical failures. If the job detects data loss, state corruption, or any situation where it can't continue, that's a P0 or P1 alert. These fire immediately, before the job exits, so you can respond fast. The alert includes severity, what went wrong, and what to do next. Unlike end-of-run summaries, critical alerts are always sent.

Both notification types are wrapped in try/except. A Slack failure, a network timeout, or a rate limit must never abort the job or corrupt the run. The job sends what it can, logs any notification failures, and continues.

The notification pattern also influences SKILL.md design: you specify which conditions warrant a message, what goes in the body (what details the user needs), and what should never appear (file contents, personal data, raw input text). This forces you to think about what matters and what doesn't, which leads to cleaner, more focused processing logic.

---

## Why this is documented as a pattern, not a product

Every drop zone is different. The processing logic, the file types, the Output format, the state schema, the skip conditions — all of it depends on what you're actually building. A generic product would either be too rigid (forcing you to work around its structure) or too abstract (giving you nothing concrete to build on).

A documented pattern gives you the reasoning behind the structure without prescribing the implementation. You read the design notes, you understand why the pieces are arranged the way they are, and you adapt them to your specific task. The SKILL-TEMPLATE.md gives you a starting structure; the design notes tell you why it's structured that way.
