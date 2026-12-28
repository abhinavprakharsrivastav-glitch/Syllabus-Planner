# Syllabus Planner

A study planner for semester exams. Add your topics and exam dates, and get a daily plan across six subjects: DSTL, DE, COA, DS, UHV and Python.

## Features

Work on any host:

- Subject tabs and an exam dashboard
- Combined daily plan based on every exam date, with a daily task limit
- Editable timetable
- Progress, study streak and a 25-minute focus timer
- Backup and restore

Need AI (currently work only when the app runs inside Claude):

- Reading a syllabus from a photo or PDF
- Quizzes, mock tests and answer checking
- Past paper (PYQ) analysis
- Topic explanations, revision sheets and coding practice

## Tech

HTML, CSS and JavaScript in a single file, with [PDF.js](https://mozilla.github.io/pdf.js/) for PDFs. Data is saved in the browser's local storage. There is no build step.

## Run it

Download `index.html` and open it in a browser. To deploy, import this repository into Vercel with the framework preset set to **Other**.

## How to use

1. Pick a subject.
2. Set the exam date and paste your syllabus, one topic per line.
3. Follow the combined plan and tick off tasks.
4. Save a backup now and then, because clearing browser data erases your progress.

## Planned

- A serverless function in `api/` so the AI features work when deployed

## Author

Abhinav Prakhar Srivastava
