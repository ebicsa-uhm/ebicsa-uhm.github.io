# Even Better ICS Advising (EBICSA)
[![ci](https://github.com/ebicsa-uhm/ebicsa/actions/workflows/ci.yml/badge.svg)](https://github.com/ebicsa-uhm/ebicsa/actions/workflows/ci.yml)

EBICSA's code is in the [ebicsa-uhm GitHub organization](https://github.com/ebicsa-uhm), which has two repositories: the [application code](https://github.com/ebicsa-uhm/ebicsa) and the [source for this page](https://github.com/ebicsa-uhm/ebicsa-uhm.github.io).

## Table of contents

* [Overview](#overview)
* [Deployment](#deployment)
* [User Guide](#user-guide)
* [Community Feedback](#community-feedback)
* [Developer Guide](#developer-guide)
* [Development History](#development-history)
* [Team](#team)

## Overview

Even Better ICS Advising (EBICSA) is an advising website with an AI chat assistant for Information and Computer Sciences (ICS) students at the University of Hawaiʻi at Mānoa.

STAR shows students their degree progress and which courses come next. Students still have to choose sections and fit them around work, commuting and other classes on their own. EBICSA helps with that part. It builds schedules from a student's degree pathway, completed courses and preferences, and answers questions about courses and requirements.

EBICSA provides:

* A chat assistant that answers questions about ICS courses, this term's sections, prerequisites, general education requirements (like Writing Intensive and Hawaiian or Second Language) and degree requirements, using the student's own completed courses.
* A Schedule Builder that generates schedules from the student's degree pathway, completed courses, credit target, class format, available days and time window, plus a Manual Builder for choosing sections by hand.
* A course browser for searching ICS and general education courses for the current term (Spring 2027), with sections, meeting times, locations and gen-ed designations. Anyone can use it without an account.
* Student accounts with a profile (major, graduation term, profile picture, and completed courses entered by hand or imported from a transcript PDF) and saved schedules that can be compared side by side.

EBICSA uses the following technologies:

* [Next.js](https://nextjs.org/) and [React](https://react.dev/) for the web application.
* [PostgreSQL](https://www.postgresql.org/) and [Prisma](https://www.prisma.io/) for the database.
* [Vercel](https://vercel.com/) for deployment.
* A large language model API ([Gemini](https://ai.google.dev/)) for the chat assistant and for reading transcript PDFs.
* Course data from UH Mānoa's public class availability listings, which the team refreshes each week.

## Deployment

The deployed application is available on [Vercel](https://ebicsa.vercel.app/).

## User Guide

This guide walks through EBICSA the way a new student would use it, from the first visit to a saved schedule. Each step shows a screenshot from the [deployed app](https://ebicsa.vercel.app/).

### Step 1: Visit EBICSA

The home page explains what EBICSA does. Open the **Login** menu at the top right to sign up or sign in. You can browse courses without an account. The Schedule Builder, My Schedules and the chat assistant require you to sign in.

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

Click your email at the top right, then **Profile**. Here you can update your name, major and graduation term, and **choose a profile picture**.

Under **Completed Courses**, tick the ICS courses you've finished. They're grouped by level. For courses outside ICS, like MATH 241, type the code and click **Add**. Changes save right away.

You can also use **Import transcript PDF**. Choose your unofficial transcript (a PDF under 4 MB) and click **Read transcript**. EBICSA reads the PDF with Gemini and lists the courses and grades it found. Check the list, then save it. Only the courses you save are added.

The chat assistant and the Schedule Builder both use this list.

![Profile page](images/profile.png)
![Completed courses checklist](images/profile-courses.png)
![Sample PDF selected and ready to read in Import transcript PDF](images/profile-transcript.png)

### Step 5: Ask the chat assistant

Click the round chat button at the bottom right of any page. Ask questions in plain language, like *"Can I take ICS 311?"*, *"When does ICS 314 meet?"* or *"How many Writing Intensive courses do I need?"*

- The assistant answers from EBICSA's course data for the current term (Spring 2027), your degree pathway, and your completed courses.
- It knows which sections carry gen-ed designations (like WI, ETH or OC) and can explain UH Mānoa graduation requirements such as Foundations, Diversification, Focus and Hawaiian or Second Language.
- You can ask follow-up questions like *"Are there sections next semester?"* about a course the assistant just recommended.
- Courses in an answer show up as **cards** with credits and prerequisites. A **✓ Taken** badge marks courses you've completed.
- Click a **suggestion** under an answer to ask it next, and click the expand icon for a larger view.

The chat is for signed-in students and allows up to 10 messages per minute. It can explain requirements, but it can't check which ones you have met. Confirm degree decisions with an ICS advisor and STAR.

![Mini chat with the question “Can I take ICS 311?” ready to send](images/chatwidget.png)
![Chat assistant, expanded view](images/chatwidget2.png)

### Step 6: Browse courses

Click **Courses** in the navbar (or **Browse Courses** on the home page). Search by course number or title (e.g. `ICS 311, 314`), and filter by degree pathway or section status. Switch between block and table view, and open **Details** for sections, times, locations and gen-ed designations.

![Course browser](images/course-browser-page.png)
![Course details](images/course-browser-details.png)

### Step 7: Generate a schedule

Open **Schedule Builder**. It uses your Profile: your degree pathway and completed courses decide which courses it recommends, including gen-eds you still need.

1. Under **Preferences**, set your target credits, **class format** (in person, online, hybrid, or any), **available days** and **time window**, then click **Apply preferences**.
2. To include a course in every generated schedule, click **Prefer** next to it. If EBICSA can't confirm you meet a course's prerequisites, it asks you to review them first.
3. Click **Generate Schedule**. If no schedule fits, EBICSA shows what it tried and what you can change, such as a wider time window.
4. Pick a schedule, give it a name (optional), and save it.

![Schedule builder](images/schedule.png)
![Schedule name and Confirm Save button before saving](images/schedule-saved.png)

### Step 8: Pick sections yourself in the Manual Builder

Click **Manual Builder** (or **Edit in Manual Builder** on a generated schedule) to choose sections by hand. Use **Find a course** and the filters (department, gen-ed designation, format, status) to add courses, and **Check prerequisites** to see what each course requires. EBICSA warns you when sections overlap or when your credits would need overload approval.

![Manual builder](images/manual-builder.png)

### Step 9: Compare and manage your schedules

Open **My Schedules** to see every schedule you've saved, filtered by semester. You can rename, bookmark, drag to reorder, or delete them. Use **Compare schedules** to pick two and see their calendars and courses side by side. After a semester ends, **Mark courses complete** adds a schedule's courses to your Profile.

![My Schedules page](images/my-schedules-page.png)
![Choose schedules to compare](images/my-schedules-compare-1.png)
![Comparing two schedules](images/my-schedules-compare-2.png)

### Change your password

From your Profile, click **Change password**.

![Change password page](images/change-password.png)

### Delete your account

From your Profile, click **Delete profile** under **Danger Zone**. Enter your password and click **Delete my account**. This permanently removes your profile, completed courses and saved schedules, and signs you out.

![Delete account page](images/delete-account.png)

## Community Feedback

We asked five members of the UH community who are not in ICS 314 to use the deployed app and tell us what they liked, what didn't work, and what they would change. Their feedback and the changes we made are below.

### Tayten Yau

**Liked:** the clean, uncluttered layout, and an interface that was easy to figure out without instructions. They liked the concept and noted that it overlaps with STAR GPS.

**Found:**
- When signed out, the home page's Course Search card opened the Sign In page, while the footer link opened Course Search.
- Saving a schedule failed with "Some sections are missing from the course database."
- The chat assistant said it had no course data for Spring 2027.

**Suggested:** page links in the header when signed out, a bigger expand button and a second page navigator on Course Search, and a privacy note, since data is sent to a third-party AI.

### Cristobal Rogelio (Pseudonym)

**Liked:** Easy to navigate, Clean UI, fairly simple to use

**Found:** None

**Suggested:** For the "SEC" on the same classes section, put one class but then having the sec area as a dropdown menu. The graduate thing is a little cluttered. Split it into semesters then the year of the grad.

### Emperor Domogma

**Liked:** Animations displayed on website is smooth. Website is clean and seems organized. I like the AI Assistant.

**Found:** When a person is trying to sign in, and they forget their password. They would press "Forgot Password?" However, when pressing it, it will go to a text displaying "Page Not Found"

**Suggested:** When an error does occur like a "Page Not Found" error. Add an error code.

### Marquis Fonoimoana

**Liked:** It was very well done and easy to navigate. All links work, and the schedule and graduation requirements update when I change my major or projected graduation date in my profile. 

**Found:** 
- Able to add unlimited preferred courses. In the schedule builder, when I select course preferences, I can add an unlimited number of courses despite only being able to take 20 credits at a time. 
- Additionally, ICS 351 did not show me which prerequisites I needed, despite it showing on the "recommended" tab in the course preferences drop-down. Some showed the required prerequisites, and some did not. 

**Suggested:** On the course search page, instead of an arrow on the left side of each box, make the whole box clickable so it's easier to access the descriptions. 

<!-- Copy this block for each tester -->
### Bianca 

**Liked**: There are lots of category options, which makes it easy to narrow down the kind of class I'm looking for.

**Found**: The class status dropdown has an "Unknown" option, but nothing came up when I picked it, so it felt useless and confusing. I didn't notice any bugs.

**Suggested**: Add photos or some other visual touch to the headings on the pages the EBISCA homepage links to. Right now they look bland and all one color, which doesn't make me excited to look at classes.



### What we changed

- The chat assistant now knows its section data is for Spring 2027, and it explains gen-ed requirements.
- Made a cap for classes to be preferred so it doesn't go over the limit of 20 credits. 
- Remodeled the error messages when an error happened and a schedule wasn't generated. Now, it shows why the schedule wasn't generated, such as time conflicts to make it specific for the user. 
- Now shows prerequisites from Schedule Builder error messages, as listed from the Course Browser page.

## Developer Guide

This section is for developers who want to run EBICSA on their own computer or use this code base as a starting point for their own work.

### Installation

First, install [Node.js](https://nodejs.org/) (version 20.9 or later) and [PostgreSQL](https://www.postgresql.org/download/). Continuous integration uses PostgreSQL 18.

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

(You can also create it in pgAdmin. Name it `ebicsa`.)

Fifth, copy `sample.env` to a new file called `.env` and fill in the values:

* `DATABASE_URL`: replace `YOUR_PASSWORD` with your PostgreSQL password.
* `AUTH_SECRET`: replace `placeholder` with any long random string. It is used to sign login sessions.
* `AUTH_URL`: leave it as `http://localhost:3000` for local development.
* `GEMINI_API_KEY`: a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey). The chat assistant and transcript import need it. The rest of the app runs without it.

Don't commit your `.env` file. It is already listed in `.gitignore`.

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

The application will appear at [http://localhost:3000](http://localhost:3000). You can sign in with `john@foo.com` (a regular user) or `admin@foo.com` (an admin). Both use the password `changeme`.

### Application Design

EBICSA is based on the [nextjs-application-template](https://github.com/ics-software-engineering/nextjs-application-template). It uses [Next.js](https://nextjs.org/) with the App Router, [React Bootstrap](https://react-bootstrap.github.io/) for the user interface, [Auth.js](https://authjs.dev/) for sign in and sign up, and [Prisma](https://www.prisma.io/) to work with PostgreSQL.

The main folders are:

* `src/app/` has one folder for each page: `courses`, `schedule-builder` (with `manual` for the Manual Builder), `my-schedules`, `profile`, `onboarding`, `delete-profile`, and the sign in, sign up and change password pages in `auth`. Each page keeps its styles next to it in a `.module.css` file.
* `src/app/api/` has the server routes: `chat` for the chat assistant and `transcript` for reading transcript PDFs.
* `src/proxy.ts` sends signed-out visitors to Sign In when they open the Schedule Builder or My Schedules.
* `src/components/` has components used on many pages, like the navbar, footer, and chat widget.
* `src/lib/db/` has all code that reads from or writes to the database, with one file per feature (`courses.ts`, `schedules.ts`, `profile.ts`, `completed-courses.ts`, `account.ts`, `chat-usage.ts`). Functions that work with the signed-in user's data get the user from the login session, so one user can't read or change another user's rows.
* `src/data/` has the course catalog for the current term (Spring 2027). The `generated-*.ts` files come from the sync scripts in `courses/` (see [Initialization](#initialization)). `icsCourses.ts` has the degree pathways and their requirements, and `graduationRequirements.ts` has the UH Mānoa general education and graduation rules the chat assistant explains.
* `src/lib/schedule-builder.ts` and `src/lib/schedule-recommendations.ts` have the logic that turns a student's pathway, completed courses and preferences into recommended courses and possible schedules.

How the chat assistant works: when a student asks a question, `/api/chat` finds course codes in the student's messages and in the assistant's last reply, and loads those courses and their current-term sections from the database. It adds the student's completed courses, degree pathway and the graduation requirements, and sends all of it to Gemini with the question. Gemini is told to answer using only that information, so course facts come from our database. Gemini replies in JSON, which lets the chat widget show course cards and suggested follow-up questions.

### Data model

The EBICSA data model is defined in `prisma/schema.prisma`. It has these tables:

| Table | What it holds |
|---|---|
| User | Email, hashed password, role (USER or ADMIN), and profile info (name, major, expected graduation term, profile picture) |
| Course | One row per course, like ICS 311: title, credits, description, prerequisites |
| Section | One row per section of a course, identified by its CRN and term, with instructor, format (in person, hybrid or online), gen-ed designations, and whether it is still offered |
| Meeting | One row per meeting time of a section: days, start and end time, and location |
| SavedSchedule | A schedule a user saved: its name, planned term, whether it's bookmarked, and its sections |
| CompletedCourse | A course a user has already taken, with an optional grade and term, and whether it was entered by hand or imported from a transcript |
| ChatUsage | One row per chat message a user sends, used to limit each user to 10 messages per minute |

A Course has many Sections, and a Section has many Meetings. A section like ICS 311-001 that meets in a classroom on Tuesday and also has an online part has two Meeting rows, so meetings have their own table.

We also had to decide how to link a SavedSchedule to its sections.

Design choice #1: Give SavedSchedule a field that stores a list of CRNs. This works for showing one schedule and its classes. Finding every saved schedule that includes a certain section is harder: you have to read every saved schedule and search each list. That gets slow, and the database can't check that each CRN in a list belongs to a real section.

Design choice #2: Use a separate join table where each row holds one schedule id and one section id. Each row means "this schedule includes this section." Finding the sections in a schedule and finding the schedules that use a section are both simple lookups, and the database checks that every id belongs to a real row.

EBICSA uses design choice #2. In `schema.prisma`, SavedSchedule has `sections Section[]` and Section has `schedules SavedSchedule[]`, and Prisma creates the join table. When a new term's data is loaded, sections that are no longer offered are marked inactive and kept, so saved schedules keep all their sections.

CompletedCourse stores the course code as plain text (like "MATH 241") with no link to the Course table. This lets students record courses outside our catalog.

Some fields must be unique so they can be used to look rows up: `email` for User and `code` for Course. A user also can't have the same CompletedCourse twice. These rules are in `schema.prisma`, and the database enforces them.

If you change `schema.prisma`, create a migration with:

```
$ npx prisma migrate dev --name describe-your-change
```

and commit the new folder in `prisma/migrations/` along with your schema change.

### Initialization

The `config` directory holds settings files. The repository contains one file, `config/settings.development.json`, which defines the default accounts (`admin@foo.com` and `john@foo.com`).

Running `npm run seed` runs `src/seed.ts`, which creates those accounts and then loads every course, section and meeting for the current term from the generated catalog files in `src/data/`. The seed updates rows that already exist, so it is safe to run again whenever the course data changes.

The scripts in `courses/` build the course data from UH Mānoa's public class availability listings, and the results are committed to the repository. The website reads only these committed files. The team refreshes them once a week. The steps are in the repository README under [Refreshing the course catalog](https://github.com/ebicsa-uhm/ebicsa#refreshing-the-course-catalog).

EBICSA can also export its course catalog to plain files, so the same data can be loaded into a different database (for example Oracle) without Prisma:

```
$ npx tsx src/export-catalog.ts
```

This writes `.json` files to `data/` and matching `.csv` files to `data/csv/`.

### Quality Assurance

#### ESLint

EBICSA includes an `eslint.config.mjs` file that defines the coding style for this application. You can run ESLint from the command line with:

```
$ npm run lint
```

ESLint should report no errors. If you turn on ESLint in your editor (such as VS Code or IntelliJ), problems show up as you type.

#### End to End Testing

EBICSA uses [Playwright](https://playwright.dev/) for automated end-to-end testing. The tests are in the `tests/` directory:

* `public-pages.spec.ts` checks that the pages anyone can visit (Landing, Sign In, Sign Up, and Courses) display.
* `signed-in-pages.spec.ts` signs in as `john@foo.com` and checks that Schedule Builder, My Schedules, Change Password, Sign Out and Profile display.
* `protected-pages.spec.ts` checks that signed-out visitors to Schedule Builder and My Schedules go to Sign In.
* `john-pages.spec.ts` checks that john can sign in.
* `onboarding.spec.ts` signs up a new user, fills in the Onboarding form, and checks that the profile was saved.
* `profile.spec.ts` updates a user's profile and completed courses.
* `schedule-builder.spec.ts` checks that saved schedules get numbered default names, that duplicate sections are handled, and that custom names stay after a reload.
* `schedule-preferences.spec.ts` checks that the Generator uses Profile progress, target credits and a time window; that a B.A. ICS junior can generate a schedule from checked courses without a transcript; and that confirmed prerequisites carry through both builders and are recorded only after saving.
* `delete-account.spec.ts` deletes an account and checks that its saved schedules are removed and the user is signed out.

`tests/auth-utils.ts` provides a `getUserPage` helper that signs in as a user and saves the login, so later tests can reuse it. There are 19 tests, and each runs in three browsers (Chromium, Firefox, and WebKit), so the full run is 57 tests.

To run the tests in development mode, first start EBICSA in one terminal:

```
$ npm run dev
```

Then, in another terminal, run:

```
$ npm run playwright
```

To see one line per test and run only Chromium (19 tests, faster while writing tests), use:

```
$ npx playwright test --project=chromium --reporter=list
```

If a test fails, you can see a report with screenshots of where it stopped:

```
$ npx playwright show-report
```

You can also run `npx playwright test --ui` to watch each test step by step in a browser window.

To run the tests without starting the app yourself, make sure EBICSA is not running in any terminal, then build it and run the tests:

```
$ npm run build
$ npm run playwright
```

Playwright starts the app with `npm run start`, runs the tests, and shuts the app down when they finish. Continuous integration runs the tests the same way.

Tests that save data (a new user each onboarding run, and new schedules for john) leave those rows in your local database. Re-run `npm run seed` or reset your database to start over with a clean database.

#### Unit tests

The chat assistant's context builders have unit tests that run without a database or Gemini key:

```
$ npx tsx --test src/lib/chat-course-context.test.ts
```

#### Continuous Integration

EBICSA uses [GitHub Actions](https://github.com/ebicsa-uhm/ebicsa/actions) for continuous integration. The workflow is in `.github/workflows/ci.yml`. Each time a commit is pushed to `main`, and on every pull request into `main`, GitHub starts a fresh PostgreSQL database, runs the migrations and the seed, runs ESLint, builds the application, and runs all the Playwright tests. The badge at the top of this page shows whether the latest run passed.

### From mockup to production

EBICSA is deployed on [Vercel](https://ebicsa.vercel.app/). Vercel builds the app but does not run migrations or the seed. After merging a pull request that adds a migration or refreshes the course data, run these against the production database:

```
$ npx prisma migrate deploy
$ npm run seed
```

If saving a schedule on the deployed site says sections are missing from the course database, the production database needs to be seeded again.

EBICSA is a class project. A production version would also need:

* New default accounts or no default accounts, since the password (`changeme`) is public in this repository.
* A server-side check that a saved major is one of the known degree pathways.
* A scheduled job (for example a GitHub Action) that refreshes the course data each week.
* A privacy notice explaining that chat messages and uploaded transcripts are sent to Google's Gemini API.

## Development History

The development process for EBICSA follows [Issue Driven Project Management](https://courses.ics.hawaii.edu/ics314f26/morea/project-management/reading-guidelines-idpm.html) practices:

* Development consists of a sequence of Milestones.
* Each Milestone is specified as a set of tasks.
* Each task is described using a GitHub Issue and is assigned to a single developer to complete.
* The work for each task is done in a git branch named "issue-XX", where XX is the issue number.
* When a task is complete, its issue is closed and its branch is merged into main.
* The state of each task for a Milestone is managed using a GitHub Project Board.

### Milestone 1: Mockup development

Milestone 1 deployed the application with a landing page and mockups of the other pages in the system.

Milestone 1 is managed using the [EBICSA GitHub Project Board M1](https://github.com/orgs/ebicsa-uhm/projects/2).

### Milestone 2: Application Development, Database, and Testing

Milestone 2 built on the mockups and connected EBICSA's core advising features. It included database integration, connections between different parts of the application, and quality of life features.

Milestone 2 is managed using the [EBICSA GitHub Project Board M2](https://github.com/orgs/ebicsa-uhm/projects/4).

### Milestone 3: Real Course Data, Schedule Builder Rework, and UI Improvements

Milestone 3 added real course data and reworked the Schedule Builder, using what we learned in Milestone 2. It included:

* Course data for every ICS and general education course, synced from UH Mānoa's class availability listings, with gen-ed designations on each section.
* A reworked Schedule Builder that recommends courses from the student's pathway and completed courses, a new Manual Builder, and a reworked My Schedules page with side-by-side comparison.
* Transcript PDF import, profile pictures, and account deletion on the Profile page.
* Schedule pages that send signed-out visitors to Sign In.
* Course browser updates, including more section details and saved search settings between visits.
* Chat assistant updates: it knows the current term, answers follow-up questions about courses it recommended, and explains general education and graduation requirements.
* Restyled pages, including the change password page, and a resizable chat panel.

Milestone 3 is managed using the [EBICSA GitHub Project Board M3](https://github.com/orgs/ebicsa-uhm/projects/9).

## Team

EBICSA is designed, implemented, and maintained by:

* [Chicco](https://github.com/chicco-m)
* [Rodemar](https://github.com/rodc808)
* [Rocky](https://github.com/rockymacasio)
* [Jonathan](https://github.com/chungjon-netz)

Read our [Team Contract](https://docs.google.com/document/d/1bH0cZWCzZ5PyjGmNv91xsEbVApZyOvctTOzupn-9Bns/edit?usp=sharing).
