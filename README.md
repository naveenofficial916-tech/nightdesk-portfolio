# Night Desk Portfolio

An interactive 3D developer portfolio for **M. Naveenkumar**: a night-time desk you can explore.
Click the lamp, the monitor and the stack of books; pull the cord (top right) for the menu.

- Plain HTML, CSS and JavaScript. No build step, no npm install.
- 3D by [three.js](https://threejs.org) r128 (MIT licence), bundled in `assets/`.
- Fonts (Bricolage Grotesque, Newsreader, Mrs Saint Delafield) load from Google Fonts, so the first load needs internet.

## Run locally

Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000
    # then open http://localhost:8000

## Publish on GitHub Pages

    git init
    git add .
    git commit -m "Add Night Desk portfolio"
    git branch -M main
    git remote add origin https://github.com/<your-username>/<your-repo>.git
    git push -u origin main

Then on GitHub: **Settings -> Pages -> Build and deployment -> Deploy from a branch -> `main` / root -> Save**.
Your site will be live at `https://<your-username>.github.io/<your-repo>/` after a minute or two.

## Edit your content

All text lives in one object named `D` near the top of the `<script>` in `index.html`
(name, email, links, summary, skills, projects, certificates, journey).
Edit it there and the books, the monitor and the résumé preview all update.

## Notes

- Your email and phone number are written in `index.html`. If the repository is public, they are public too.
- Photos (profile, hackathon trophy) and the project illustrations are embedded inside `index.html`.
- Controls: click/drag on desktop, touch on mobile. The menu (cord) works on every screen size.
