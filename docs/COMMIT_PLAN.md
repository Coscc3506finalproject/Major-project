# Commit Plan: who pushes what

Both of us push to the shared repo (`Coscc3506finalproject`) from our own local copies.
Each commit carries the author's own name and email (`git config user.name` / `user.email`),
so the history shows who did what. That is what the report's "individual contributions" section points to.

**S** = Siddharth (backend) · **A** = Aaryan (frontend)

## Ground rules (avoid conflicts)
1. **Before starting any task:** `git pull --rebase origin main`
2. **Before pushing:** `git pull --rebase origin main`, then `git push`
3. One task = one commit. Use the commit message given below so the history reads cleanly.
4. Where a step says **"wait for"**, the other person's commit touches the same file. Pull it first.
5. Only commit work you actually did, on the day you did it.

---

## Phase 0: Setup (Day 1)

| # | Who | Commit message | Files | Wait for |
|---|-----|----------------|-------|----------|
| 1 | S | `Move project to shared course repository and add submission plan` | push existing history + `docs/SUBMISSION_PLAN.md`, `docs/COMMIT_PLAN.md` | - |
| 2 | A | `Update README with team members and local setup steps` | `README.md` | #1 |
| 3 | A | `Add docs folder structure for final deliverables` | `docs/diagrams/`, `docs/wireframes/`, `docs/screenshots/` (`.gitkeep` files) | #1 |

## Phase 1: Code fixes before the demo (Days 1-3)

| # | Who | Commit message | Files | Wait for |
|---|-----|----------------|-------|----------|
| 4 | S | `Remove test user route and per-request debug logging` | `app.js` | #1 |
| 5 | S | `Fix review timestamp default so each review gets its own date` | `models/review.js` | - |
| 6 | S | `Handle missing image and empty geocode result when creating listing` | `controllers/listings.js` | - |
| 7 | S | `Re-geocode listing location on update so map pin moves` | `controllers/listings.js` | #6 |
| 8 | S | `Guard owner/author checks against missing records; generic login message` | `middleware.js` | - |
| 9 | S | `Add .env.example documenting required environment variables` | `.env.example` | - |
| 10 | A | `Show resized image preview on edit listing form` | `controllers/listings.js` (`renderEditForm` only), `views/listings/edit.ejs` | **#7** |
| 11 | A | `Require image and show validation feedback on new listing form` | `views/listings/new.ejs`, `public/js/script.js` | - |
| 12 | A | `UI polish: responsive fixes found during testing` | `public/css/style.css`, `views/...` as needed | - |

## Phase 2: Requirements and Design docs (Days 3-6)

| # | Who | Commit message | Files | Wait for |
|---|-----|----------------|-------|----------|
| 13 | S | `Docs: project report overview, scope, business value, SE model, tools` | `docs/01-project-report.md` | - |
| 14 | S | `Docs: functional and non-functional requirements` | `docs/02-requirements.md` | - |
| 15 | S | `Docs: use case diagram` | `docs/diagrams/use-case.puml` + `.png`, link in `02-requirements.md` | #14 |
| 16 | A | `Docs: activity diagrams for signup/login and create listing` | `docs/diagrams/activity-auth.*`, `activity-create-listing.*`, section in `02-requirements.md` | **#15** |
| 17 | A | `Docs: activity diagrams for reviews and edit/delete listing` | `docs/diagrams/activity-review.*`, `activity-edit-delete.*`, `02-requirements.md` | #16 |
| 18 | S | `Docs: architecture, components, dependencies and data flow` | `docs/03-design.md`, `docs/diagrams/architecture.*` | - |
| 19 | S | `Docs: UML class diagram` | `docs/diagrams/class-diagram.*`, link in `03-design.md` | #18 |
| 20 | A | `Docs: UI wireframes for listings, show, forms and auth pages` | `docs/wireframes/*.png`, section in `03-design.md` | **#19** |

## Phase 3: Gantt, user guide, codebase (Days 6-8)

| # | Who | Commit message | Files | Wait for |
|---|-----|----------------|-------|----------|
| 21 | A | `Docs: project Gantt chart with tasks, owners and dependencies` | `docs/04-gantt.md`, `docs/diagrams/gantt.png` | - |
| 22 | A | `Docs: user guide with screenshots` | `docs/07-user-guide.md`, `docs/screenshots/*.png` | Phase 1 done (screenshots of the fixed app) |
| 23 | S | `Docs: codebase section with repo link, structure and run steps` | `docs/06-codebase.md` | - |
| 24 | S | `Docs: Siddharth role and contribution` | `docs/01-project-report.md` (own paragraph) | #13 |
| 25 | A | `Docs: Aaryan role and contribution` | `docs/01-project-report.md` (own paragraph) | **#24** |

## Phase 4: Demo, deploy, final PDF (Days 8-10)

| # | Who | Commit message | Files | Wait for |
|---|-----|----------------|-------|----------|
| 26 | S | `Verify Render deployment and fix any production config issues` | as needed | Phase 1 |
| - | Both | *(record the narrated demo together: no commit)* | - | #26 |
| 27 | A | `Docs: add demo video Google Drive link` | `docs/05-demo-video.md` | recording |
| 28 | S | `Add final combined submission PDF` | `docs/Wanderlust_Final_Submission.pdf` | everything above |
| 29 | S | tag the release: `git tag -a v1.0 -m "Final submission"` then `git push --tags` | - | #28 |

---

**Totals:** Siddharth 17 commits (backend fixes, report body, requirements, design, codebase, final PDF), Aaryan 12 commits (UI fixes, README, activity diagrams, wireframes, Gantt, user guide, video link). This matches the roles in the proposal.

## If a push is rejected
```
git pull --rebase origin main
# if there's a conflict: edit the file, then
git add <file>
git rebase --continue
git push
```
