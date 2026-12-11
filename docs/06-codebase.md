# 6. Development Codebase

**Public repository:** https://github.com/Coscc3506finalproject/Major-project
**Live application:** https://major-project-lty1.onrender.com
**Final release tag:** <!-- TODO: no release tag exists yet. Create one (e.g. `v1.0`) when the final code is in, and put its name here. -->

## Version Control

The project is stored in a Git repository on GitHub. The repository contains both the application code and the project documentation described in this report.

## Project Structure

```
├── app.js                  # Express app: config, sessions, passport, routers, error handler
├── cloudConfig.js          # Cloudinary + Multer storage
├── middleware.js           # isLoggedIn, isOwner, isReviewAuthor, validation
├── schema.js               # Joi validation schemas
├── controllers/            # listings.js, reviews.js, users.js
├── models/                 # listiing.js (Listing), review.js, user.js
├── routes/                 # listing.js, review.js, user.js
├── views/
│   ├── layouts/boilerplate.ejs
│   ├── includes/           # navbar, flash, footer
│   ├── listings/           # index, show, new, edit
│   ├── Users/              # signup, login
│   └── error.ejs
├── public/
│   ├── css/                # style.css, rating.css
│   └── js/                 # script.js (validation), map.js (Mapbox)
├── utils/                  # ExpressError.js, wrapAsync.js
├── init/                   # seed data
└── docs/                   # this submission's documentation and diagrams
```

## Running Locally

**Prerequisites:** Node.js 22, a MongoDB Atlas cluster (or local MongoDB), a Cloudinary account, and a Mapbox access token.

```bash
git clone https://github.com/Coscc3506finalproject/Major-project.git
cd Major-project
npm install
cp .env.example .env        # then fill in your own keys
node app.js                 # http://localhost:8080
```

Environment variables (see `.env.example`): `ATLASDB_URL`, `SECRET`, `CLOUD_NAME`, `CLOUDINARY_KEY`, `CLOUDINARY_SECRET`, `Mapbox_Token`.

## Deployment

The application is deployed on **Render** as a Node web service. The entry point is `app.js`; `package.json` has no `start` script, so the Render start command runs `node app.js`. Node 22 is pinned in `package.json` "engines", at https://major-project-lty1.onrender.com. The environment variables listed above are set in the Render dashboard, and the database runs on **MongoDB Atlas**. Render's free plan puts the app to sleep when it is idle, so the first request after a while can take about a minute.

The live site currently matches the application code in this repository. It does not yet include the updated frontend described in sections 2.5 and 3.6 (for example, it still shows "Airbnb your home" and the unused search box).
