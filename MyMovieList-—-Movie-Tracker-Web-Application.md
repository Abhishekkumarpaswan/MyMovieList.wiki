Welcome to the **MyMovieList** wiki!

This project is a web application that helps you manage and list movies you want to watch, are currently watching, or have already seen. Built primarily with JavaScript, CSS, and HTML, MyMovieList provides an easy-to-use interface to organize your movie interests.

---

## 📋 Table of Contents

- [About MyMovieList](#about-mymovielist)
- [Features](#features)
- [Getting Started](#getting-started)
- [Setup Instructions](#setup-instructions)
- [OMDb API Documentation](#omdb-api-documentation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## About MyMovieList

MyMovieList is designed to make movie tracking simple and enjoyable. Whether you’re a casual viewer or a film enthusiast, this app helps you keep your favorite titles organized and discover new movies to watch.

---

## Features

- Add, edit, and delete movies from your list
- Mark movies as watched, currently watching, or want to watch
- Search and filter your movie list
- Responsive design for desktop and mobile
- Integration with [OMDb API](https://www.omdbapi.com/) to fetch movie data
- Built with JavaScript, CSS, and HTML

---

## Getting Started

To run MyMovieList locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Abhishekkumarpaswan/MyMovieList.git
   ```
2. **Navigate to the project folder:**
   ```bash
   cd MyMovieList
   ```
3. **Open `index.html` in your browser**  
   No build process is required—just open the file to get started!

---

## Setup Instructions

To use the full functionality of MyMovieList, including fetching movie details from the OMDb API, you need an OMDb API key.

### 1. Get an OMDb API Key

- Visit [OMDb API](https://www.omdbapi.com/apikey.aspx) and request a free API key by providing your email address.

### 2. Configure Your API Key

- Once you receive your API key, locate the part of the code where the OMDb API key is required (typically in a configuration file or at the top of your JavaScript file).
- Replace the placeholder with your actual API key. For example:
  ```javascript
  const OMDB_API_KEY = "your_actual_omdb_api_key_here";
  ```
- Save your changes.

### 3. Run the Application

- Open `index.html` in your browser.
- You should now be able to search for movies, and details will be fetched automatically from OMDb.

**Note:** If you do not set up your API key, movie search and details features may not work correctly.

---

## OMDb API Documentation

The [Open Movie Database (OMDb) API](https://www.omdbapi.com/) allows you to fetch movie information such as title, year, poster, plot, ratings, and more.

### Basic Usage

- **Base URL:** `https://www.omdbapi.com/`
- **Required Parameters:**
  - `apikey`: Your OMDb API key
  - `t`: Movie title (for single movie)
  - `s`: Search term (for searching multiple movies)
  - `i`: IMDb ID (for specific movie)
  - `type`: (optional) Type of result to return (movie, series, episode)
  - `y`: (optional) Year of release

#### Example: Search by Title

```url
https://www.omdbapi.com/?apikey=YOUR_API_KEY&t=Inception
```

#### Example: Search by Keyword

```url
https://www.omdbapi.com/?apikey=YOUR_API_KEY&s=Matrix
```

#### Example: Get by IMDb ID

```url
https://www.omdbapi.com/?apikey=YOUR_API_KEY&i=tt0133093
```

### Example API Response

```json
{
  "Title": "Inception",
  "Year": "2010",
  "Rated": "PG-13",
  "Released": "16 Jul 2010",
  "Runtime": "148 min",
  "Genre": "Action, Adventure, Sci-Fi",
  "Director": "Christopher Nolan",
  "Writer": "Christopher Nolan",
  "Actors": "Leonardo DiCaprio, Joseph Gordon-Levitt, Elliot Page",
  "Plot": "A thief who steals corporate secrets...",
  "Language": "English, Japanese, French",
  "Country": "United States, United Kingdom",
  "Awards": "Won 4 Oscars. 157 wins & 220 nominations total",
  "Poster": "https://m.media-amazon.com/images/...",
  "imdbRating": "8.8",
  ...
}
```

### More Information

See the full [OMDb API documentation](https://www.omdbapi.com/) for all available parameters and usage details.

---

## Usage

- Use the app’s interface to add movies, update their status, and browse your collection.
- Search and filter options make it easy to find titles in your list.

---

## Contributing

Contributions are welcome!  
If you’d like to improve the app or add new features, please open an issue or submit a pull request.

**Steps:**
1. Fork the repository
2. Create a new branch (`git checkout -b feature/YourFeature`)
3. Commit your changes
4. Push to your fork and submit a pull request

See [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md) for more details (if available).

---

## License

This project is licensed under the MIT License. See [LICENSE](../blob/main/LICENSE) for details.

---

## Contact

Created by [Abhishekkumarpaswan](https://github.com/Abhishekkumarpaswan)  
For questions or feedback, feel free to open an issue on GitHub.

---

_Thank you for using MyMovieList!_