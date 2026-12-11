# 1. Project Report

**Project:** Wanderlust: A Full-Stack Property Rental Platform
**Course:** COSC3506 Final Project
**Team:** Aaryan Desai (5148990) · Siddharth Patel (5145783)
**Repository:** https://github.com/Coscc3506finalproject/Major-project
**Live application:** https://major-project-lty1.onrender.com
**Submission date:** 12 December 2026

## 1.1 Overview

Wanderlust is a full-stack web application for listing and reviewing rental properties. Hosts can publish a property with a photo, description, price and location. Guests can browse every listing, see each property on an interactive map, and read and write reviews with star ratings.

The application has a server-rendered frontend (EJS templates styled with Bootstrap) and a Node.js/Express backend that stores data in MongoDB. It connects to two external services: Cloudinary for image hosting and Mapbox for geocoding and maps.

## 1.2 Scope

**In scope:**

- User accounts: sign up, log in, log out, with persistent sessions.
- Listings: create, view, edit and delete (full CRUD).
- Image upload for listings, stored on Cloudinary.
- Automatic geocoding of each listing's location, shown on an interactive Mapbox map.
- Reviews with a 1–5 star rating and comment: create and delete.
- Authorization: only a listing's owner can edit or delete it, and only a review's author can delete that review.
- Server-side validation (Joi), client-side form validation (Bootstrap) and custom error pages.
- Responsive layout for desktop and mobile.
- Deployment to Render, with the database on MongoDB Atlas.

**Out of scope:** bookings, payments, messaging between users, and admin moderation. These are listed under Future Work.

**Change from the proposal:** The proposal included a search/filter UI. The navbar search box and the category icons were built only as page elements: no server route or controller handles search or filtering, so neither does anything. Rather than list a feature that does not work, we removed "Search and filter listings" from the feature list, and it is listed under Future Work (1.8). On the live site the search box and category icons are still visible but decorative.

## 1.3 Capabilities

| Capability | Description |
|---|---|
| Browse listings | Anyone can view all listings as image cards with title and nightly price, and can toggle a display of the total price after taxes. |
| Listing details | Each listing page shows the photo, owner, description, price, location, reviews and a map pin. |
| Host a property | Logged-in users create a listing with an uploaded photo. The location is converted to coordinates automatically. |
| Manage own listings | Owners can edit any field, replace the photo, or delete the listing. Deleting a listing also deletes its reviews. |
| Reviews | Logged-in users leave a star rating and comment. Authors can delete their own reviews. |
| Accounts | Sign up with username, email and password. Passwords are salted and hashed, and sessions last 7 days. |
| Feedback | Flash messages confirm actions and explain errors. A custom error page handles invalid URLs and failures. |

## 1.4 Business Value

- **For hosts:** a simple way to advertise a property with a photo, price and exact map location, with no technical knowledge needed.
- **For guests:** one place to compare properties visually, check where they are, and read honest reviews from other users.
- **For the team:** the project covers the core of modern web development: RESTful routing, MVC architecture, authentication and authorization, a document database, file uploads to the cloud, third-party APIs and cloud deployment.
- **As a foundation:** the data model (users, listings, reviews) and the authorization layer can be extended directly with bookings, payments and messaging. These are the features a commercial rental platform would add next.

## 1.5 Software Engineering Model

We followed an **iterative / Agile** model, building the application in short increments. Each increment produced a working version that we could run, test and commit.

| Iteration | Focus |
|---|---|
| 1 | Project setup, listing model, listing CRUD routes and pages |
| 2 | User authentication, sessions, sign up and login pages, flash messages |
| 3 | Authorization, reviews and star rating, Cloudinary photo upload |
| 4 | Mapbox geocoding and map display, styling and responsive layout |
| 5 | Testing, bug fixing, deployment to Render and MongoDB Atlas, documentation |

The dates, owners and dependencies of each task are in section 4, Gantt Chart.

**Why Agile over Waterfall:**

1. **Features build on each other.** Authorization needs authentication, which needs the user model. Building in layers let us test each layer before adding the next.
2. **External APIs carried risk.** Cloudinary and Mapbox were new to us. Short iterations meant we found integration problems early, not at the end.
3. **Small team, short timeline.** With two people and one semester, a lightweight process with weekly check-ins suited us better than heavy up-front documentation.
4. **A working product at every stage.** If time ran short, we would still have a deployable application. This is how we handled cutting search/filter.

**Process:** We held short weekly check-ins and divided work by layer (frontend and backend).

## 1.6 Tools, Languages and Frameworks

| Area | Technology | Why we chose it |
|---|---|---|
| Language | JavaScript (Node.js 22) | One language on both client and server |
| Web framework | Express.js 4 | Minimal, widely used, clean RESTful routing |
| Database | MongoDB Atlas + Mongoose 8 | Flexible documents fit listings with nested images and geometry; free cloud tier |
| Templating | EJS + ejs-mate | Server-side rendering with shared layouts (boilerplate, navbar, footer) |
| Styling | Bootstrap 5, custom CSS, Font Awesome, Starability | Responsive grid and components; star-rating widget |
| Authentication | Passport.js (local strategy) + passport-local-mongoose | Proven session-based login with password hashing |
| Sessions | express-session + connect-mongo | Sessions stored in MongoDB, so they survive server restarts |
| Validation | Joi (server), Bootstrap validation (client) | Rejects bad data even if browser checks are bypassed |
| File upload | Multer + Cloudinary | Images stored on a CDN, not the app server |
| Maps | Mapbox Geocoding API + Mapbox GL JS | Converts addresses to coordinates and draws interactive maps |
| Version control | Git + GitHub | Change tracking and collaboration |
| Deployment | Render (app), MongoDB Atlas (database) | Free hosting with Git-based deploys |
| Planning and diagrams | PlantUML (UML diagrams), Markdown | Diagrams kept as text in the repository alongside the code |

## 1.7 Team Roles and Contributions

<!--
TODO (each person writes their own paragraph in their own words, then deletes this comment).
Be specific: name files, features and bugs you fixed. The grader compares this section with the git history.
-->

### Siddharth Patel: Backend

**Role:** server-side logic, data management and deployment.

**Contributions:**

- **Express routing and application setup:** built the Express application (`app.js`) and the RESTful routers for listings, reviews and users (`routes/`), with controllers that keep request handling separate from routing (`controllers/`).
- **Data modelling with MongoDB and Mongoose:** designed the `User`, `Listing` and `Review` schemas and their relationships (`models/`), including the post-delete hook that removes a listing's reviews when the listing is deleted.
- **Authentication with Passport.js:** set up the local strategy with passport-local-mongoose for salted password hashing, plus sign-up, login (with redirect back to the requested page) and logout.
- **Authorization middleware:** wrote `isLoggedIn`, `isOwner` and `isReviewAuthor` (`middleware.js`), so only listing owners can edit or delete listings and only review authors can delete reviews.
- **Sessions and cookies:** configured express-session with a MongoDB session store (connect-mongo), `httpOnly` cookies with a 7-day expiry, and flash messages.
- **Validation and error handling:** wrote the Joi schemas for server-side validation (`schema.js`), the `ExpressError` class and the `wrapAsync` helper (`utils/`), and the custom 404 and error handling.
- **Cloudinary image upload:** integrated Multer with Cloudinary storage (`cloudConfig.js`) for uploading and replacing listing photos.
- **Mapbox geocoding:** converted each listing's location to coordinates with the Mapbox Geocoding API (`controllers/listings.js`) for the map display.
- **Deployment configuration:** deployed to Render with MongoDB Atlas, using environment-based configuration (`.env.example`).
- **Documentation:** wrote the project report body, the functional and non-functional requirements, the use case diagram, the architecture, data flow and UML class diagrams, and the codebase section.

### Aaryan Desai: Frontend

**Role:** user interface and client-side experience.

**Contributions:** <!-- TODO Aaryan: e.g. EJS views and layouts (views/), Bootstrap/CSS styling (public/css/), client-side validation (public/js/script.js), map display (public/js/map.js), flash message display, UI fixes, activity diagrams, wireframes, Gantt chart, user guide and screenshots, demo video editing. -->

**Shared:** integration testing, debugging, the demo video narration, and reviewing each other's work.

## 1.8 Future Work

- Search and category filters (deferred from the proposal).
- Booking calendar with availability, and online payments.
- Host–guest messaging.
- Multiple images per listing, and average rating shown on listing cards.
- Automated tests (unit and integration) and a CI pipeline.
