# Chongqing in 3D · 山城重庆

A collection of explorable 3D scenes of **Chongqing**, the Mountain City. A 3D terrain map of the city is the home page. Four scenes open from it: downtown, Hongyadong, Kuixinglou and Liziba Station. Each has a button back to the map.

**▶ Launch: https://shanem73.github.io/Chongqing/**

English by default. Switch to Chinese with the **中文 / EN** button; the choice carries over between pages.

| Page | Path | What it is |
| --- | --- | --- |
| Chongqing in Relief | [`/`](https://shanem73.github.io/Chongqing/) | 3D terrain map of the city proper (主城九区) |
| Downtown in 3D | [`/downtown/`](https://shanem73.github.io/Chongqing/downtown/) | 24,000 buildings and the river bridges of the Yuzhong peninsula, by day or night |
| Hongyadong by Night | [`/hongyadong/`](https://shanem73.github.io/Chongqing/hongyadong/) | Night scene of the Hongyadong stilt houses on the Jialing River |
| Kuixinglou | [`/kuixinglou/`](https://shanem73.github.io/Chongqing/kuixinglou/) | The plaza on the 22nd floor, and the sky bridges over a 65.8 m drop |
| Liziba Station | [`/liziba/`](https://shanem73.github.io/Chongqing/liziba/) | The monorail that runs through a 19-storey apartment block |

## Chongqing in Relief (home page)

An interactive 3D map of Chongqing's nine core districts, about 77 × 116 km:

- real terrain from NASA SRTM 3″ elevation (tiles N29E106 + N30E106), with adjustable vertical exaggeration;
- the Yangtze, Jialing, Qu and Fu rivers, traced from the elevation data;
- district boundaries and a glowing outline of the nine core districts (DataV data, converted from GCJ-02 to WGS-84);
- colour schemes: ink & jade, hypsometric tint, Viridis and grayscale relief;
- optional satellite imagery: Sentinel-2 cloudless 2023 at about 45 m per pixel, with a 10 m image over the city centre;
- an always-visible 3D north arrow that turns with the view (click it to face north), place names, contour lines and an elevation readout under the cursor;
- an optional layer with downtown's ~24,300 buildings and its bridges standing on the terrain (heights use the same vertical exaggeration as the hills; set Relief to ×1 for true proportions);
- a pin for Hongyadong that flies in and opens the night scene, and links to Downtown in 3D, Kuixinglou and Liziba Station.

## Downtown in 3D

A 3D model of the Yuzhong peninsula, Jiangbeizui and the Nan'an riverfront, about 7 × 6 km:

- about 24,300 buildings from their real footprints, each raised to its estimated height (3D-GloBFP; CMAB heights where the two overlap), standing on SRTM terrain;
- the bridges from OpenStreetMap, with decks joined across the rivers and piers to the ground or water; the Qiansimen and Dongshuimen cable-stayed towers and the Chaotianmen and Caiyuanba arches are modelled on top;
- 10 m Sentinel-2 imagery as the ground, and a reflective river;
- day and night modes: lit windows, shopfronts, tower crowns, bridge lights and aviation lights at night;
- click a building to see its height, approximate floors, ground and roof elevation, and the source of the height;
- a 3D north arrow in the corner that turns with the view (click it to face north).

Building heights are model estimates (3D-GloBFP reports errors of about 2–15 m by region), and the 90 m terrain softens Chongqing's cliffs.

## Hongyadong by Night

An explorable night scene of Hongyadong (洪崖洞): stilt houses glowing gold above the Jialing River, the Qiansimen Bridge, cruise boats and the city skyline in the fog.

- The main building comes from a reference STL model (about 81k triangles), embedded compressed in the page. Its night look is generated in shaders: tile roofs, lit lattice windows, gold eave and ridge lines, and red lanterns.
- Procedural stilt houses line the riverfront on both sides.
- The river has live reflections and mist; the bridge has moving traffic and colour-shifting lights.
- Merged geometry, instancing and an automatic Smooth mode keep it running on ordinary laptops.

Settings are collected in `CONFIG` at the top of its script. Each object is its own component class (`HongyadongHero`, `QiansimenBridge`, `CruiseBoat`, `CitySkyline` and so on), and `HYD.components` in the browser console gives access to them.

## Kuixinglou

Kuixinglou (魁星楼), near Linjiangmen, is where Chongqing's terrain plays its best trick: the plaza feels like street level, but it is the roof of a 22-storey building. Two steel cable-stayed sky bridges, 23 m long and 4 m wide, cross from the plaza to the 22nd floor of the Gaosheng Chuangfu Centre, 65.8 m above Jiabin Road.

- **Walk the sky bridge**: a guided walk at eye level from the plaza, across the bridge, a look straight down, and then the view up from the street.
- Preset views: overview, plaza, on the bridge, from below.
- The plaza with a stylised Chinese tower, lamps and people for scale; the 22-storey well under the bridges with a height gauge marked floor by floor; Jiabin Road with moving traffic; the cliff down to the Jialing; and the Qiansimen Bridge.
- The surrounding buildings use real 3D-GloBFP footprints and heights. The sky bridges are placed from OpenStreetMap; the plaza, the tower and the well are modelled by hand from public descriptions, so their details are stylised.
- Day and night modes and a 3D north arrow.

## Liziba Station

Liziba (李子坝) is the station where monorail Line 2 runs straight through a 19-storey building: shops on floors 1–5, the station on floors 6–8 (concourse, equipment floor, platforms) and homes on floors 9–19. The platforms are 26 m above the street and the train passes through 132 m of building.

- **Ride the train**: a cab view from the Fotuguan side, along the cliff, into the building, a stop at the platform and out the other end toward Niujiaotuo.
- Two 6-car trains run in both directions and stop at the station; preset views from the viewing deck, the platform and the portal.
- **X-ray**: fades the building to show the six separate columns that carry the track. The track structure stands 20 cm clear of the building's own frame, which is why the homes above do not shake.
- The viewing deck across Liziba Main Street with its crowd, street traffic, the Jiabin Road viaduct and the Jialing below.
- The monorail alignment and Jiabin Road come from OpenStreetMap, the surrounding buildings from 3D-GloBFP and the slope from SRTM. The station building, trains and deck are modelled by hand from published figures, so their details are stylised.
- The scene is turned so the track runs left to right; the north arrow still points to true north.

## Controls

| Action | Mouse |
| --- | --- |
| Rotate | Left-drag |
| Zoom | Scroll |
| Pan | Right-drag |

## Adding an attraction

1. Put the new scene in its own folder, e.g. `ciqikou/index.html`, with a `← Chongqing map` link to `../` (see `hongyadong/`, `downtown/`, `kuixinglou/` and `liziba/`).
2. Add a link label for it on the map in `index.html` (the `LABELS` list) and a button in the control panel, both pointing to the folder.
3. Add it to the table at the top of this README and to the map's intro text.

## How it is built

Each page is a single HTML file. [Three.js](https://threejs.org/) r160 loads from a CDN; terrain, imagery and models are embedded in the pages.

## Data and credits

- Elevation: NASA Shuttle Radar Topography Mission (SRTM) 3″.
- Buildings: [3D-GloBFP](https://doi.org/10.5194/essd-16-5357-2024) (Che et al., 2024; CC BY 4.0) and [CMAB](https://doi.org/10.1038/s41597-025-04730-5) (Zhang, Zhao & Long, 2025).
- Bridges: © OpenStreetMap contributors, ODbL.
- Administrative boundaries: DataV (Alibaba Cloud), via [GeoMapData_CN](https://github.com/lyhmyd1211/GeoMapData_CN), converted from GCJ-02 to WGS-84.
- Satellite imagery: [Sentinel-2 cloudless – https://s2maps.eu](https://s2maps.eu) by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2023), licensed CC BY-NC-SA 4.0 (non-commercial use).
- Label positions are approximate.

## License

Code: MIT – see [LICENSE](LICENSE). The satellite imagery keeps its own CC BY-NC-SA 4.0 licence.
