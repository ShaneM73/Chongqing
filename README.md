# Chongqing in 3D · 山城重庆

A collection of explorable 3D scenes of **Chongqing**, the Mountain City. A 3D terrain map of the city is the home page; each attraction opens from a pin on the map and has a button back to it.

**▶ Launch: https://shanem73.github.io/Chongqing/**

English by default. Switch to Chinese with the **中文 / EN** button; the choice carries over between pages.

| Page | Path | What it is |
| --- | --- | --- |
| Chongqing in Relief | [`/`](https://shanem73.github.io/Chongqing/) | 3D terrain map of the city proper (主城九区) |
| Hongyadong by Night | [`/hongyadong/`](https://shanem73.github.io/Chongqing/hongyadong/) | Night scene of the Hongyadong stilt houses on the Jialing River |

## Chongqing in Relief (home page)

An interactive 3D map of Chongqing's nine core districts, about 77 × 116 km:

- real terrain from NASA SRTM 3″ elevation (tiles N29E106 + N30E106), with adjustable vertical exaggeration;
- the Yangtze, Jialing, Qu and Fu rivers, traced from the elevation data;
- district boundaries and a glowing outline of the nine core districts (DataV data, converted from GCJ-02 to WGS-84);
- colour schemes: ink & jade, hypsometric tint, Viridis and grayscale relief;
- optional satellite imagery: Sentinel-2 cloudless 2023 at about 45 m per pixel, with a 10 m image over the city centre;
- an always-visible 3D north arrow that turns with the view (click it to face north), place names, contour lines and an elevation readout under the cursor;
- a pin for Hongyadong that flies in and opens the night scene.

## Hongyadong by Night

An explorable night scene of Hongyadong (洪崖洞): stilt houses glowing gold above the Jialing River, the Qiansimen Bridge, cruise boats and the city skyline in the fog.

- The main building comes from a reference STL model (about 81k triangles), embedded compressed in the page. Its night look is generated in shaders: tile roofs, lit lattice windows, gold eave and ridge lines, and red lanterns.
- Procedural stilt houses line the riverfront on both sides.
- The river has live reflections and mist; the bridge has moving traffic and colour-shifting lights.
- Merged geometry, instancing and an automatic Smooth mode keep it running on ordinary laptops.

Settings are collected in `CONFIG` at the top of its script. Each object is its own component class (`HongyadongHero`, `QiansimenBridge`, `CruiseBoat`, `CitySkyline` and so on), and `HYD.components` in the browser console gives access to them.

## Controls

| Action | Mouse |
| --- | --- |
| Rotate | Left-drag |
| Zoom | Scroll |
| Pan | Right-drag |

## Adding an attraction

1. Put the new scene in its own folder, e.g. `ciqikou/index.html`, with a `← Chongqing map` link to `../`.
2. Add a pin for it on the map in `index.html` and link the pin to the folder.

## How it is built

Each page is a single HTML file. [Three.js](https://threejs.org/) r160 loads from a CDN; terrain, imagery and models are embedded in the pages.

## Data and credits

- Elevation: NASA Shuttle Radar Topography Mission (SRTM) 3″.
- Administrative boundaries: DataV (Alibaba Cloud), via [GeoMapData_CN](https://github.com/lyhmyd1211/GeoMapData_CN), converted from GCJ-02 to WGS-84.
- Satellite imagery: [Sentinel-2 cloudless – https://s2maps.eu](https://s2maps.eu) by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2023), licensed CC BY-NC-SA 4.0 (non-commercial use).
- Label positions are approximate.

## License

Code: MIT – see [LICENSE](LICENSE). The satellite imagery keeps its own CC BY-NC-SA 4.0 licence.
