# Attendly

A lightweight, responsive attendance tracker that helps students record classes, monitor attendance percentages, and estimate how many upcoming classes they can miss while staying above their required attendance target.

## Features

- **Subject-wise tracking:** Add subjects and record each class as present or absent.
- **Custom attendance target:** Set the minimum required attendance percentage (75% by default).
- **Skip allowance:** See how many additional classes can be missed for each subject while maintaining the target.
- **Overall dashboard:** View overall attendance, subjects tracked, classes attended and missed, and total attended class time.
- **Saved data preview:** View your locally saved attendance records in a table.
- **Export your data:** Download attendance records as CSV or JSON.
- **Responsive interface:** Works on desktop and mobile browsers.
- **Legacy data migration:** Attempts to migrate records from the earlier `attendlySubjects` browser-storage key.

## Run locally

No build tools, package installation, or backend are required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Add your subjects, set your attendance target, and start recording classes.

## Deploy with GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and the `/(root)` folder, then save.
5. Open the Pages URL shown on that screen after deployment completes.

## Data and privacy

Attendly stores subject names, class durations, attendance counts, and the attendance target in your browser's `localStorage`. The app does not send attendance records to a server. Data is kept separately by the browser and device, so it will not automatically sync between devices or browsers.

Use **Download CSV** or **Download JSON** in the app to keep a backup of your records. Clearing the browser's site data can remove locally stored records.

## Built with

- HTML
- CSS
- Vanilla JavaScript
- Browser `localStorage` and Blob APIs for local saving and exports

## Repository

https://github.com/ayushbdmos69/attendly
