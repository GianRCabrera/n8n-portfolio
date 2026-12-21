## Module 2 additions
After the merge, the data splits into two branches:

Merge by Student ID → Clean report → Expression practice
                                   → Class summary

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
