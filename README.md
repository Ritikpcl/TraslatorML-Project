# English to Hindi Translator

A React web app that translates English text into Hindi in one click, using the Text Translator API on RapidAPI.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Axios](https://img.shields.io/badge/Axios-1.5-5A29E4?logo=axios&logoColor=white)
![RapidAPI](https://img.shields.io/badge/API-RapidAPI-0055DA)

## Features

- Type or paste English text and translate it to Hindi
- Side-by-side layout: English input on the left, Hindi output on the right
- Calls the RapidAPI `text-translator2` `/translate` endpoint with Axios (`source_language=en`, `target_language=hi`)

## Tech stack

| Layer    | Tech |
|----------|------|
| Frontend | React 18.2, Create React App (react-scripts 5.0.1) |
| HTTP     | Axios 1.5 |
| API      | Text Translator (`text-translator2.p.rapidapi.com`) via RapidAPI |

## Project structure

```
TraslatorML-Project/
└── Client/                 # React app (Create React App)
    ├── public/
    └── src/
        ├── components/
        │   ├── NavBar/     # Page header
        │   ├── Main/       # Input, translate button, output
        │   └── Footer/
        ├── App.js
        └── index.js
```

## Getting started

### Prerequisites

- Node.js 16+ and npm
- A RapidAPI account subscribed to the **Text Translator** API (free tier available)

### Run locally

```bash
git clone https://github.com/Ritikpcl/TraslatorML-Project.git
cd TraslatorML-Project/Client
npm install
npm start            # http://localhost:3000
```

The API key is sent in the `X-RapidAPI-Key` header inside `src/components/Main/Main.js`. Use your own RapidAPI key there (recommended: read it from an environment variable such as `REACT_APP_RAPIDAPI_KEY` in a `.env` file, which Create React App exposes as `process.env.REACT_APP_RAPIDAPI_KEY`).

| Variable (recommended)   | Description |
|--------------------------|-------------|
| `REACT_APP_RAPIDAPI_KEY` | Your RapidAPI key for the Text Translator API |

Other scripts: `npm run build` (production build), `npm test`.

## Future improvements

- Move the API call behind a small backend so the API key is never shipped to the browser
- Add a language picker instead of a fixed English → Hindi pair
- Implement text-to-speech for the "Play Audio" button (currently a placeholder)

## Author

**Ritik Panchal** — [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
