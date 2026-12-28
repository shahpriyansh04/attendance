# Attendance

Students who miss lectures for a college event can request attendance by picking those lectures on their own timetable, instead of writing each one out.

**[Demo](https://attendance-mu-gold.vercel.app)**

## How it works

1. Enter your name, SAP ID, roll number and the reason.
2. Choose your division to load its timetable.
3. Select the lectures you missed on the calendar.
4. Submit. Each lecture is saved with its date, time, subject and faculty member.

## Built with

Next.js, TypeScript, Convex, React Big Calendar and Tailwind CSS.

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
