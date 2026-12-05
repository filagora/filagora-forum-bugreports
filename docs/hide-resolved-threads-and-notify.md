---
title: Hide resolved threads and tell people about changes
weight: 20
description: Let moderators hide threads whose bug reports are all closed, and send your own message when a report is opened or changed.
doc_type: how-to
---

You end up with a moderator's switch that hides closed-out bug threads from a forum's thread list, and a listener that tells people when a report changes.

## Before you start

- [Bug reports opened from your own pages](/docs/packages/forum-bugreports/report-bugs-from-your-own-pages/).
- A forum thread list you control.

## Steps

1. Offer the switch only to moderators, and keep their choice in the session. `ResolvedBugThreadVisibility` does the checks:

   ```php
   use Filagora\ForumBugReports\Services\ResolvedBugThreadVisibility;

   $visibility = app(ResolvedBugThreadVisibility::class);

   if ($visibility->availableFor($request->user())) {
       $visibility->setHidden($request, $request->boolean('hide_resolved'));
   }
   ```

   The choice is off by default. `hiddenFor($request, $user)` is `false` for anyone who is not a moderator, whatever the session holds.

2. Apply it to the thread list query. `hideResolved()` keeps threads with no bug reports at all, and threads with at least one report that is still open:

   ```php
   use Filagora\ForumBugReports\Services\BugReports;

   $threads = Thread::query()->where('forum_id', $forum->id);

   if ($visibility->hiddenFor($request, $request->user())) {
       app(BugReports::class)->hideResolved($threads);
   }
   ```

3. Tell people when a report changes. The package sends no mail, so listen for `BugReportChanged`. It fires when a report is opened or changed, from your pages or from the staff screen, and carries one translated line for each change:

   ```php
   use Filagora\ForumBugReports\Events\BugReportChanged;
   use Illuminate\Support\Facades\Event;

   Event::listen(function (BugReportChanged $event) {
       $report = $event->bugReport;

       // $event->changes is a list of lines such as "Status changed from Reported to Confirmed."
       // $event->actorId is whoever made the change, or null when no one was signed in
       // Use it to notify the thread's followers, the assignee or the reporter.
   });
   ```

   A report that changes in several ways at once, such as status and assignee in one save, is still one event.

## Check it worked

Close every report on a thread and turn the switch on: the thread leaves the list. Reopen one report and the thread comes back. Update a report and your listener runs once with the lines that describe the change.

## Related

- [Report bugs from your own pages](/docs/packages/forum-bugreports/report-bugs-from-your-own-pages/)
- [Forum bug reports package reference](/docs/packages/forum-bugreports/)
