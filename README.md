# Full Stack Open exercises

My solutions for [Full Stack Open](https://fullstackopen.com/), parts 0 through 5. The work is the University of Helsinki course: React in the browser, then Node, Express, and MongoDB on the server.

The notes app linked from this repo: https://full-stack-1-isw6.onrender.com

## What is where

| Folder | Course part | What is in it |
|---|---|---|
| `OSA0` | Part 0 | Notes on single-page apps and a new-note diagram |
| `OSA1` | Part 1 | React exercises `1.1`–`1.14` |
| `OSA2` | Part 2 | Exercises `2.1`–`2.20` |
| `OSA3` | Part 3 | Notes API in `OSA3/3.22/backendfs` (Express, MongoDB, Mongoose) |
| `OSA4` | Part 4 | Blog API, helper functions, and API tests in `OSA4/4.15-4.23` |
| `OSA5` | Part 5 | Notes UI in `OSA5/5.5-5.12/frontendFS` (React, Vite) |

## Run the notes API

From `OSA3/3.22/backendfs`:

```bash
npm install
npm run dev
```

The server reads its MongoDB address from a `.env` file in that folder. That file is not in git. `npm start` runs it without nodemon.

## Run the notes UI

From `OSA5/5.5-5.12/frontendFS`:

```bash
npm install
npm run dev
```

`npm run server` starts the course json-server on port 3001. `npm run build` writes the static files.

## Blog API

`OSA4/4.15-4.23` is the part 4 blog backend: `app.js`, Mongoose models, and `blogs-api.test.js`. Install dependencies in that folder and run the test script in its `package.json`.
