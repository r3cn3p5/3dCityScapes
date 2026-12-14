# 🗺️ 3D CityScapes

Turn any map location into a 3D-printable terrain disc. Pick a spot, choose a radius and physical disc size, and generate a watertight 3D model — terrain relief, buildings, rivers/water and roads — viewed straight down, then export an STL ready for your slicer.

**▶️ Live app:** https://r3cn3p5.github.io/3dCityScapes/

## Features
- **Terrain relief** from [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) (free, no key).
- **Buildings** from OpenStreetMap, extruded by real height / floor count and cropped to the disc.
- **Rivers & water** carved as smooth recessed channels.
- **Roads** engraved as grooves, sized by road class.
- Adjustable real-world radius, physical disc diameter (mm), vertical exaggeration and base thickness.
- Live 3D preview (Three.js) and binary **STL export** — all client-side, no server.

## Usage
1. Search a place or click the map to set the centre (defaults to your location).
2. Set the capture radius and the printed disc diameter.
3. Toggle terrain / buildings / water / roads and pick a detail level.
4. **Generate 3D model**, orbit the preview, then **Export STL**.

Open `index.html` directly, or serve locally (`python3 -m http.server 8000`) to enable geolocation.

## Data & attribution
Elevation © AWS Terrain Tiles. Map data © OpenStreetMap contributors (via the Overpass API and Nominatim). Please use the public APIs responsibly.
