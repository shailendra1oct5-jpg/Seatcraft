# SeatCraft – Stage 3 Working Prototype

## Run
Open `index.html` in Chrome, Edge, Firefox or another modern browser. No server or installation is required.

## End-to-end journey
1. Students: add, search and remove students (unique roll number validation).
2. Classrooms: add/delete rooms and click seats to block/unblock them.
3. Seating planner: enter an exam name and generate a plan after capacity validation.
4. Seating results: review room/row/seat allocations, export CSV or print.
5. Find a student: search by roll number and view their assigned seat.

## Features
Responsive interface, sample data, local browser storage, roster management, room capacity management, blocked seats, automatic seat allocation, accessible-request prioritization, a simple same-subject adjacency avoidance heuristic, room maps, roll-number lookup, CSV export and print support.

## Limitations
This is a client-side low-fidelity prototype. Data is stored only in the current browser. It has no login, shared database, multi-user support, Excel import, audit log or institutional policy engine. The allocation heuristic is a demonstration and must be reviewed before real examination use. Accessible requests are prioritized but actual accessibility requirements and room layouts must be configured and verified by the institution.

## Create the HTTPS submission link
The portal requires a hosted URL. Upload `index.html` and this README to a GitHub repository and enable GitHub Pages (Settings → Pages → deploy from main/root), or publish the folder with Netlify Drop. Submit the HTTPS URL produced by that service. Test it in an incognito window before submission; do not submit a fabricated link.
