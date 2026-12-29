# Page Turner — Book Finder

A responsive book discovery page that searches the free Open Library catalogue and displays book covers, titles, authors and first publication years.

**Live demo:** Add your GitHub Pages or Netlify URL here after deployment.

![Page Turner screenshot](screenshot.png)

## Features

- Search books by title, author or subject using the Open Library Search API
- Book cards with cover images, title, authors and first publication year
- Sort results by best match, newest, oldest or title
- Filter results by a publication-year range without making another API request
- Loading, no-results and clear error states, with a Try again action
- Cancels an older request when a new search starts
- Responsive layout and lazy-loaded cover images
- Demo mode for testing without the live API: `?demo`, `?demo=slow` and `?demo=fail`

## Tech stack

HTML5 · CSS3 · JavaScript (ES modules) · Fetch API · Open Library API

## Run locally

Node.js 20 or newer is required for the included local server and test program. No npm packages are needed.

1. Open the `starter` folder in a terminal.
2. Run `node serve.mjs`.
3. Visit `http://localhost:8080`.
4. Try `http://localhost:8080/?demo` for sample results.

## Tests

Run `node check.mjs` in the `starter` folder. All 21 supplied checks pass.

## What I learned

I learned how to request data from a public API using `fetch()` and `async/await`, and how to read JSON responses safely. I also practised sorting and filtering data, handling loading and error states, and cancelling an earlier request when a new search starts.

## Credits

Book search data and cover images are provided by [Open Library](https://openlibrary.org/).
