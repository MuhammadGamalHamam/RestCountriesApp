# RestCountriesApp

> REST Countries explorer - browse countries, search, filter by region and view details, with a dark mode switch - a Frontend Mentor challenge built with HTML, CSS and JavaScript.

![HTML](https://img.shields.io/badge/HTML-Static-E34F26)
![CSS](https://img.shields.io/badge/CSS-Plain-1572B6)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

Built as a Frontend Mentor challenge solution: a countries explorer powered by the REST Countries API. It shows a card per country (flag, name, population, region, capital), with search by name, filter by region, a detail view with border countries, and a dark mode switch.

## Features

- Country cards: flag, name, Population, Region, Capital
- Search for a country by name
- Filter by region: Africa, Americas, Asia, Europe, Oceania
- Detail view: flag, Native Name, Population, Region, Sub Region, Capital, Top Level Domain, Currencies, Languages, and Border Countries as buttons that open the neighbour's details
- Dark mode switch in the header ("Where in the world?")

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML (`index.html`, 75 lines) |
| Styling | CSS (`css/style.css`, 547 lines) |
| JavaScript | Vanilla JS (`js/main.js`, 220 lines) - 4 API fetches, no framework |
| Icons | Font Awesome 5.12.1 via cdnjs (with SRI) |
| Fonts | Google Fonts - Nunito Sans 300;600;800 (via CSS `@import`) |
| Data | REST Countries API v2 (`restcountries.eu/rest/v2/...`) |

## Getting started

No build step - open `index.html` in a browser, or serve the folder with any static server:

```bash
git clone https://github.com/MuhammadGamalHamam/RestCountriesApp.git
cd RestCountriesApp
```

## Project structure

```
index.html      # Header, search, region filter, countries box, details modal
css/style.css   # All styles (547 lines, Nunito Sans)
js/main.js      # API calls, cards, search, filter, details, theme (220 lines)
img/            # angle-down-solid.svg
design/         # Frontend Mentor design files
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
