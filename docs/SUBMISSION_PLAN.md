# COSC3506 Final Submission Plan: Wanderlust

Team: Siddharth Patel (backend), Aaryan Desai (frontend)
Repo: https://github.com/Coscc3506finalproject/Major-project (public).
Live app: https://major-project-lty1.onrender.com · Deadline: Saturday 12 December 2026, 11 PM

The final hand-in is **one PDF** with a separate section for each deliverable below.
Every section is written in this `docs/` folder.

## Folder layout

```
docs/
  SUBMISSION_PLAN.md        <- this file
  01-project-report.md
  02-requirements.md
  03-design.md
  04-gantt.md
  05-demo-video.md          <- Google Drive link only
  06-codebase.md            <- public GitHub link plus a short commit-history summary
  07-user-guide.md
  diagrams/                 <- PlantUML sources (.puml) plus exported .png and .svg files
  wireframes/
  screenshots/
  Wanderlust_Final_Submission.pdf   <- the final combined export
```

## Deliverable checklist

| # | Deliverable | What the outline requires | Owner | Done |
|---|-------------|---------------------------|-------|------|
| 1 | Project Report | Overview, scope, capabilities, business value; SE model (Agile/iterative) and **why**; tools/languages/frameworks; **each student's role and contribution** | Siddharth writes the main body; each person writes their own contribution paragraph | [ ] Body and Siddharth's part done; Aaryan's paragraph still a TODO |
| 2 | Requirements | Functional and non-functional requirements; **use case diagram(s)**; **UML activity diagrams** for the main processes | Siddharth: FRs/NFRs and use case diagram. Aaryan: activity diagrams | [x] |
| 3 | Design | Architecture (MVC: routes, controllers, models, views); components; dependencies (package.json plus Cloudinary, Mapbox, Atlas); data flow; **UI wireframes**; **UML class diagram** | Siddharth: architecture, class diagram, data flow, dependencies. Aaryan: wireframes | [x] |
| 4 | Gantt Chart | Tasks, **assignments**, **dependencies**, schedule | Aaryan | [x] |
| 5 | Demo Video | Narrated, **both of us speaking**, screen capture, end-user view. Upload to Google Drive and put the link in the PDF | Both (Aaryan edits) | [ ] |
| 6 | Codebase | Git repo and public link | Both | [ ] Repo public and section written; no release tag |
| 7 | User Documentation | How an end user uses the app, with screenshots | Aaryan | [x] |
| - | Final PDF | Combine sections 1 to 7 into one PDF, then check links and page breaks | Siddharth | [ ] |

### Diagrams needed (minimum)
- **Use case:** actors Guest, Registered User (Host/Reviewer), plus the external systems Cloudinary and Mapbox. Use cases: Browse listings, View listing and map, Sign up, Log in, Log out, Create listing (includes Upload image and Geocode location), Edit listing, Delete listing, Add review, Delete review.
- **Activity:** (1) Sign up / log in, (2) Create listing (login check, then form, Joi validation, Cloudinary upload, Mapbox geocode, save, flash), (3) Add / delete review with the author check, (4) Edit / delete listing with the owner check.
- **Class:** `User` (username, email, hash/salt via passport-local-mongoose), `Listing` (title, description, image{url, filename}, price, location, country, geometry, owner, reviews[]), `Review` (comment, rating 1 to 5, createdAt, author). Relationships: User 1 to * Listing (owner), Listing 1 to * Review (composition: reviews are deleted with the listing), User 1 to * Review (author). Optionally add the controller and middleware classes.
- **Wireframes:** All listings, Show listing (with map and reviews), New/Edit form, Login/Signup.

## Fix before recording the demo

These are bugs in the current code that will show up on camera or that a grader reading the code would notice. None are fixed in this repository yet. Most of the frontend items are fixed in the updated frontend, which isn't in this repository or on the live site yet.

- [ ] `app.js`: remove the `/fakeUser` test route. It creates a hard-coded account on a public URL.
- [ ] `app.js`: remove `console.log(res.locals)`, which runs on every request.
- [ ] `models/review.js`: `default: Date.now()` gives every review the server start time. Use `default: Date.now` (no parentheses).
- [ ] `controllers/listings.js` `updateListing`: re-geocode when the location changes. Otherwise the map keeps the old pin.
- [ ] `controllers/listings.js` `createListing`: handle a missing image (`req.file` undefined) and an empty geocode result. Both currently crash with a 500 error.
- [ ] `controllers/listings.js` `renderEditForm`: `OrignalImageUrl.replace(...)` result is discarded. Assign it so the preview thumbnail works.
- [ ] `middleware.js` `isOwner` / `isReviewAuthor`: guard against a listing or review that is not found (null), and make the `isLoggedIn` flash message generic (it always says "to create a listing").
- [ ] `views/listings/show.ejs`: the review Delete button sits in a stray empty `<form>`. Browsers ignore the nested form, so the button still submits the DELETE form and deleting works on the live site, but the markup is invalid. Put the button inside the `?_method=DELETE` form, and show it only to the review's author.
- [ ] `views/listings/show.ejs`: `<%- JSON.stringify(listing) %>` inside `<script>` allows script injection (XSS) through a listing's text. Pass only the coordinates and location, escaped.
- [ ] `views/listings/show.ejs`: `listing.owner._id.equals(...)` crashes when a listing has no owner.
- [ ] `views/listings/edit.ejs`: the image input is `required`, which forces a new photo on every edit. Remove `required`.
- [ ] `views/includes/navbar.ejs`: remove the leftover search bar (search was removed from scope), and rename "Airbnb your home" to "List your home" (the docs use this name, and it avoids another company's brand).
- [ ] `views/Users/signup.ejs`: missing closing `</form>` tag.
- [ ] Re-test the deployed Render site end to end before recording.

## Scope differences from the proposal (state these in the report)
- [x] Search/filter was in the proposal and was **removed**. Explained in 1.2 of the report.
- [x] Development moved to the shared `Coscc3506finalproject` account named in the proposal. The full repository link is in the cover page and sections 1 and 6.

## Commit rules for the rest of the project
- The repo lives on the shared account, but **each commit must carry its author's own name and email**. Git records the author from your local config, not from the account you push with:
  `git config user.name "Aaryan Desai"` and `git config user.email "<Aaryan's email>"` (Siddharth does the same with his own details).
  Even better: the shared account adds both personal GitHub accounts as collaborators (repo Settings → Collaborators), so each of us pushes as ourselves.
- Commit small and often: one diagram, one section, or one fix per commit, with clear messages.
- Use the real current dates. Don't rewrite history.
