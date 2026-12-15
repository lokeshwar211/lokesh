# FarmTree Assist

A responsive, mobile-friendly farming record app built with plain HTML, CSS and JavaScript.

## Features
- Dashboard with tree-check and reminder counts
- Photo selection and preview
- Save tree observations (crop/tree, symptom, notes and optional photo)
- Recent cases stored in browser local storage
- Delete saved cases
- Care reminder checklist
- Safety guidance explaining that photo observations are not a diagnosis

## Run locally
Open `index.html` in a browser, or use VS Code Live Server.

## Deploy to Netlify
1. Extract the ZIP.
2. Upload the `farmtree-assist` folder to a new GitHub repository, or add these files to your existing repository.
3. In Netlify, choose **Add new site → Import an existing project**.
4. Connect GitHub and select the repository.
5. Set **Build command** to blank and **Publish directory** to `.` (the repository root).
6. Deploy.

No build step is required. This is a front-end prototype. Records are saved in the current browser only; there is no cloud database, login, weather API or real AI plant diagnosis yet.
