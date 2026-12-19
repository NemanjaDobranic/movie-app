# Movie App

A **React Native** app for browsing movies and TV shows, powered by [The Movie Database (TMDb)](https://developer.themoviedb.org/docs) API.

## Features

### Home and catalogs

A slider of upcoming titles on top, followed by horizontal lists of popular movies, popular TV shows, family movies and documentaries.

<p align="center">
    <img src="./assets/screenshots/main.png" width="22%"/>
    <img src="./assets/screenshots/catalogs.png" width="22%"/>
</p>

### Search

Search movies or TV shows by title.

<p align="center">
    <img src="./assets/screenshots/search.png" width="22%"/>
</p>

### Movie details

Poster, genres, star rating, overview and release date.

<p align="center">
    <img src="./assets/screenshots/movie_details.png" width="22%"/>
</p>

### Video player

The play button opens a full-screen player with controls that works in portrait and landscape.

<p align="center">
    <img src="./assets/screenshots/video.png" width="22%"/>
</p>

## Tech stack

| Area | Tools |
|---|---|
| App | React Native 0.70, React 18 |
| Navigation | React Navigation 6 (native stack) |
| Data | Axios, TMDb REST API |
| Media | `react-native-video`, `react-native-video-controls`, `react-native-image-slider-box` |
| UI | `react-native-ratings`, `react-native-vector-icons` |

## Project structure

```
screens/      Home, Detail, Search
components/   Card, List, Navbar, MainNavigation, PlayButton, Video, Error
services/     TMDb API calls
themes/       Colors
```

## Getting started

You need a working [React Native environment](https://reactnative.dev/docs/environment-setup) for Android or iOS.

```bash
git clone https://github.com/NemanjaDobranic/movie-app.git
cd movie-app
npm install
```

React Native 0.70 removed `ViewPropTypes`, which some of the libraries still use. The repository includes a patch for that. Apply it once after installing:

```bash
npx patch-package
```

Get an API key from [TMDb](https://developer.themoviedb.org/docs) and set it as `apiKey` in `services/services.js`.

Run the app:

```bash
npm start
```

```bash
npm run android
```

```bash
npm run ios
```

## License

This project is licensed under the [MIT License](https://opensource.org/license/mit/).
