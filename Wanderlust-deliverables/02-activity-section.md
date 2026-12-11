## 2.5 Activity Diagrams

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

*Vector versions of these diagrams are in `docs/diagrams/activity-*.svg`.*
