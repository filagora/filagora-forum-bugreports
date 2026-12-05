---
title: Report bugs from your own pages
weight: 10
description: Let moderators open a bug report on a thread, change its status and assignee, and show each thread's reports on your own pages.
doc_type: how-to
---

You end up with a bug report button on your thread pages that opens a report, a form that moves it through its statuses, and a list of a thread's reports.

## Before you start

- `filagora/filagora-forums` installed and working, with its thread pages.
- `filagora/filagora-forum-bugreports` installed, with its migrations run or `php artisan filagora:adopt` run.
- Moderators who may moderate the forums. Only they can use bug reports.

## Steps

1. Check the person may use bug reports before you show anything. The package's policy allows exactly the people who can moderate the forums, and the package itself does not check it when you call it:

   ```php
   use Filagora\ForumBugReports\Models\BugReport;

   abort_unless($request->user()->can('create', BugReport::class), 403);
   ```

2. Open a report from your controller. The reporter starts following the thread so changes reach them:

   ```php
   use Filagora\ForumBugReports\Services\BugReports;

   $report = app(BugReports::class)->report($request->user(), $thread, $request->input('description'));
   ```

   `report()` returns `null` when an identical report from the same person arrived in the last 15 seconds, which is a double click and not a second report. A thread can still collect several reports over time. The description is optional.

3. Change a report. Give the status, the assignee's id (or `null`) and a note. An empty note keeps the one already there:

   ```php
   use Filagora\ForumBugReports\Enums\BugReportStatus;

   abort_unless($request->user()->can('update', $bugReport), 403);

   app(BugReports::class)->update(
       $bugReport,
       BugReportStatus::from($request->input('status')),
       $request->integer('assigned_to_id') ?: null,
       $request->input('note'),
   );
   ```

   The statuses are `reported`, `confirmed`, `completed`, `feature_request` and `wont_fix`. The last three close a report out. Closing sets `completed_at`, and moving a report back to an open status clears it. `BugReportStatus::label()` gives a translated name for a select.

4. Show a thread's reports, newest first, with the reporter and assignee loaded:

   ```php
   $reports = app(BugReports::class)->forThread($thread);
   ```

   On a forum's thread list, `latestStatusByThread($threadIds)` returns the newest report's status for each thread, keyed by thread id. Threads without a report are left out.

5. Link the staff screen to your pages. Set `thread_route` in `config/filagora-forum-bugreports.php` to your thread page's route name (`threads.show` by default), so the dashboard links to it. With no such route there is no link. Add the screen to your Filament panel:

   ```php
   ->plugins([FilagoraForumBugReportsPlugin::make()])
   ```

   The screen needs the full `filagora.forums.moderate` ability. Someone with only the front-end moderation ability can work reports from your pages but does not see it.

## Check it worked

As a moderator, open a report on a thread. It appears in `forThread()` with status `reported`, and in the dashboard's bug reports list. Update it to `completed`: it now has a completion time.

## Related

- [Hide resolved threads and tell people about changes](/docs/packages/forum-bugreports/hide-resolved-threads-and-notify/)
- [Forum bug reports package reference](/docs/packages/forum-bugreports/)
