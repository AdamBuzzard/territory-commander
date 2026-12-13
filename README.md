# Territory Commander

**Live Demo:** [territory-commander-adam-buzzard.netlify.app](https://territory-commander-adam-buzzard.netlify.app)

A lightweight, self-serve B2B geospatial prospect and territory mapping web app built to replace manual spreadsheet tracking.

## Why I Built It
Field sales and local operations teams often track prospects across scattered spreadsheets, making it hard to see territory boundaries, cluster nearby stops, or filter accounts by vertical. Territory Commander puts prospect data, coverage areas, and basic pipeline actions into a single static web app with zero backend maintenance.

## Features
- **Interactive Geospatial Map:** Built with [Leaflet](https://leafletjs.com/) for fast pan/zoom across service towns and prospect locations.
- **Territory & Coverage View:** Displays regional town coverage chips, service boundaries, and franchise notes.
- **Account Filtering & Prospect Entry:** Filter accounts by town/vertical, inspect details in map popups, and add new prospects directly in the UI.
- **Static Deployment:** Single-page HTML/CSS/JS frontend deployed cleanly on Netlify (with offline Python/Node.js geocoding scripts used to prepare the underlying coordinates).

*(Note: The included demo dataset models a regional Western New York fiber/telecom territory as a working example.)*

## Author
Built by **Adam Buzzard** — [LinkedIn](https://www.linkedin.com/in/adambuzzard/) · [xlm.domains](https://xlm.domains)
