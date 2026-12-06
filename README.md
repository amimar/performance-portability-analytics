# Performance Portability Analytics — GitHub Pages release

Release: v39 (initial public test deployment, December 2026)

## Website

The application is a static HTML/JavaScript application. `index.html` is the
website entry point, and `.nojekyll` tells GitHub Pages to serve it directly.

No server, database, build step, or paid hosting is required.

## Publish with GitHub Pages

1. Create a PUBLIC GitHub repository, suggested name:
   `performance-portability-analytics`.
2. In the repository choose "Add file" > "Upload files".
3. Upload `index.html`, `.nojekyll`, and this `README.md` to the TOP LEVEL
   of the repository (not inside a subfolder).
4. Commit the files to the `main` branch.
5. Open Settings > Pages.
6. Under "Build and deployment" choose
   Source: "Deploy from a branch"
   Branch: `main`
   Folder: `/(root)`
   and save.
7. GitHub should display a link like:
   https://YOUR-GITHUB-USERNAME.github.io/performance-portability-analytics/

## Supported features

- Bar chart, heatmap, bubble scatterplot and EPD ranking
- Load Excel workbook with A1 application, C1 efficiency type,
  F1 ranking title, B2+ hardware platforms, A3+ programming models
- PDF, EPS and R script exports from supported chart views
- Enlarged plot view, manual bubble positioning, automatic layout adjustments

## Important notes

- Excel reading uses SheetJS loaded from a CDN. An internet connection is
  required for Excel parsing. The rest of the application is mostly client-side.
- Data uploaded to the app is parsed locally in the browser by the current code.
  There is no data-upload server implemented in this release.
- Site contents are PUBLIC with a GitHub Free repository.
  Do not commit private research datasets, credentials, or confidential files.
- This is an early research software release. It is not a finished product.
- Keep the previous v39 backup ZIP privately on your PC.

## Upgrading later

Replace `index.html` in the repository with the newly approved application
source; commit the change. GitHub Pages will publish the update.

For detailed docs: https://docs.github.com/en/pages
