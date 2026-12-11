# 2. Requirements Documentation

## 2.1 Stakeholders and Actors

| Actor | Description |
|---|---|
| **Guest** | Any visitor who is not logged in. Can browse and view listings and reviews. |
| **Registered User** | A logged-in user, who has every Guest ability. Acts as a **Host** when creating or managing listings and as a **Reviewer** when writing reviews. |
| **Cloudinary** (external) | Cloud image-hosting service that stores uploaded listing photos. |
| **Mapbox** (external) | Converts location text to coordinates (geocoding) and provides map tiles. |

## 2.2 Functional Requirements

### Authentication

| ID | Requirement |
|---|---|
| FR-1 | The system shall allow a visitor to sign up with a username, email and password. |
| FR-2 | The system shall reject a sign-up if the username or email is already registered, and show an error message. |
| FR-3 | The system shall log a new user in automatically after successful sign-up. |
| FR-4 | The system shall allow a registered user to log in with username and password. |
| FR-5 | The system shall show an error message on invalid login credentials. |
| FR-6 | The system shall allow a logged-in user to log out. |
| FR-7 | When a guest tries to open a page that needs a login, the system shall redirect them to the login page and return them to the original page after they log in. |

### Listings

| ID | Requirement |
|---|---|
| FR-8 | The system shall display all listings to any visitor as cards showing image, title and price per night. |
| FR-9 | The system shall let a visitor toggle display of the price including taxes on the listings page. |
| FR-10 | The system shall display a listing's detail page with image, owner, description, price, location, country, reviews and a map. |
| FR-11 | The system shall allow a logged-in user to create a listing with title, description, image, price, country and location. |
| FR-12 | The system shall upload the listing image to Cloudinary and store its URL and filename. |
| FR-13 | The system shall geocode the listing's location using Mapbox and store its coordinates. |
| FR-14 | The system shall record the creating user as the listing's owner. |
| FR-15 | The system shall allow only the owner to edit a listing, including replacing its image. |
| FR-16 | The system shall allow only the owner to delete a listing. |
| FR-17 | The system shall delete all of a listing's reviews when the listing is deleted. |
| FR-18 | The system shall show Edit and Delete controls only to the listing's owner. |

### Reviews

| ID | Requirement |
|---|---|
| FR-19 | The system shall allow a logged-in user to add a review with a 1–5 star rating and a comment to any listing. |
| FR-20 | The system shall record the review's author and creation date. |
| FR-21 | The system shall display all reviews on the listing page with author name, star rating and comment. |
| FR-22 | The system shall allow only the review's author to delete it. |

### Maps

| ID | Requirement |
|---|---|
| FR-23 | The system shall display an interactive map with a marker at the listing's location on the detail page. |
| FR-24 | The map marker shall show a popup with the location name when clicked. |

### Validation, Feedback and Errors

| ID | Requirement |
|---|---|
| FR-25 | The system shall validate required form fields in the browser before submission. |
| FR-26 | The system shall validate all listing and review data on the server (Joi), rejecting invalid data with HTTP 400. |
| FR-27 | The system shall display one-time success and error (flash) messages after each action. |
| FR-28 | The system shall display a custom error page for unknown URLs (404) and server errors. |
| FR-29 | The system shall deny edit or delete attempts by non-owners or non-authors with an error message, even if the request is sent directly (not through the UI). |

## 2.3 Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Security | Passwords shall be stored only as salted hashes (passport-local-mongoose, PBKDF2). Plain-text passwords are never stored. |
| NFR-2 | Security | Session cookies shall be `httpOnly` and expire after 7 days. |
| NFR-3 | Security | API keys and secrets (database URL, session secret, Cloudinary, Mapbox) shall be stored in environment variables, never in the repository. |
| NFR-4 | Security | Authorization shall be enforced on the server for every modifying route, not only by hiding buttons. |
| NFR-5 | Usability | The interface shall be responsive and usable on mobile (≥ 360 px wide), tablet and desktop. |
| NFR-6 | Usability | Every user action shall give visible feedback (flash message or validation hint). |
| NFR-7 | Performance | Listing pages should load in under 3 seconds on a typical broadband connection. Images are served from the Cloudinary CDN. |
| NFR-8 | Reliability | Sessions shall be stored in MongoDB so users stay logged in across server restarts. |
| NFR-9 | Reliability | Unhandled errors in async route handlers shall be caught and shown on the error page instead of crashing the server (`wrapAsync`). |
| NFR-10 | Availability | The application shall be deployed on a public cloud host (Render), with the database on MongoDB Atlas. |
| NFR-11 | Maintainability | Code shall follow an MVC structure (models, views, controllers, routes, middleware) under Git version control. |
| NFR-12 | Compatibility | The application shall work on current versions of Chrome, Edge, Firefox and Safari. |
| NFR-13 | Data integrity | Ratings shall be integers from 1 to 5, and prices shall be non-negative numbers. |

## 2.4 Use Case Diagram

![Use Case Diagram](diagrams/use-case.png)

*Source: `diagrams/use-case.puml` · Vector: `diagrams/use-case.svg`*

A Registered User inherits every use case of a Guest. Creating a listing always includes uploading an image and geocoding the location. Uploading a new image extends *Edit own listing*, and happens only when the owner chooses a new photo.

### Use Case Descriptions (main use cases)

**UC-7 Create Listing**

| | |
|---|---|
| Actor | Registered User (Host) |
| Precondition | User is logged in |
| Main flow | 1. User clicks the create-listing link in the navbar ("Airbnb your home" on the live site, "List your home" in the updated frontend). 2. System shows the New Listing form. 3. User enters details and selects an image. 4. System uploads the image to Cloudinary. 5. System validates the data. 6. System geocodes the location via Mapbox. 7. System saves the listing with the user as owner. 8. System redirects to all listings with a success message. |
| Alternate flows | 1a. User is not logged in → redirected to Login, then back to the form. 5a. Invalid data → error page (400). |
| Postcondition | Listing is stored and visible to everyone |

**UC-12 Add Review**

| | |
|---|---|
| Actor | Registered User (Reviewer) |
| Precondition | User is logged in and viewing a listing |
| Main flow | 1. User selects a star rating and writes a comment. 2. User submits. 3. System validates. 4. System saves the review linked to the listing and the author. 5. System reloads the listing with a success message. |
| Alternate flows | 3a. Comment missing → browser blocks submission. Server rejects invalid data with 400. |
| Postcondition | Review appears on the listing page |

**UC-10 / UC-11 Edit or Delete Listing**

| | |
|---|---|
| Actor | Registered User (Owner) |
| Precondition | User is logged in and owns the listing |
| Main flow | Edit: open the edit form, change fields and optionally the image, save. Delete: click Delete. The listing and all its reviews are removed. |
| Alternate flows | User is not the owner → "You don't have permission" message, no change. |

**UC-4 / UC-5 Sign Up and Log In**

| | |
|---|---|
| Actor | Guest |
| Main flow | Sign up: enter username, email, password → account created, logged in. Log in: enter credentials → session created → redirected to the page they wanted. |
| Alternate flows | Duplicate username/email or wrong password → error message, stays on the form. |

## 2.5 Activity Diagrams

> **Version note:** these activity diagrams describe the updated frontend (photo type and size check, photo preview, optional photo when editing, required star rating, Delete shown only to a review's author, and a confirmation before deleting a listing). The live site at https://major-project-lty1.onrender.com still runs the earlier version, which has none of these browser-side checks. The server-side steps (`isLoggedIn`, `isOwner`, `isReviewAuthor`, Joi validation, Cloudinary upload, Mapbox geocoding, cascade delete) are the same in both versions.

The activity diagrams show the main user flows step by step. Swimlanes show which part of the system does each step: the User, the Browser (client-side checks in `public/js/script.js`), the Server (Express routes, middleware and controllers) and the external services, Cloudinary and Mapbox. Diamonds are decisions, and the labels on the arrows leaving them are the conditions.

### 2.5.1 Sign Up / Log In / Log Out

Before a form is sent, the browser checks that the required fields are filled in and that the email address is valid. On sign up, the server registers the user with a salted and hashed password. If the username or email is already taken, the user is sent back to the sign up page. On log in, Passport compares the password with the stored hash. A successful login returns the user to the page they originally asked for, or to `/listings`.

![Activity - Authentication](diagrams/activity-auth.png)

### 2.5.2 Create Listing

A visitor who isn't logged in is sent to the login page first (`isLoggedIn`). The browser rejects missing fields and any photo that isn't a JPG or PNG under 10 MB. The photo goes to Cloudinary before the server validates the data with Joi. Only valid data is geocoded with Mapbox and saved with the current user as owner.

![Activity - Create Listing](diagrams/activity-create-listing.png)

### 2.5.3 Add / Delete Review

Only logged-in users see the review form. The browser requires a star rating and a comment, and the server checks them again with Joi. Deleting a review goes through `isReviewAuthor`, so users can only delete their own reviews.

![Activity - Reviews](diagrams/activity-review.png)

### 2.5.4 Edit / Delete Listing

Both actions go through `isLoggedIn` and `isOwner`. When editing, the form shows a 250 px preview of the current photo. A new photo is optional: if none is chosen, the old one is kept, so Cloudinary is only called when a photo is chosen. Deleting a listing also deletes its reviews through the post-delete hook on the listing model.

![Activity - Edit/Delete Listing](diagrams/activity-edit-delete-listing.png)

*Vector versions: `diagrams/activity-*.svg`. PlantUML sources: `diagrams/activity-*.puml`.*
