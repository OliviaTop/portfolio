# Portfolio

Personal site for [Olivia](https://github.com/OliviaTop): applied AI
engineering, evaluation, and an engineering log.

Static HTML, CSS, and a few lines of JavaScript. No build step. Deployed with
GitHub Pages at <https://olivatop.github.io/portfolio/>.

## Structure

- `index.html` — page content
- `styles.css` — layout and typography
- `app.js` — footer year only; the page works without it

## Preview locally

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Content rules

- Publish a project card only when it has a real user, a problem statement, and
  evidence (demo, evaluation result, or a clearly marked "in progress" state).
- Never invent users, metrics, employers, or outcomes.
- Update the log after a milestone, not after every tutorial.
- Test the page at phone width before pushing.
