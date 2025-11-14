
# React Quiz App (Vanilla React + Babel)

This is a simple Quiz application built with React (via CDN) and plain JavaScript using Babel in-browser.  
It is intentionally dependency-free so you can open `index.html` directly in a browser and run the app without installing Node or npm.

## Files
- `index.html` — Main single-page app (uses React + ReactDOM + Babel from CDN).
- `styles.css` — Simple styles for the app.
- `README.md` — This file.

## How to run
1. Unzip the package.
2. Open `index.html` in your browser (Chrome / Edge / Firefox).  
   - If your browser blocks local modules due to security, you can run a simple static server:
     - Python 3: `python -m http.server 8000` then visit `http://localhost:8000`
3. The quiz runs immediately. You can edit the `QUESTIONS` array inside `index.html` to add or change questions.

## Features
- Multiple-choice questions
- Select answers and navigate with Previous / Next
- Submit to see score and review answers
- Shuffle questions
- Timer (5 minutes) — auto-submits on timeout

## Customize
Open `index.html` and edit the `QUESTIONS` array near the top of the script to change questions and answers. Each question object:
```js
{
  id: 1,
  question: "Text",
  options: ["A", "B", "C"],
  answer: 0 // index of correct option
}
```

Enjoy! 🚀
