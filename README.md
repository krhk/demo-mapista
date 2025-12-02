# Mapista | KHK

Interactive map of castles in Czech Republic.

**Live demo:** https://krhk.github.io/demo-mapista/

## Opendata

This app uses opendata from [datakhk.cz](https://datakhk.cz):

- **Hrady (Castles)** - GeoJSON data via [ArcGIS Feature Service](https://services6.arcgis.com/ogJAiK65nXL1mXAW/arcgis/rest/services/Hrady/FeatureServer/0/query?outFields=*&where=1%3D1&f=geojson)

## Development

```bash
npm install
npm run dev
```

Opens at http://localhost:3000

## Deployment

The app is automatically deployed to GitHub Pages on push to `master` branch.

To generate static files locally:

```bash
npm run generate
```
