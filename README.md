# ResQGrid — React dashboard

A responsive disaster-response assessment dashboard built with React 18, Vite, React Leaflet, and Leaflet. All observation records and coordinates are fictional sample data.

## Requirements
- Node.js 18 or newer
- npm

## Setup and run
1. Unzip the project and open a terminal in the `ResQGrid_React` folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
4. Vite prints a local URL, usually `http://localhost:5173/`. Open that URL in your browser. If the port is occupied, use the URL Vite prints.

## Features
- Overview metrics and responsive layout
- OpenStreetMap with selectable fictional incident markers
- Observation details and Mark as reviewed interaction
- Search and priority filters
- CSV and JSON exports

## Important
**Demo data only.** This project does not perform live satellite analysis and does not provide verified emergency information. Coordinates are synthetic and must not be used for emergency decisions. OpenStreetMap tiles require an internet connection; map tiles are © OpenStreetMap contributors.
