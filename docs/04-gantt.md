# 4. Gantt Chart

The schedule runs from **Wednesday 25 November 2026** to the submission deadline, **Saturday 12 December 2026 at 11 PM**. The work is split into five iterations. Each iteration ends with a version of the app that runs, so we could test it and commit it before starting the next one (see 1.5, Software Engineering Model).

![Gantt chart](diagrams/gantt.png)

*The chart is laid out like a project-management Gantt view: a task table (ID, resource, duration, start, finish, predecessors) next to the timeline. Bars are coloured by owner: blue = Aaryan, orange = Siddharth, green = both of us. Black summary bars show the span of each iteration, black diamonds are milestones, arrows are finish-to-start dependencies and shaded columns are weekends. Vector version: [diagrams/gantt.svg](diagrams/gantt.svg). PlantUML source: `diagrams/gantt.puml`.*

## 4.1 Tasks, owners and dependencies

All dependencies are finish-to-start: a task starts only after the tasks it depends on are finished.

| ID | Task | Owner | Start | End | Days | Depends on |
|---|---|---|---|---|---|---|
| | **Iteration 1: Setup and listing CRUD** | | | | | |
| T1 | Project setup: Express app, folders, packages | Both | Wed 25 Nov | Wed 25 Nov | 1 | — |
| T2 | Listing model and sample data | Siddharth | Thu 26 Nov | Thu 26 Nov | 1 | T1 |
| T3 | Listing CRUD routes and controller | Siddharth | Fri 27 Nov | Sat 28 Nov | 2 | T2 |
| T4 | Page layout, navbar, footer, error page | Aaryan | Thu 26 Nov | Fri 27 Nov | 2 | T1 |
| T5 | Listing pages: all listings, detail, new, edit | Aaryan | Sat 28 Nov | Sat 28 Nov | 1 | T4 |
| | **Iteration 2: Authentication** | | | | | |
| T6 | User model, Passport, sessions | Siddharth | Sun 29 Nov | Mon 30 Nov | 2 | T3 |
| T7 | Sign up, log in, log out routes; flash | Siddharth | Tue 1 Dec | Tue 1 Dec | 1 | T6 |
| T8 | Sign up and login pages, flash messages | Aaryan | Sun 29 Nov | Tue 1 Dec | 3 | T5 |
| | **Iteration 3: Authorization, reviews, photo upload** | | | | | |
| T9 | Authorization middleware (owner, author) | Siddharth | Wed 2 Dec | Thu 3 Dec | 2 | T7 |
| T10 | Reviews: model, routes, Joi validation | Siddharth | Wed 2 Dec | Fri 4 Dec | 3 | T7 |
| T11 | Cloudinary photo upload (Multer) | Siddharth | Fri 4 Dec | Fri 4 Dec | 1 | T9 |
| T12 | Review form, star rating, form validation | Aaryan | Wed 2 Dec | Fri 4 Dec | 3 | T8 |
| | **Iteration 4: Maps and styling** | | | | | |
| T13 | Mapbox geocoding of the location | Siddharth | Sat 5 Dec | Sun 6 Dec | 2 | T11 |
| T14 | Map on the listing page | Aaryan | Mon 7 Dec | Tue 8 Dec | 2 | T13 |
| T15 | Styling and responsive layout | Aaryan | Sat 5 Dec | Mon 7 Dec | 3 | T12 |
| T16 | Photo preview on new and edit forms | Aaryan | Sat 5 Dec | Sun 6 Dec | 2 | T11 |
| M1 | **Milestone: Features complete** | — | Tue 8 Dec | Tue 8 Dec | — | T10, T14, T15, T16 |
| | **Iteration 5: Testing, deployment, documentation** | | | | | |
| T17 | Deploy to Render with MongoDB Atlas | Siddharth | Wed 9 Dec | Thu 10 Dec | 2 | M1 |
| M2 | **Milestone: App live on Render** | — | Thu 10 Dec | Thu 10 Dec | — | T17 |
| T18 | Testing and bug fixing | Both | Wed 9 Dec | Fri 11 Dec | 3 | M1 |
| T19 | Requirements: FRs, NFRs, use cases | Siddharth | Wed 9 Dec | Thu 10 Dec | 2 | M1 |
| T20 | Wireframes and Gantt chart | Aaryan | Wed 9 Dec | Fri 11 Dec | 3 | M1 |
| T21 | Activity diagrams | Aaryan | Fri 11 Dec | Fri 11 Dec | 1 | T19 |
| T22 | Design: architecture, class diagram | Siddharth | Fri 11 Dec | Fri 11 Dec | 1 | T19 |
| T23 | Project report | Siddharth | Fri 11 Dec | Sat 12 Dec | 2 | T19 |
| T24 | User guide and screenshots | Aaryan | Fri 11 Dec | Sat 12 Dec | 2 | M2 |
| T25 | Narrated demo video | Both | Sat 12 Dec | Sat 12 Dec | 1 | T18 |
| M3 | **Milestone: Final PDF submitted (11 PM)** | — | Sat 12 Dec | Sat 12 Dec | — | T20, T21, T22, T23, T24, T25 |

## 4.2 Milestones

| Milestone | Date | Meaning |
|---|---|---|
| M1 Features complete | Tue 8 Dec | All features from the scope (1.2) work locally: accounts, listings, photo upload, maps and reviews. |
| M2 App live on Render | Thu 10 Dec | The app runs on Render with the database on MongoDB Atlas. Screenshots and the demo use the live app. |
| M3 Final PDF submitted | Sat 12 Dec, 11 PM | All seven deliverables are combined into one PDF and submitted. |

## 4.3 Critical path

T1 → T2 → T3 → T6 → T7 → T9 → T11 → T13 → T14 → M1 → T17 → M2 → T24 → M3

These tasks have no spare time between them: if any one of them slips by a day, the submission slips too. The backend chain (models, routes, authentication, authorization, upload, geocoding) is the longest chain. The frontend pages were built alongside it and wait on it only for the photo preview (T16) and the map (T14).

## 4.4 Work split

| Owner | Tasks | Task-days |
|---|---|---|
| Aaryan | 10 | 22 |
| Siddharth | 12 | 21 |
| Both (shared) | 3 | 5 |

Siddharth owned the backend: models, routes, controllers, authentication, authorization, Cloudinary, Mapbox geocoding and deployment. Aaryan owned the frontend: EJS views, CSS, client-side scripts, the map on the listing page, and the activity diagrams, wireframes, Gantt chart and user guide. We did the project setup, testing and the demo video together.
