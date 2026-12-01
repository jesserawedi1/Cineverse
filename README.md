# 🎬 Cineverse

Cineverse is a movie discovery web app built with **React** and **Vite**. Browse popular movies, search for any title, watch trailers, and save your favorites. Movie data comes from the [TMDB API](https://www.themoviedb.org/documentation/api).

## ✨ Features

- 🔥 **Popular movies** on the home page
- 🔍 **Search** for any movie by title
- 🎞️ **Movie details** page with release date, runtime, rating, genres and overview
- ▶️ **Embedded YouTube trailer** on each movie page
- ❤️ **Favorites** list, saved in the browser with `localStorage` so it persists after refresh
- ⚡ Fast development and build with Vite

## 🛠️ Tech Stack

| Area | Technology |
| --- | --- |
| UI library | React 19 |
| Routing | React Router 7 |
| Build tool | Vite |
| State management | React Context API |
| Data source | TMDB API |
| Linting | ESLint |
| Styling | Plain CSS |

## 📁 Project Structure

```
Cineverse/
└── frontend/
    ├── public/
    └── src/
        ├── components/     # Navbar, Moviecard
        ├── contexts/       # MovieContext (favorites state)
        ├── css/            # Stylesheets for each component/page
        ├── pages/          # Home, Favorites, MovieDetails
        ├── services/       # api.js (TMDB requests)
        ├── App.jsx
        └── main.jsx
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- npm
- A free TMDB API key (see below)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Cineverse.git
cd Cineverse/frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Add your TMDB API key

1. Create a free account at [themoviedb.org](https://www.themoviedb.org/).
2. Go to **Settings → API** and request an API key.
3. Open `src/services/api.js` and set your key:

```js
const API_KEY = "YOUR_TMDB_API_KEY";
```

> ⚠️ Never commit a real API key to a public repository.

### 4. Run the app

```bash
npm run dev
```

Then open the local URL shown in the terminal (usually `http://localhost:5173`).

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## 🧭 Pages

| Route | Page |
| --- | --- |
| `/` | Home: popular movies and search |
| `/movie/:id` | Movie details and trailer |
| `/favorites` | Your saved favorite movies |

## 🔮 Future Improvements

- Pagination / infinite scroll
- Genre filters and sorting
- Loading skeletons and better error states
- Responsive polish for small screens
- Deploy to Vercel or Netlify

## 🙏 Acknowledgements

This product uses the TMDB API but is not endorsed or certified by TMDB.

## 📄 License

This project is open source. Add a license of your choice (for example, MIT) in a `LICENSE` file.
