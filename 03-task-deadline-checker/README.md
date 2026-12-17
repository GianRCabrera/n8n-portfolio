# Task Deadline Checker

Reads a task list from Google Sheets every morning and emails two digests: overdue tasks and upcoming tasks.

## How it works
1. **Schedule Trigger**: runs daily at 7:30 AM (Asia/Manila). A Manual Trigger is kept for testing.
2. **Google Sheets**: reads every task (Task, Due Date, Status).
3. **Filter**: removes tasks marked Done before branching, so they don't appear in any email.
4. **If**: splits the remaining tasks into overdue (due before today) and upcoming.
5. **Aggregate**: combines each group into one item, so each group becomes one email instead of one email per task.
6. **Gmail**: sends a digest per group. The subject shows the count, and the body is a bullet list built with JavaScript (`.map().join()`).

## Edge cases tested
- Tasks marked **Done** (any capitalization) are excluded from both emails.
- If no tasks are overdue, that email isn't sent.

## Bug found and fixed
The first version checked "not Done" inside the If node. Done tasks failed the condition and fell into the false branch, so they showed up in the upcoming email. Fix: filter out Done tasks **before** the If node.

## Skills used
Reading from Sheets · Multiple items · Filter · If with date comparison · Case-insensitive matching · Aggregate · JavaScript in expressions · Two triggers in one workflow

## Files
- `Task Deadline Checker.json`: import into n8n with ⋯ → Import JSON
