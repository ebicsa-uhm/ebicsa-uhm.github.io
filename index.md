# Even Better ICS Advising (EBICSA)
[![ci](https://github.com/ebicsa-uhm/ebicsa/actions/workflows/ci.yml/badge.svg)](https://github.com/ebicsa-uhm/ebicsa/actions/workflows/ci.yml)

## Table of contents

* [Overview](#overview)
* [Deployment](#deployment)
* [User Guide](#user-guide)
* [Developer Guide](#developer-guide)
* [Development History](#development-history)
* [Team](#team)

## Overview

Even Better ICS Advising (EBICSA) is an AI-powered advising assistant for Information and Computer Sciences (ICS) students at the University of Hawaiʻi at Mānoa.

Tools like STAR can tell a student which courses come next, but turning that list into a semester schedule that works for them is still left to the student. EBICSA is built to simplify this taxing process. Students can ask questions about ICS courses and degree requirements, and the system generates possible schedules for spring/summer/fall semester based on how they actually want to take classes.

When complete, EBICSA will provide:

* A chat assistant that answers questions about ICS courses, prerequisites, and degree requirements.
* A schedule builder that generates possible course combinations based on a student's credit target, preference for in-person or online classes, and available free times.
* A course and requirement browser for exploring ICS courses and any gen-eds.
* Student accounts, so students can save and compare schedules.

EBICSA uses the following technologies:

* [Next.js](https://nextjs.org/) and [React](https://react.dev/) for the web application.
* [PostgreSQL](https://www.postgresql.org/) and [Prisma](https://www.prisma.io/) for the database.
* [Vercel](https://vercel.com/) for deployment.
* A large language model API ([Gemini](https://ai.google.dev/)) to power the chat assistant.

## Deployment

The deployed application is available on [Vercel](https://ebicsa.vercel.app/).

## User Guide

This guide walks through EBICSA the way a new student would use it, from the first visit to a saved schedule. Each step shows a screenshot from the [deployed app](https://ebicsa.vercel.app/).

### Step 1: Visit EBICSA

The home page explains what EBICSA does. Open the **Login** menu at the top right to sign up or sign in.

![Landing page](images/landing.png)
![Landing page, lower section](images/landing2.png)

### Step 2: Create an account or sign in

New students register with an email and password. Returning students sign in.

![Sign up page](images/signup.png)
![Sign in page](images/signin.png)

### Step 3: Set up your profile

Right after signing up, EBICSA asks for your name, your major (degree pathway), and your expected graduation term.

![Onboarding page](images/onboarding.png)

### Step 4: Add the courses you've completed

Click your email at the top right, then **Profile**. Tick the ICS courses you've finished; they're grouped by level. For courses outside ICS, like MATH 241, type the code and click **Add**. Changes save right away, and the chat assistant uses this list to answer questions about you.

You can also update your name, major, and graduation term here.

![Profile page](images/profile.png)
![Completed courses checklist](images/profile-courses.png)

### Step 5: Ask the chat assistant

Click the round chat button at the bottom right of any page. Ask questions in plain language, like *"Can I take ICS 311?"* or *"When does ICS 314 meet?"*

- Answers come from EBICSA's course data and your completed courses, not guesses.
- Courses in an answer show up as **cards** with credits and prerequisites. A **✓ Taken** badge marks courses you've completed.
- Click a **suggestion** under an answer to ask it next.
- Click the expand icon for a larger view.

The chat is for signed-in students and allows up to 10 messages per minute. Always confirm degree decisions with an ICS advisor.

![Chat assistant, mini view](images/chatwidget.png)
![Chat assistant, expanded view](images/chatwidget2.png)

### Step 6: Browse courses

Click **Courses** in the navbar (or **Browse Courses** on the home page). Search by course number or title (e.g. `ICS 311, 314`), and filter by degree pathway or section status. Switch between block and table view, and open **Details** for sections, times, and locations.

![Course browser](images/course-browser-page.png)
![Course details](images/course-browser-details.png)

### Step 7: Build a schedule

Open **Schedule Builder**. Set your **target credits**, **class format** (in person, online, hybrid, or any), **available days**, and **time window**, then click **Apply preferences**. EBICSA generates schedules that fit. Pick one, name it, and click **Confirm Save**.

![Schedule builder](images/schedule.png)
![Saving a schedule](images/schedule-saved.png)

### Step 8: Compare and manage your schedules

Open **My Schedules** to see every schedule you've saved. Rename, bookmark, reorder, or delete them, and use **Compare schedules** to see options side by side.

![My Schedules page](images/my-schedules-page.png)

### Change your password

From your Profile, click **Change password**.

![Change password page](images/change-password.png)


## Developer Guide

This section provides information for developers who want to run EBICSA on their own computer or use this code base as a starting point for their own work.

### Installation

First, install [Node.js](https://nodejs.org/) (version 20.9 or later) and [PostgreSQL](https://www.postgresql.org/download/).

Second, download a copy of the code from the [EBICSA GitHub repository](https://github.com/ebicsa-uhm/ebicsa). You can clone it, fork it, or download the sources as a zip file. If you clone it:

```
$ git clone https://github.com/ebicsa-uhm/ebicsa.git
$ cd ebicsa
```

Third, install the libraries with:

```
$ npm install
```

Fourth, create a PostgreSQL database for EBICSA. From the command line:

```
$ createdb ebicsa
```

(You can also create it in pgAdmin. Just name it `ebicsa`.)

Fifth, copy `sample.env` to a new file called `.env` and fill in the values:

* `DATABASE_URL`: replace `YOUR_PASSWORD` with your PostgreSQL password.
* `AUTH_SECRET`: replace `placeholder` with any long random string. This is used to sign login sessions.
* `GEMINI_API_KEY`: a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey). The rest of the app works without it, but the chat assistant won't be able to answer.

Never commit your `.env` file. It is already listed in `.gitignore`.

Sixth, set up the database tables and fill them with starting data:

```
$ npx prisma migrate dev
$ npx prisma generate
$ npm run seed
```

Seventh, run the system with:

```
$ npm run dev
```

If all goes well, the application will appear at [http://localhost:3000](http://localhost:3000). You can sign in with `john@foo.com` (a regular user) or `admin@foo.com` (an admin). Both use the password `changeme`.

### Application Design

EBICSA is based on the [nextjs-application-template](https://github.com/ics-software-engineering/nextjs-application-template). It uses [Next.js](https://nextjs.org/) with the App Router, [React Bootstrap](https://react-bootstrap.github.io/) for the user interface, [Auth.js](https://authjs.dev/) for sign in and sign up, and [Prisma](https://www.prisma.io/) to talk to PostgreSQL.

The main folders are:

* `src/app/` holds one folder for each page: `courses`, `schedule-builder`, `my-schedules`, `onboarding`, and the sign in/sign up pages in `auth`. Each page keeps its styles next to it in a `.module.css` file. `src/app/api/chat/` holds the chat assistant's API route.
* `src/components/` holds pieces used on many pages, like the navbar, footer, and chat widget.
* `src/lib/db/` holds all code that reads from or writes to the database, with one file per feature (`courses.ts`, `schedules.ts`, `profile.ts`, `completed-courses.ts`). Functions that work with "my" data always get the user from the login session, never from a parameter, so one user can never read or change another user's rows.
* `src/data/icsCourses.ts` holds the ICS course catalog and degree pathways for the current term (Spring 2027).
* `src/lib/schedule-builder.ts` holds the logic that turns a student's courses and preferences into possible schedules.

The chat assistant works like this: when a student asks a question, `/api/chat` looks up any courses mentioned in the question in the database, then sends that course information to Gemini along with the question. Gemini is told to answer using only that course information, so course facts come from our database and not from the model's memory. Gemini replies in JSON, which lets the chat widget show course cards and suggested follow-up questions.

### Data model

The EBICSA data model is defined in `prisma/schema.prisma`. It has these tables:

| Table | What it holds |
|---|---|
| User | Email, hashed password, role (USER or ADMIN), and profile info (name, major, expected graduation term) |
| Course | One row per course, like ICS 311: title, credits, description, prerequisites |
| Section | One row per section of a course, identified by its CRN, with instructor and whether it's in-person, hybrid, or online |
| Meeting | One row per meeting time of a section: days, start and end time, and location |
| SavedSchedule | A schedule a user saved: its name, planned term, whether it's bookmarked, and its sections |
| CompletedCourse | A course a user has already taken, with an optional grade and term |
| ChatUsage | One row per chat message a user sends, so chat usage can be limited per user |

A Course has many Sections, and a Section has many Meetings. A section like ICS 311-001 that meets in a classroom on Tuesday and also has an online part has two Meeting rows. That's why meetings get their own table instead of being stored as one text field.

The interesting design choice is how a SavedSchedule is linked to its sections.

Design choice #1: Give SavedSchedule a field that stores a list of CRNs. This works fine when you want to show one schedule and its classes. But what if you want to go the other way, and find every saved schedule that includes a certain section? Then you have to read through every saved schedule and search through each list of CRNs. That gets slow, and nothing stops a CRN in the list from pointing to a section that doesn't exist.

Design choice #2: Use a separate "join" table where each row holds one schedule id and one section id. Each row means "this schedule includes this section." Finding the sections in a schedule and finding the schedules that use a section are both simple lookups, and the database makes sure every id points to a real row.

EBICSA uses design choice #2. In `schema.prisma`, SavedSchedule has `sections Section[]` and Section has `schedules SavedSchedule[]`, and Prisma creates the join table for us.

CompletedCourse makes the opposite choice on purpose: it stores the course code as plain text (like "MATH 241") instead of linking to the Course table. This lets students record courses outside the ICS catalog, which we don't have rows for.

Some fields must be unique so they can be used to look rows up: `email` for User, `code` for Course, and `crn` for Section. A user also can't have the same CompletedCourse twice. These rules are in `schema.prisma` and enforced by the database.

If you change `schema.prisma`, create a migration with:

```
$ npx prisma migrate dev --name describe-your-change
```

and commit the new folder in `prisma/migrations/` along with your schema change.

### Initialization

The `config` directory holds settings files. The repository contains one file, `config/settings.development.json`, which defines the default accounts (`admin@foo.com` and `john@foo.com`).

Running `npm run seed` runs `src/seed.ts`, which creates those accounts and then loads every course, section, and meeting from `src/data/icsCourses.ts` into the database. The seed updates rows that already exist instead of creating duplicates, so it is safe to run again whenever the course data changes.

EBICSA can also export its course catalog to plain files, so the same data can be loaded into a different database (for example Oracle) without Prisma:

```
$ npx tsx src/export-catalog.ts
```

This writes `.json` files to `data/` and matching `.csv` files to `data/csv/`. Run it again whenever `src/data/icsCourses.ts` changes.

### Quality Assurance

#### ESLint

EBICSA includes an `eslint.config.mjs` file that defines the coding style for this application. You can run ESLint from the command line with:

```
$ npm run lint
```

ESLint should run without reporting any errors. Development is much easier with ESLint built into your editor (such as VS Code or IntelliJ), so problems show up as you type.

#### End to End Testing

EBICSA uses [Playwright](https://playwright.dev/) for automated end-to-end testing. The tests are in the `tests/` directory:

* `public-pages.spec.ts` checks that the pages anyone can visit (Landing, Sign In, Sign Up, and Courses) display.
* `signed-in-pages.spec.ts` signs in as `john@foo.com` and checks that Schedule Builder, My Schedules, and Change Password display.
* `onboarding.spec.ts` signs up a brand-new user, fills in the Onboarding form, and checks that the profile was saved. It uses a new user every run, because once a profile is complete the Onboarding page sends you back home.
* `schedule-builder.spec.ts` signs in as john, adds ICS 311, generates a schedule, saves it, and checks that it shows up in My Schedules.
* `john-pages.spec.ts` checks that john can sign in and open the Courses page from the navbar.
* `signed-in-pages.spec.ts` signs in as `john@foo.com` and checks that Schedule Builder, My Schedules, Change Password, and Sign Out display.

`tests/auth-utils.ts` provides a `getUserPage` helper that signs in as a user and saves the login, so later tests don't have to sign in again. Each test runs in three browsers (Chromium, Firefox, and WebKit), so the full run is 30 tests.

To run the tests in development mode, first start EBICSA in one terminal:

```
$ npm run dev
```

Then, in another terminal, run:

```
$ npm run playwright
```

To see one line per test, and to run only Chromium (faster while writing tests), use:

```
$ npx playwright test --project=chromium --reporter=list
```

If the tests finish successfully, you should see something like this:

```
Running 11 tests using 4 workers

  ✓   1 [chromium] › tests\public-pages.spec.ts:18:3 › Sign In page displays (6.2s)
  ✓   2 [chromium] › tests\john-pages.spec.ts:4:1 › can authenticate a specific user (13.4s)
  ✓   3 [chromium] › tests\onboarding.spec.ts:7:1 › new user can sign up and complete onboarding (16.0s)
  ✓   4 [chromium] › tests\public-pages.spec.ts:18:3 › Landing page displays (6.1s)
  ✓   5 [chromium] › tests\public-pages.spec.ts:18:3 › Sign Up page displays (5.6s)
  ✓   6 [chromium] › tests\public-pages.spec.ts:18:3 › Courses page displays (5.5s)
✓ Restored session for john@foo.com
  ✓   7 [chromium] › tests\schedule-builder.spec.ts:7:1 › signed-in user can build and save a schedule (12.8s)
  ✓   8 [chromium] › tests\signed-in-pages.spec.ts:16:3 › Schedule Builder page displays for a signed-in user (7.8s)
  ✓   9 [chromium] › tests\signed-in-pages.spec.ts:16:3 › My Schedules page displays for a signed-in user (7.5s)
  ✓  10 [chromium] › tests\signed-in-pages.spec.ts:16:3 › Change Password page displays for a signed-in user (7.0s)
✓ Restored session for john@foo.com
✓ Restored session for john@foo.com
✓ Restored session for john@foo.com
✓ Restored session for john@foo.com

  11 passed (27.9s)
```

If a test fails, you can see a report with screenshots of where it stopped:

```
$ npx playwright show-report
```

You can also run `npx playwright test --ui` to watch each test step by step in a browser window.

You can also run the tests without starting the app yourself. Make sure EBICSA is not running in any terminal, then build it and run the tests:

```
$ npm run build
$ npm run playwright
```

Playwright starts the app on its own with `npm run start`, runs the tests, and shuts the app down when they finish. This is the same way the tests run in continuous integration.

The tests that save data (a new user each onboarding run, and a new schedule for john each Schedule Builder run) leave those rows in your local database. That's expected. Re-run `npm run seed` or reset your database if you want a clean slate.

#### Continuous Integration

EBICSA uses [GitHub Actions](https://github.com/ebicsa-uhm/ebicsa/actions) for continuous integration. The workflow is in `.github/workflows/ci.yml`. Each time a commit is pushed to `main`, and on every pull request into `main`, GitHub starts a fresh PostgreSQL database, runs the migrations and the seed, runs ESLint, builds the application, and runs all the Playwright tests. The badge at the top of this page shows whether the latest run passed.

### From mockup to production

EBICSA is deployed on [Vercel](https://ebicsa.vercel.app/). When a pull request adds a new migration, run `npx prisma migrate deploy` against the production database so its tables match the code.

EBICSA is still a class project. A production version would also need:

* Removing or changing the default accounts, since their password (`changeme`) is public in this repository.
* Checking the profile form's required fields on the server, not just in the browser.
* Enforcing a limit on how many chat messages each user can send, using the ChatUsage table.
* A way to update the course data each semester. Right now it is a snapshot of one term in `src/data/icsCourses.ts`.

## Development History

The development process for EBICSA follows [Issue Driven Project Management](https://courses.ics.hawaii.edu/ics314f26/morea/project-management/reading-guidelines-idpm.html) practices. In a nutshell:

* Development consists of a sequence of Milestones.
* Each Milestone is specified as a set of tasks.
* Each task is described using a GitHub Issue and is assigned to a single developer to complete.
* The work for each task is done in a git branch named "issue-XX", where XX is the issue number.
* When a task is complete, its issue is closed and its branch is merged into main.
* The state of each task for a Milestone is managed using a GitHub Project Board.

### Milestone 1: Mockup development

The goal of Milestone 1 is to deploy the application with a landing page and mockups of the other pages in the system.

Milestone 1 is managed using the [EBICSA GitHub Project Board M1](https://github.com/orgs/ebicsa-uhm/projects/2).

### Milestone 2: Application Development, Database, and Testing

The goal of Milestone 2 is to build on the initial mockups by making EBICSA's core advising features work together. This milestone includes database integration, functionality between different parts of the application, and additional quality of life features.

Milestone 2 is managed using the [EBICSA GitHub Project Board M2](https://github.com/orgs/ebicsa-uhm/projects/4).

### Milestone 3: UI Improvements and Quality of Life

The goal of Milestone 3 is to polish EBICSA based on what we learned building Milestone 2. Most of the work focuses on making existing features easier and more consistent to use, rather than adding new pages. Planned improvements include:

* Fully scraping all gen-eds and electives to make the schedule builder's and EBICSA AI's capabilities more useful to real life applications. 
* A more consistent look and layout across pages, including better spacing, mobile responsiveness, and accessibility.
* Search that behaves the same everywhere, so that searches like "ics311" and "ICS 311" return the same results in the Course Browser and the Schedule Builder.
* A more consistent look and layout across pages, including better spacing, mobile responsiveness, and accessibility.
* A more modern and user-friendly profile page where students can view and edit their name, major, and expected graduation term after onboarding.
* Clearer feedback throughout the app, such as loading states, error messages, and confirmations when saving or deleting.
* Improvements to the chat assistant's answers and course suggestions.

Milestone 3 is managed using the [EBICSA GitHub Project Board M3](https://github.com/orgs/ebicsa-uhm/projects/9).

## Team

EBICSA is designed, implemented, and maintained by:

* [Chicco](https://github.com/chicco-m)
* [Rodemar](https://github.com/rodc808)
* [Rocky](https://github.com/rockymacasio)
* [Jonathan](https://github.com/chungjon-netz)

Read our [Team Contract](https://docs.google.com/document/d/1bH0cZWCzZ5PyjGmNv91xsEbVApZyOvctTOzupn-9Bns/edit?usp=sharing).
