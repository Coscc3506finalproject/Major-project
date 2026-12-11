# 3. Design Documentation

## 3.1 Architecture

Wanderlust uses a **three-tier, server-rendered MVC architecture**:

1. **Presentation tier:** EJS templates rendered on the server into HTML, styled with Bootstrap 5 and custom CSS. Small client scripts handle form validation (`script.js`) and the map (`map.js`, Mapbox GL JS).
2. **Application tier:** a Node.js/Express application hosted on Render. Requests pass through **routers → middleware → controllers → models**, and controllers render **views**.
3. **Data tier:** MongoDB Atlas, accessed through Mongoose. Images live on Cloudinary, and location data comes from Mapbox.

![System Architecture](diagrams/architecture.png)

*Source: `diagrams/architecture.puml` · Vector: `diagrams/architecture.svg`*

### Request lifecycle

```
Browser ─► Express (app.js)
            ├─ static files (/public)
            ├─ body parsing, method-override (PUT/DELETE from HTML forms)
            ├─ session (connect-mongo) ─► flash ─► passport
            ├─ res.locals: success, error, currentUser
            ├─ Router (/listings, /listings/:id/reviews, /)
            │     └─ middleware chain: isLoggedIn → [upload] → isOwner / isReviewAuthor → validate (Joi)
            │           └─ controller (wrapAsync) ─► Mongoose model ─► MongoDB
            │                 └─ res.render(view) or res.redirect + flash
            ├─ 404 catch-all → ExpressError(404)
            └─ error handler → views/error.ejs
```

## 3.2 System Components

| Component | Files | Responsibility |
|---|---|---|
| App entry | `app.js` | Loads config, connects to MongoDB, sets up the view engine, sessions, flash, Passport, routers and error handling |
| Routers | `routes/listing.js`, `routes/review.js`, `routes/user.js` | Map URLs and HTTP verbs to middleware chains and controller actions |
| Controllers | `controllers/listings.js`, `controllers/reviews.js`, `controllers/users.js` | Request handling and business logic; call models and external APIs; render views |
| Models | `models/listiing.js`, `models/review.js`, `models/user.js` | Mongoose schemas, relationships and hooks (cascade delete of reviews) |
| Middleware | `middleware.js` | `isLoggedIn`, `savedRedirectUrl`, `isOwner`, `isReviewAuthor`, `validateListing`, `validateReview` |
| Validation schemas | `schema.js` | Joi schemas for listing and review request bodies |
| Utilities | `utils/ExpressError.js`, `utils/wrapAsync.js` | Custom error class; async error forwarding to the error handler |
| Upload config | `cloudConfig.js` | Cloudinary credentials and Multer storage (folder `Wanderlust`, jpg/jpeg/png) |
| Views | `views/layouts/boilerplate.ejs`, `views/includes/*`, `views/listings/*`, `views/Users/*`, `views/error.ejs` | Shared layout (navbar, flash, footer) and page templates |
| Static assets | `public/css/style.css`, `public/css/rating.css`, `public/js/script.js`, `public/js/map.js` | Styles, star-rating widget, client validation, map rendering |
| Seed data | `init/data.js`, `init/index.js` | Sample listings for development |

### Routes (RESTful API)

| Method | Path | Middleware | Controller action | Purpose |
|---|---|---|---|---|
| GET | `/` | none | redirect | Redirect to `/listings` |
| GET | `/listings` | none | `index` | All listings |
| GET | `/listings/new` | isLoggedIn | `renderNewForm` | New listing form |
| POST | `/listings` | isLoggedIn, upload, validateListing | `createListing` | Create listing |
| GET | `/listings/:id` | none | `showListing` | Listing detail |
| GET | `/listings/:id/edit` | isLoggedIn, isOwner | `renderEditForm` | Edit form |
| PUT | `/listings/:id` | isLoggedIn, isOwner, upload, validateListing | `updateListing` | Update listing |
| DELETE | `/listings/:id` | isLoggedIn, isOwner | `deleteListing` | Delete listing and its reviews |
| POST | `/listings/:id/reviews` | isLoggedIn, validateReview | `createReview` | Add review |
| DELETE | `/listings/:id/reviews/:reviewId` | isLoggedIn, isReviewAuthor | `deleteReview` | Delete review |
| GET/POST | `/signup` | none | `renderSignupForm` / `Signup` | Register |
| GET/POST | `/login` | savedRedirectUrl, passport.authenticate | `renderLoginForm` / `Login` | Log in |
| GET | `/logout` | isLoggedIn | `Logout` | Log out |

## 3.3 Data Design

### UML Class Diagram

![UML Class Diagram](diagrams/class-diagram.png)

*Source: `diagrams/class-diagram.puml` · Vector: `diagrams/class-diagram.svg`*

### Collections and relationships

| Collection | Key fields | Relationships |
|---|---|---|
| `users` | username (unique), email (unique), hash, salt | 1 User owns 0..* Listings; writes 0..* Reviews |
| `listings` | title, description, image {url, filename}, price, location, country, geometry {type: Point, coordinates: [lng, lat]} | `owner` → User; `reviews[]` → Review (composition: reviews are deleted with the listing through a `findOneAndDelete` post-hook) |
| `reviews` | comment, rating (1–5), createdAt | `author` → User |
| `sessions` | managed by connect-mongo | Login sessions, encrypted with the session secret |

**Design decision: references, not embedding.** Reviews are stored in their own collection and referenced from the listing, rather than embedded inside it. Each review can then be deleted on its own by its author, and the listing document stays small. Mongoose `populate()` joins reviews and their authors when a listing page is shown.

## 3.4 Data Flow

The most complex flow is creating a listing, which touches every tier and both external services:

![Sequence - Create Listing](diagrams/sequence-create-listing.png)

*Source: `diagrams/sequence-create-listing.puml` · Vector: `diagrams/sequence-create-listing.svg`*

**Other flows, in summary:**
- **View listing:** `GET /listings/:id` → `Listing.findById().populate(reviews → author).populate(owner)` → `show.ejs`. The listing's coordinates are passed to `map.js`, which draws the Mapbox map and marker in the browser.
- **Authentication:** login form → `passport.authenticate('local')` → the user is checked against the stored hash → the user id is serialized into a session stored in MongoDB → `req.user` is available on every later request and exposed to views as `currentUser`.
- **Authorization:** `isOwner` / `isReviewAuthor` load the document and compare `owner` / `author` with `currentUser._id` before the controller runs.

## 3.5 Dependencies

### Runtime packages (`package.json`)

| Package | Version | Purpose |
|---|---|---|
| express | ^4.21.2 | Web framework |
| mongoose | ^8.9.5 | MongoDB object modelling |
| ejs, ejs-mate | ^3.1.10, ^4.0.0 | Templates and layouts |
| express-session, connect-mongo | ^1.19.0, ^5.1.0 | Sessions stored in MongoDB |
| passport, passport-local, passport-local-mongoose | ^0.7.0, ^1.0.0, ^9.0.1 | Authentication and password hashing |
| connect-flash | ^0.1.1 | Flash messages |
| method-override | ^3.0.0 | PUT/DELETE from HTML forms |
| joi | ^18.0.2 | Server-side validation |
| multer, multer-storage-cloudinary, cloudinary | ^2.0.2, ^4.0.0, ^1.41.0 | Image upload to Cloudinary |
| @mapbox/mapbox-sdk | ^0.16.2 | Geocoding API client |
| dotenv | ^17.3.1 | Load `.env` in development |

### Client-side libraries (CDN)
Bootstrap 5.3.3 (CSS + JS), Font Awesome 6.7.2, Mapbox GL JS 3.18.1, Google Fonts (Plus Jakarta Sans), Starability (star-rating CSS, `rating.css`).

### External services and configuration

| Service | Environment variables |
|---|---|
| MongoDB Atlas | `ATLASDB_URL` |
| Session encryption | `SECRET` |
| Cloudinary | `CLOUD_NAME`, `CLOUDINARY_KEY`, `CLOUDINARY_SECRET` |
| Mapbox | `Mapbox_Token` |
| Render | `PORT` (set by Render), `NODE_ENV=production` |

## 3.6 UI Wireframes

The wireframes show the layout of each main page on desktop and on a phone (under 576 px wide). The numbered notes on each wireframe explain its parts. Every page shares the same navbar (logo, Explore, the create-listing link, and Sign up/Login or Logout), the flash message area and the footer.

> **Version note:** the wireframes show the updated frontend. The live site still has the earlier labels: the create-listing link reads "Airbnb your home" (not "List your home"), the navbar still contains an unused "Search destinations" box, and the login button reads "Sign Up". See 7, User Documentation, which describes the live site.

### All Listings (`/listings`)
![Wireframe - All Listings](wireframes/listings-index.png)

### Listing Detail (`/listings/:id`)
![Wireframe - Listing Detail](wireframes/listing-show.png)

### New / Edit Listing (`/listings/new`, `/listings/:id/edit`)
![Wireframe - Listing Form](wireframes/listing-form.png)

### Sign Up / Log In (`/signup`, `/login`)
![Wireframe - Auth](wireframes/auth.png)

*Vector versions: `wireframes/*.svg`.*
