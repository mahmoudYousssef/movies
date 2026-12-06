# Movies

A movie watchlist app built with React. Search for a movie, add it to your watchlist, and move it to Watched when you have seen it.

Live demo: https://movies-nu-puce.vercel.app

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
npm install
npm start
```

Open http://localhost:3000. Build for production with `npm run build`.

The search uses the OMDb API. If you fork this, replace the API key in `src/components/Add.js` with your own from https://www.omdbapi.com/apikey.aspx.

## Folder structure

```
src/
  components/   Header, Add, Watchlist, Watched, MovieCard, ResultCard
  components/context/   global state
  App.js
```
