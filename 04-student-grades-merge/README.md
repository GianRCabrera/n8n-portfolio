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

## Module 2 additions
After the merge, the data splits into two branches:

```
Merge by Student ID → Clean report ─┬→ Expression practice
                                    └→ Class summary
```

| Node | Type | What it does | Output |
|---|---|---|---|
| Clean report | Edit Fields | Keeps only Student, Section, Grade, Remarks, Honors. Grade is formatted as "2.00" with `.toFixed(2)`. Remarks is Passed if the grade is 3.00 or lower. Honors is Dean's Lister if 1.50 or lower. | 4 items |
| Expression practice | Edit Fields | Text and date functions: uppercase, first name, initials, school email, report date, ready-to-send message | 4 items |
| Class summary | Code (JavaScript) | Average grade, top and lowest student, passed/failed count | 1 item |

### Edge cases tested
- Changed a grade to 5.00 → Remarks became **Failed**, then restored it.
- Email used `.replace(' ', '.')`, which only replaces the first space ("Maria Clara Cruz" → `maria.clara cruz@...`).
  Fixed with `.replaceAll(' ', '.')`.

### Class summary result
| totalStudents | averageGrade | topStudent | lowestStudent | passed | failed |
|---|---|---|---|---|---|
| 4 | 1.88 | Ana Reyes (1.25) | Dan Lim (2.75) | 4 | 0 |

## Files
- `Student Grades Merge.json`: import it into n8n and connect your own Google Sheets credential.
