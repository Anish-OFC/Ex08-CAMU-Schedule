# Ex 08 – Responsive Web Design using Bootstrap

## Date

08-12-2026

## AIM

To create a simplified CAMU Schedule webpage using Bootstrap. The page presents a student's weekly class timetable in a structured, responsive table.

## DESIGN STEPS

1. Create an HTML page with a responsive viewport.
2. Add the Bootstrap 5.3.9 CSS and JavaScript CDN links.
3. Build a responsive navigation bar with the title **CAMU Schedule**.
4. Add a heading, student name, and course information.
5. Create a weekly schedule table with time slots, weekdays, classes, and breaks.
6. Use Bootstrap table classes: `table`, `table-bordered`, `table-striped`, `table-hover`, and `table-responsive`.
7. Use Bootstrap layout and utility classes only; do not add custom CSS.
8. Add a footer containing the student's name.
9. Run the page locally and capture full-page and timetable output screenshots.

## PROGRAM

The complete program is [index.html](index.html). It contains the responsive page markup and Bootstrap CDN references. The table data is sample content and should be changed to match the student's real CAMU timetable before submission.

### How to run

From this folder, run:

```bash
python -m http.server 8000
```

Open <http://127.0.0.1:8000/> in a browser. The page needs an internet connection to load Bootstrap from the CDN.

## OUTPUT

### Full page output

![CAMU Schedule desktop output](screenshots/output-desktop.png)

### Timetable output

![CAMU Schedule timetable close-up](screenshots/output-schedule.png)

## RESULT

The responsive CAMU Schedule webpage was created successfully using Bootstrap classes, with a timetable that adapts to desktop and mobile screens.
