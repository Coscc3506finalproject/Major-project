# 6. Development Codebase

**Public repository:** <!-- TODO: https://github.com/Coscc3506finalproject/<repo-name> -->
**Live application:** <!-- TODO: Render URL -->
**Final release tag:** `v1.0`

## Version Control

The project is stored in a Git repository on GitHub. Both team members commit from their own machines under their own names, so the history shows who made each change. Work was committed in small increments: one feature, fix or document section per commit.

Development started in a personal repository (`Sidd1223/major-project`) and moved to the shared course repository with its full history kept.

<!-- TODO before submitting: paste the output of
     git shortlog -sn
and a few lines of
     git log --oneline
to show commits from both members. -->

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
git clone <repository URL>
cd <repo-name>
npm install
cp .env.example .env        # then fill in your own keys
node app.js                 # http://localhost:8080
```

Environment variables (see `.env.example`): `ATLASDB_URL`, `SECRET`, `CLOUD_NAME`, `CLOUDINARY_KEY`, `CLOUDINARY_SECRET`, `Mapbox_Token`.

## Deployment

The application is deployed on **Render** as a Node web service (start command `node app.js`). The same environment variables are set in the Render dashboard, and the database runs on **MongoDB Atlas**.
