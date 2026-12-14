# Student Absence Manager

An app for looking up and managing student absences, with an Arabic lookup page.

## Why

Gives students and staff a quick way to check absence hours.

## Features

- Search for a student's total absence hours
- Express and MongoDB API (`GET`/`POST /api/items`)
- `v2/`: React version with login and admin, teacher and student dashboards

## How it works

1. The lookup page fetches records from the API.
2. The user searches for a student and sees total absence hours.
3. Records are stored in MongoDB.

<!-- ## Screenshots
Add images to docs/screenshots/ and remove this comment.
![Main screen](docs/screenshots/main.png)
-->

## Tech stack

JavaScript · Express · MongoDB · React

## Project structure

```text
api/        Express server
frontend/   lookup page
v2/         React version
```

## Getting started

```bash
git clone https://github.com/BMHDI/BadrProject.git
cd BadrProject
npm install
# create .env with MONGO_URI
npm start
```

To run the React version:

```bash
cd v2/react_student_absence_manager
npm install
npm start
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `MONGO_URI` | MongoDB connection string |
