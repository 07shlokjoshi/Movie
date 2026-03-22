🎬 Movie Watchlist App

A modern movie discovery and watchlist web application that allows users to search movies in real time and save them to a personal watchlist. The app integrates external movie APIs to fetch movie details and provides a clean streaming-platform style UI.

📌 Project Overview

The Movie Watchlist App helps users:

Search for movies instantly.
View movie details such as poster, title, year, and ratings.
Save movies to a watchlist.
Remove movies from the watchlist anytime.
Quickly decide what to watch next.

The application uses a dark streaming-style UI similar to platforms like Disney+ or HBO Max.

🚀 Features
1. Live Movie Search
Fetches movie results from the OMDb API.
Search results update dynamically while typing or on search click.
Displays:
Movie Poster
Title
Release Year
Type (movie/series)
2. Watchlist Toggle
Each movie card includes an Add / Remove Watchlist button.
Movies can be saved locally (LocalStorage recommended).
Updates UI instantly when toggled.
3. Sticky Watchlist Sidebar
Sidebar remains visible while searching.
Displays saved movies.
Allows quick removal from watchlist.
4. Empty States

User-friendly UI when:

No movies match the search query.
Watchlist is empty.

Examples:

"No movies found. Try another search."
"Your watchlist is empty."
5. Optional Challenge — Random Movie Night 🎲
Randomly selects one movie from the saved watchlist.
Helps users decide what to watch.
🧠 APIs Used
OMDb API (Primary Search)

Used for searching movies and retrieving basic movie information.

https://www.omdbapi.com/

Example request:

https://www.omdbapi.com/?apikey=YOUR_API_KEY&s=batman
TMDB API (Optional Enhancements)

Used for richer data like:

Ratings
Genres
Backdrops
Cast

https://developer.themoviedb.org/docs/getting-started

Watchmode API (Streaming Availability)

Used to show where a movie is available to stream.

https://api.watchmode.com/

🏗️ Project Structure
movie-watchlist/
│
├── index.html
├── style.css
├── script.js
│
├── assets/
│   ├── icons
│   └── images
│
└── README.md
