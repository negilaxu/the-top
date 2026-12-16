# The Top

The Top is a static D3.js visualization comparing IMDb ratings and Metascores for a list of movies. The chart can be sorted by IMDb score, Metascore, year, title, or score difference.

## Data

Movie titles, years, IMDb ratings, and Metascores are preloaded in `js/data.js` for the chart.

## External dependencies

D3.js v7 and the Space Mono font are loaded from external CDNs, so an internet connection is needed for the chart and custom font.

## Run locally

From the project directory, start a local static server:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser. There is no build step or package installation.

## Project structure

```text
.
├── asset/
│   └── logo.svg       # Project logo
├── js/
│   ├── app.js         # D3 chart and sorting interactions
│   └── data.js        # Preloaded movie data
├── index.html         # Page structure and script loading
├── style.css          # Layout and chart styling
└── README.md
```
