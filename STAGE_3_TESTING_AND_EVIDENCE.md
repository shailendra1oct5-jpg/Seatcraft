# Stage 3 – Testing and Evidence

Run `index.html` and capture your own screenshots after testing.

| Test | Steps | Expected result |
|---|---|---|
| App launch | Open index.html | Dashboard and navigation load |
| Add student | Students → enter roll/name → Add | Student appears in roster |
| Duplicate roll | Add an existing roll number | Duplicate rejected |
| Add room | Classrooms → enter name, rows, columns | Room card and seat layout appear |
| Block seat | Click a seat in room layout | Seat changes to blocked |
| Capacity validation | Block enough seats to make capacity too small | Plan generation warns |
| Generate plan | Planner → Generate seating plan | Allocation list and room maps appear |
| Lookup | Find a valid roll number | Assigned room, row and seat appear |
| CSV export | Results → Export CSV | CSV file downloads |
| Print | Results → Print | Print dialog opens |

## Suggested evidence screenshots
1. Dashboard with counts.
2. Student roster and add-student form.
3. Classroom layout showing a blocked seat.
4. Generated seating results.
5. Successful student lookup.
6. Optional screen recording showing the full workflow.

## What works so far
A user can manage sample students and rooms, generate an allocation, locate a student's seat, export allocations and print results.

## Still left for a production build
Authentication, server/database, multi-user access, Excel import, institutional allocation rules, audit logs, formal accessibility configuration and stronger optimization/testing.
