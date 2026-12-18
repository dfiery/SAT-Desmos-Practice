# Desmos SAT Practice

One site with two tabs:

- **Student Drills** (`drills.html`): 24 SAT Math questions in three levels, built around solving with Desmos. Students make a results code when they finish.
- **Teacher Dashboard** (`dashboard.html`): paste students' results codes to see a class heatmap, level scores, pacing, and which Desmos moves to reteach.

Open `index.html` to use both. It's plain HTML with no build step, so it can be hosted on GitHub Pages (Settings → Pages → deploy from the `main` branch, root folder).

Student progress and the teacher's class list are saved in each person's own browser (localStorage). Nothing is sent to a server.
