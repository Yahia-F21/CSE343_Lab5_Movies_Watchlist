# Lab 5: Movies Watch List (React)

A React watchlist for films you have seen: add a movie, give it 1 to 5 stars, write a review, change both later, and watch the movie count and average rating update as you go.

![Demo of the watchlist](demo.gif)

[Watch the demo video (mp4)](demo.mp4)

## Features

- Add a movie with a title, a review and a rating from 1 to 5 stars.
- Two sample movies (Interstellar, The Batman) so the list is never empty on first run.
- Live stats in the header: number of movies and the average rating.
- Each card has its own review box and rating dropdown, and edits show up in the list immediately.
- Remove a movie with its Remove button.
- Empty state with a popcorn icon when the list runs out.
- The add form rejects an empty title.

## Stack

- React 19 with hooks (`useState`)
- Vite 8 as the dev server and bundler
- Plain CSS in `src/style.css`, no UI library
- Components: `App` (form, stats, list) and `MovieCard` (one movie), with props, list rendering and conditional rendering

## Run it

The app lives in the `movies-watch-list` folder:

```bash
cd movies-watch-list
npm install
npm run dev          # then open the URL Vite prints, http://localhost:5173/
```

Note: `npm run build` is currently mapped to `vite`, which starts the dev server. For a production build use `npx vite build` and serve the `dist` folder.

## Project structure

```
movies-watch-list/
├── index.html          entry HTML, mounts #root
├── src/main.jsx        React root
├── src/App.jsx         App + MovieCard components
└── src/style.css       all styling
```

## Screenshots

![The watchlist](screenshot-watchlist.png)

![A movie added from the form](screenshot-add-movie.png)
