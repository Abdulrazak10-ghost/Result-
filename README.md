# UUCC Report Card Maker

A mobile-first, static report-card generator built with plain HTML, CSS and JavaScript. It has no build step and stores report cards in the current browser using `localStorage`.

## Files

- `index.html` — app screens and report-card template
- `style.css` — responsive interface, report-card styling and A4 print rules
- `app.js` — calculations, editing, storage, backup and export logic
- `manifest.json`, `sw.js`, `icon.svg` — installable/offline PWA support

## Run locally

1. Download or clone this folder.
2. Open `index.html` in a modern browser.
3. For service-worker/offline testing, use a local static server (service workers do not run from `file://`). For example, in the project folder run `python -m http.server 8000`, then visit `http://localhost:8000`.

The PNG export uses the pinned html2canvas 1.4.1 CDN build. The rest of the app works without a third-party library; printing to PDF is available through the browser's print dialog.

## Publish to GitHub

1. Sign in to GitHub and choose **New repository**.
2. Give it a name such as `uucc-report-card-maker`. Choose Public or Private, then create the repository.
3. In the new repository choose **Add file → Upload files**.
4. Upload all files in this folder, keeping them at the repository root (do not upload the containing folder as an extra nested directory).
5. Commit the upload to the `main` branch.

Alternatively, use Git:
```bash
git init
git add .
git commit -m "Create report card maker"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/uucc-report-card-maker.git
git push -u origin main
```

## Deploy on Vercel

1. Sign in to [Vercel](https://vercel.com/) and choose **Add New → Project**.
2. Import the GitHub repository. Authorize GitHub if prompted.
3. In Project Settings / Build and Output Settings, configure:
   - Framework Preset: **Other**
   - Build Command: **Override**, leave empty / no build command
   - Output Directory: **Override**, set to `.` (repository root)
   - Install Command: leave empty
4. Click **Deploy**. Vercel serves `index.html` as a static site.
5. Future pushes to the connected GitHub branch trigger a new deployment automatically.

## Test checklist

- [ ] Create a report card and enter student name, class, term and resumption date.
- [ ] Add subjects using quick-add chips and the custom Add subject button.
- [ ] Enter test and exam scores; confirm subject totals, grades and remarks update live.
- [ ] Confirm overall total, maximum score and percentage are correct.
- [ ] Try an out-of-range score and confirm a validation error appears.
- [ ] Save, reload the page, and reopen the saved report card.
- [ ] Edit, duplicate to the next student, and delete a saved result.
- [ ] Search by student name and filter by class and term.
- [ ] Open Class view and confirm percentage ranking.
- [ ] Export a JSON backup, then import it again.
- [ ] Print / Save as PDF and check that the report card fits A4.
- [ ] Install the PWA from the browser menu and test the app offline after its first successful load.

## Data and privacy

Report cards, saved school name, default subjects, settings and draft are stored locally in the browser. They are not uploaded to a server. Clearing browser site data can erase them, so export a JSON backup regularly. Import merges records by ID and replaces a matching record with the imported copy.

## Customising grades

Open **Settings** in the app to change the maximum Test/Exam scores, grade minimums and remark labels. The defaults are A 80–100 (Excellent), B 70–79 (Great), C 50–69 (Average), D 0–49 (Below Average).
