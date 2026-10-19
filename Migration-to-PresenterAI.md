# Migrating from Soapbox to PresenterAI

Soapbox is deprecated as of SOLA v7.5.2. This page is where the timeline lives,
and it is the page every deprecation notice in the product links to. If a date
or a version changes, it changes here first.

**Nothing in v7.5.2 changes what Soapbox does, and nothing in v7.5.2 deletes
anything.** If you do nothing at all, your courses keep working.

**Update 2026-10-19: the import exists.** PresenterAI 0.5.0 can import Soapbox
assignments, topics, attempts and scores, and SOLA 7.12.1 makes its nightly
cleanup leave the imported recordings alone. Read the
[runbook](https://github.com/saylordotorg/moodle-mod_presenterai/blob/main/docs/MIGRATION-RUNBOOK.md)
before you run it. It has been run on the development site only.

## What is happening, in one paragraph

Soapbox is a feature inside SOLA, which is a chat assistant. A presentation
activity does not really belong inside a chat assistant: it cannot appear in the
activity chooser, it cannot be graded like an activity, and every site that
wants presentations has to install a whole learning assistant to get one. So it
is moving out, into **PresenterAI**, a separate Moodle activity plugin that does
the same job and adds two things Soapbox never had: a choice of where recordings
are stored, and a choice of which AI provider does the scoring.

## Timeline

| Stage | Release | What changes |
|---|---|---|
| Deprecated | **v7.5.2** | Notices appear for administrators and teaching staff. Everything keeps working. Development stops. |
| PresenterAI released | **0.4.0** (October 2026, beta) | A separate plugin you install alongside SOLA. New work goes there. |
| Import available | **PresenterAI 0.5.0** with **SOLA 7.12.1** (19 October 2026) | PresenterAI can take over existing Soapbox attempts, transcripts and scores, course by course. Recordings kept in S3 are not copied: the new activity points at the same objects. |
| Code removed | **v8.0.0** | The Soapbox pages, settings and tasks are gone from SOLA. |
| Tables dropped | **later than v8.0.0** | The database tables, and the learner records in them, are removed. A separate, announced step. |

Two things about that table are deliberate.

**Code removal and data removal are different events.** Soapbox writes no
gradebook entry. That means a learner's transcript, score and written feedback
exist in three plugin tables and nowhere else in Moodle, with no grade history
sitting behind them. Removing the code destroys nothing. Dropping the tables
destroys the only copy. So they are separated, and the second one is announced on
its own.

**Removal is gated on facts, not on a date.** v8.0.0 will not remove Soapbox
until PresenterAI can import existing recordings and scores. As of 19 October
2026 it can, and it has been proved on the development site only. The removal
still waits for that to be true on the sites that matter. A date we have to walk
back is worse than a date we never gave.

## What you should do, and when

**Now, in v7.5.2**

- Stop building new courses on Soapbox. Existing ones are fine.
- Nothing else. There is no migration to run and no setting to change.

**Now, with PresenterAI 0.5.0 and SOLA 7.12.1**

- Install PresenterAI alongside SOLA. The two can coexist; PresenterAI is a
  separate plugin with its own tables and its own settings.
- Use it for new presentation work.
- To bring an existing course across, run the importer one course at a time. It
  is a command line tool that does a dry run first, can be run again safely,
  verifies its own work and can be undone. It needs PresenterAI set to the same
  S3 bucket, region and prefix as Soapbox, because it moves no recordings. It
  never writes to SOLA's tables.
- Switch Soapbox off for the course before the real run. Soapbox keeps accepting
  recordings, and the importer does not look again at an assignment it has
  already verified.
- Verify a course, and look at three learners' pages by eye, before you move the
  next one. The runbook says what to look at.
- After the import, the recordings belong to PresenterAI. Deleting the new
  activity deletes them. Roll the import back first if Soapbox must keep a
  working video.

**Before the tables are dropped**

- This will be announced separately and will not be a surprise. By then the
  import will have been available for at least one release.

## Do learners need to be told?

**Not in v7.5.2.** Nothing changes for them, nothing is deleted, and their
feedback pages work exactly as before. Telling a student in the middle of a
self-paced course that their work sits in a feature being retired produces worry
and gives them nothing to do about it.

That changes when you move a course, or when the tables are scheduled to be
dropped. Suggested wording for that point:

> Your recorded presentations and the feedback on them are moving to a new
> activity. Your scores and written feedback move with them. Recordings older
> than the retention window were already deleted on the usual schedule and are
> not affected by the move. You do not need to do anything.

## Getting the data out without waiting

You do not have to wait for the import to get a copy.

- **A learner** can download their own recording from the presentation page, for
  as long as it is within the retention window. The exact deletion date is shown
  against every attempt.
- **An administrator** can export any user's Soapbox records through
  *Site administration > Users > Privacy and policies > Data requests*. That
  export includes transcripts, scores, written feedback and the attempt
  metadata, and it works for attempts whose video has already been deleted.

## What PresenterAI adds

- It appears in the **activity chooser**, like any other activity.
- **Storage**: an S3-compatible bucket, or Moodle's own file storage. Sites
  without object storage can run it.
- **Auto-deletion is optional.** Soapbox deletes recordings on a fixed clock.
  PresenterAI lets you choose a retention period or keep recordings until
  someone removes them, which is what a site keeping presentations as assessment
  evidence needs.
- **AI**: Moodle core's AI subsystem, or Claude, OpenAI or Gemini configured
  directly.

## Questions this page does not answer yet

- When the import has been run on the production sites. It has been run on the development site only.
- Whether the import handles course backups taken before the move.
- What happens to a course that is restored from a backup after Soapbox is
  removed from SOLA.

These are open, and they are listed rather than guessed at. This page is updated
as they are answered.
