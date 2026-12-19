# News Aggregator App

A responsive news aggregator web application built with vanilla **HTML**, **CSS**, and **JavaScript** (Fetch API) that retrieves real-time headlines using the **NewsAPI**. Browse news by category, search any topic, and open full articles in a new tab.

## Live Demo
- **GitHub Pages:** [https://vermavishal28112004.github.io/news-aggregator-app/](https://vermavishal28112004.github.io/news-aggregator-app/)

> **Note:** NewsAPI's free developer plan only allows requests from `localhost` / `127.0.0.1`. On the live GitHub Pages URL, the app interface and styling will load, while live news cards require running the project locally with your own API key.

## Features
- **Category Filtering:** Quickly browse headlines across categories (IPL, Finance, Politics)[cite: 5].
- **Keyword Search:** Search for live news articles on any topic using the search bar[cite: 5].
- **Card-Based Layout:** Clean, responsive article cards displaying thumbnails, headlines, source, publish date, and descriptions.
- **Direct Article Links:** Click any news card to read the full story in a new browser tab.

## Tech Stack
- **HTML5** – Structure and semantic markup (`<template>` for dynamic news cards)
- **CSS3** – Styling, Flexbox layout, and responsive card design
- **JavaScript (ES6+)** – DOM manipulation and asynchronous data fetching via Fetch API
- **NewsAPI** – Live news data source

## Project Structure
```text
news-aggregator-app/
├── assets/
│   └── logo.png        # App logo
├── index.html          # Main HTML page and card template
├── script.js           # NewsAPI integration, search & category logic
├── style.css           # Stylesheet and layout rules
└── README.md           # Project documentation
```

## How to Run Locally
1. **Replace `YOUR_API_KEY_HERE` in `script.js` with your free API key from [newsapi.org](https://newsapi.org/).**
2. **Open `index.html` using VS Code Live Server.**

