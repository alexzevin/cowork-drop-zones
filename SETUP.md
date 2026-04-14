# Setup Guide

This guide walks through setting up a drop zone from scratch.

---

## Prerequisites

- Claude Cowork desktop app, installed and running
- A folder on your machine that Cowork can access (you'll connect it during setup)
- A clear idea of what your job should do — write this down before you start configuring anything

---

## Folder structure

Create this structure anywhere on your machine:

```
my-drop-zone/
├── Inbox/
├── Output/
├── SKILL.md
└── state.json
```

- **Inbox/** — files you drop here are picked up by the job
- **Output/** — processed results are written here by the job
- **SKILL.md** — instructions Claude follows on every run (you write this)
- **state.json** — tracks processing state across runs (starts as `{}`)

The folder names `Inbox` and `Output` are a convention, not a requirement. You can name them anything as long as SKILL.md references the same names consistently.

---

## Writing SKILL.md

SKILL.md is the most important file in the system. It tells Claude exactly what to do on each scheduled run. A well-written SKILL.md is:

- **Specific.** "Summarize each PDF in Inbox" is better than "process files."
- **Sequential.** List steps in the order Claude should follow them. Don't leave ordering implicit.
- **Defensive.** Specify what Claude should do if a file is malformed, empty, or unexpected. "Skip and log" is usually the right answer.
- **Bounded.** Tell Claude what it should NOT do. Explicitly prohibiting actions is as important as specifying the ones you want.

See `SKILL-TEMPLATE.md` for a starting structure. The `[CUSTOMIZE THIS]` markers indicate the sections you must adapt for your specific task.

---

## Connecting Cowork

1. Open Cowork and start a new session
2. Click the folder icon to select a workspace folder — select your `my-drop-zone/` folder
3. Ask Claude to set up a scheduled task, referencing your SKILL.md
4. Choose the schedule interval (hourly, daily, or a custom cron expression)
5. Claude will confirm the task is registered

Once connected, Cowork can read and write files in your folder. The scheduled job runs automatically at the interval you set.

After registering the scheduled task, click "Run Now" once in the Cowork sidebar. This pre-approves all the tools your SKILL.md uses (file access, Slack notifications, browser automation, etc.) before the job runs unattended. Future automated runs will reuse those approvals without prompting.

---

## Initializing state.json

Start with an empty JSON object:

```json
{}
```

SKILL.md defines what keys the job writes to state.json and what they mean. A common pattern is a `processed` list tracking filenames that have already been handled:

```json
{
  "processed": []
}
```

Initialize it to whatever empty state makes sense for your SKILL.md.

---

## Notification setup (optional)

If your drop zone will send notifications to Slack or another chat system, decide on the target channel before writing SKILL.md. You'll need the channel ID and any required authentication (usually a Cowork connector that's already set up). Make note of the channel ID; you'll reference it in your SKILL.md's notification code block using a `[CUSTOMIZE THIS]` marker so it's easy to adjust later. Notifications are optional, but if you decide to include them, this setup step prevents you from having to debug the notification code during testing.

---

## Testing before scheduling

Before registering the scheduled task, run the job manually once:

1. Drop one test file into Inbox/
2. In a Cowork session with your folder connected, ask Claude to "run the job as described in SKILL.md"
3. Check that Output/ has what you expect
4. Check that state.json was updated correctly

Only register the scheduled task after a successful manual test run. It's much easier to debug with the session open than to diagnose failures from log files.

---

## Customization checklist

- [ ] SKILL.md describes exactly what to do with each file type in Inbox
- [ ] SKILL.md specifies what to write to Output and in what format
- [ ] SKILL.md specifies what to write to state.json after each run
- [ ] SKILL.md includes explicit skip/abort conditions for bad inputs
- [ ] state.json is initialized
- [ ] Manual test run completed successfully
- [ ] Scheduled task registered in Cowork

---

## Troubleshooting

**Job ran but Output is empty.** Check state.json — if the file was already added to the processed list from a failed earlier attempt, the job skipped it. Clear the state entry for that file and re-run.

**Job didn't run at all.** Verify the scheduled task is registered in Cowork. If the session was closed or the app restarted, the task may need to be re-registered.

**Output file is malformed.** The job ran but produced unexpected output. Open a Cowork session, drop the same input file in Inbox, clear its state entry, and run manually with the session open so you can see what happened.

**Job ran on a file it shouldn't have.** Your SKILL.md probably needs a more specific file-type filter. Add a step that checks file extension or name pattern before processing.
