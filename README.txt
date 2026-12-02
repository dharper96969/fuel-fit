FUEL & FIT - iPhone PWA package

Included:
- index.html: complete app
- manifest.json: app manifest
- sw.js: offline cache worker
- icon.svg: app icon

Important:
For a true iPhone Home Screen app install, the app must be hosted at an HTTPS URL.
The easiest no-code hosting route is GitHub Pages:
1. Create/sign into GitHub and make a new public repository named fuel-fit.
2. Upload the 4 files in this folder to the repository root.
3. Repository Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Wait for GitHub Pages to provide an HTTPS URL.
5. On iPhone, open that HTTPS URL in Safari, tap Share, choose Add to Home Screen,
   turn on Open as Web App if offered, then tap Add.

Data:
- Nutrition, drinks, activity, workouts, weight entries, goals are stored in local browser storage.
- Export JSON backup regularly from Settings. Import restores a saved backup.
- This build does not connect to Apple Health, a nutrition database, cloud sync, or accounts.
- Calories/macros and activity burn are manually entered estimates.
