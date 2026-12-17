# Movies

A movie watchlist app built with React. Search for a movie, add it to your watchlist, and move it to Watched when you have seen it.

Live demo: https://movies-nu-puce.vercel.app

![Movie search in the deployed app, with Interstellar results and buttons for the watchlist and watched list](docs/movie-search.png)

*Actual browser capture of search results from the deployed app.*

## Features

- Search movies by title (OMDb API)
- Watchlist and Watched pages
- Add and remove movies, move between lists
- React Context for state

## Tech stack

React 18, React Router, Axios, Create React App, Font Awesome.

## Run locally

```bash
git clone https://github.com/mahmoudYousssef/movies.git
cd movies
npm ci
npm start
```

Open http://localhost:3000. Build for production with `npm run build`.

The search uses the OMDb API. If you fork this, replace the API key in `src/components/Add.js` with your own from https://www.omdbapi.com/apikey.aspx.

## Architecture decisions

- React Router gives search, Watchlist and Watched their own URLs. Search reads movie information from OMDb; it does not write to an app server.
- Context shares the two lists across pages. A reducer handles adding, moving and removing titles so each view uses the same transitions.
- `localStorage` keeps both lists in the same browser after refresh. There are no accounts or cross-device sync.

## Folder structure

```
src/
  components/   Header, Add, Watchlist, Watched, MovieCard, ResultCard
  components/context/   global state
  App.js
```
