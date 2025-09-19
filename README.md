# Mauritania Sites Coverage with Leaflet 

This project is a **first Step** for the *Dynamic Network Traffic Mapping* Project.  
It visualizes the **coverage of telecom sites in Mauritania** using [Leaflet.js](https://leafletjs.com/) and site data provided as a CSV file.  

Instead of real shapefiles, the coverage area of each site is simulated as a **circle (disk)** around the site’s coordinates.  
This serves as the foundation for later steps (integration of shapefiles, traffic data, AI agents, and interactive filtering).  

---

## Features

- Upload a **CSV file of sites** (with latitude/longitude and metadata).  
- Display each site as a **circle with configurable radius** (default: 3000m).  
- Optionally color circles by a chosen numeric column (e.g., traffic percentage, volume).  
- Popups on each site with metadata (site name, ID, coordinates, radius, and custom value).  
- Download all loaded sites as **GeoJSON** for reuse in other tools.  
