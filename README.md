# Attendance

Students who miss lectures for a college event can request attendance by picking those lectures on their own timetable, instead of writing each one out.

**[Demo](https://attendance-mu-gold.vercel.app)**

![Two missed lectures selected on the calendar](docs/screenshots/timetable.webp)

## The problem

To get attendance for an event, a student lists every missed lecture with its date, time, subject and teacher. That is slow to write and easy to get wrong. The timetable already holds all of it except which lectures were missed, so that is the only thing the student has to say.

## What was built

```mermaid
flowchart LR
  D[Choose division] --> C[Timetable on a calendar]
  C --> S[Click missed lectures]
  S --> R[(One record per lecture)]
```

1. Enter your name, SAP ID, roll number and the reason.
2. Choose your division to load its timetable.
3. Click the lectures you missed. They turn green, and a second click removes them.
4. Submit. Each lecture is saved with its date, time, subject and teacher.

The timetable files describe one week. The app repeats that week across the year, so every lecture on the calendar has a real date.

## Tech stack and why

| Technology | What it does here | Why it fits |
|---|---|---|
| **Next.js, TypeScript** | The form and calendar | One page, simple to host |
| **Convex** | Stores the requests | A small app needs one table and a few functions, not a separate server |
| **React Big Calendar** | Shows the week | Students recognise their timetable, and each lecture can be clicked |
| **Timetables as JavaScript files** | One for each division | They change once a term, so editing a file is less work than building an admin page |
| **Tailwind CSS** | Styling | Quick to build one screen |

## Decisions worth explaining

- **One record per lecture.** Staff check attendance by subject and teacher, so separate records are easier to filter than one long list.
- **Dates are calculated in the browser.** Repeating the week needs no server, and the result is kept until the division changes.
- **Selecting instead of typing.** Subject, time and teacher come from the timetable, so they can't be misspelled.

## Limits

- There is no sign-in, so a student could submit another student's details.
- Holidays aren't known, so lectures appear on them too.
- There is no screen for staff. Requests are read in the Convex dashboard.

## Run it locally

```sh
npm install
npx convex dev
```

Convex asks you to create a project of your own. In a second terminal:

```sh
npm run dev
```

Open http://localhost:3000.

## Use your own timetable

The timetables are in [`TimetableI1.js`](TimetableI1.js), [`TimetableI2.js`](TimetableI2.js) and [`TimetableI3.js`](TimetableI3.js), one for each division. Faculty names are in [`src/app/page.tsx`](src/app/page.tsx).
