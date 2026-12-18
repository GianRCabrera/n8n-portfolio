# 04 – Student Grades Merge

Combines two Google Sheets, Students and Grades, into one list by matching
Student ID. It works like a SQL join.

## How it works
Manual test → Read students + Read grades (run in parallel) → Merge by Student ID

## Output types tested
| Output Type | Items | Works like |
|---|---|---|
| Keep Matches | 4 | Inner join: only students who have a grade |
| Enrich Input 1 | 5 | Left join: all students, grade if found |
| Keep Everything | 6 | Full join: all students and all grades |
| Keep Non-Matches | 2 | Mismatches only: a student with no grade, a grade with no student |

## What I learned
- Two parallel branches feed the Merge node's Input 1 and Input 2.
- If Merge returns nothing, first check that both inputs are connected and have data.
- Keep Non-Matches is useful for finding data problems, like missing grades or unknown IDs.
- Both sheets had a `row_number` field, so one overwrote the other in merged items.
  With real data, remove or rename duplicate fields before merging.

## Files
- `Student Grades Merge.json`: import it into n8n and connect your own Google Sheets credential.
