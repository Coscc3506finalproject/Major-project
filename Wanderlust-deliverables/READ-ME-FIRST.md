# Wanderlust deliverables: please review

Hi Siddharth, these are the diagrams and docs for our final PDF. Nothing here is on GitHub yet. We'll push it all to main in one PR once we both agree it's right.

This folder is laid out the same as the repo's `docs/` folder, so the images show up when you open the `.md` files in VS Code (Ctrl+Shift+V) or on GitHub. Each diagram comes as a `.png` (for the PDF) and an `.svg` (the same picture as a vector, sharp at any zoom).

## What's inside

| File / folder | What it is | PDF section |
|---|---|---|
| `diagrams/use-case` | Use case diagram | 2 Requirements |
| `diagrams/activity-*` (4) | Activity diagrams: sign up/login, create listing, reviews, edit/delete | 2 Requirements |
| `02-activity-section.md` | Text for section 2.5 (a description under each activity diagram) | 2 Requirements |
| `diagrams/architecture` | System architecture | 3 Design |
| `diagrams/class-diagram` | UML class diagram | 3 Design |
| `diagrams/sequence-create-listing` | Data flow for creating a listing | 3 Design |
| `wireframes/` (4) | All listings, listing page, new/edit form, sign up/login | 3 Design |
| `diagrams/gantt` + `04-gantt.md` | Gantt chart, task table, milestones, critical path, work split | 4 Gantt |
| `07-user-guide.md` + `screenshots/` (12) | User guide with screenshots from the live Render site | 7 User documentation |

## Please check

1. **Your 4 diagrams** (use case, architecture, class, sequence). They're drawn from your `.puml` files and checked against the code. They use the same file names your 02/03 docs already link to. One change from your `use-case.puml`: the «extend» arrow now goes from *Upload image* to *Edit own listing*. That's the correct UML direction, and it matches your sentence "Editing a listing may extend to uploading a new image".
2. **Gantt.** Are your tasks, dates and the work split right?
3. **Section 2.5.** Please replace the 2.5 section in your `02-requirements.md` with `02-activity-section.md`. Your current caption points to `diagrams/activity-*.puml` files, which don't exist.
4. **User guide.** It describes the live site exactly as it looks now (Airbnb your home, Add, Edit button, the Sign In page's "Sign Up" button), to match the screenshots and the live link.

## Aaryan's part of section 1.7: please paste into `01-project-report.md`

Replace the TODO line under **Aaryan Desai: Frontend** with this:

```markdown
**Role:** user interface, client-side behaviour and the design documents.

**Contributions:**

- **Page layout and shared parts:** built the base layout (`views/layouts/boilerplate.ejs`), the navbar, footer and flash-message partials (`views/includes/`) and the error page (`views/error.ejs`).
- **Listing pages:** the all-listings page with the category icons and the "Display total after taxes" switch, the listing page with reviews and the map, and the create and edit forms (`views/listings/`).
- **Sign up and login pages** (`views/Users/`).
- **Styling:** the main stylesheet and the star-rating styles (`public/css/style.css`, `public/css/rating.css`), including the responsive layout for phones.
- **Client-side validation:** Bootstrap form validation on every form, plus a file-type and size check and a photo preview on the new and edit forms (`public/js/script.js`).
- **Map display:** the Mapbox GL JS map with a marker and popup on the listing page (`public/js/map.js`).
- **Fixes after testing:** removed the unused search bar, renamed the "Airbnb your home" link, fixed the login button text and the review delete button, and made the photo optional on the edit form with a smaller preview (including a small change to `renderEditForm` in `controllers/listings.js`).
- **Documentation:** the activity diagrams, wireframes, Gantt chart, user guide and screenshots, and the README with the local setup steps.
```

## Still to do on your side

- Add your docs (01, 02, 03, 06) to the new repo (aaryann11/COSC-3506-SE-Final-Project). Pull the latest main first.
- Fill in the TODOs: repo URL, live URL, why search was dropped, and the commit history in 06.
- In 01: commit `952d2e1` doesn't exist in the new repo (the search bar removal is now `636bd0c`). Section 1.5 says "Weeks 1–10", but the Gantt runs 25 Nov to 12 Dec.

Then together: record the narrated demo video and put everything into one PDF before Sat 12 Dec, 11 PM.
