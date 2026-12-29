# Pilina Kualoa

![Pilina Kualoa](assets/cover.svg)


Pin to Oʻahu — a Spilhaus world ocean map, rebuilt as crisp SVG.

Tap anywhere on the map to place a pin and see its country and the way to
Kualoa, Oʻahu: distance in miles, kilometers, and nautical miles, the heading
to take, and the shortest route over the globe drawn on the map. The path
leaves one edge of the square and re-enters at another, because the Spilhaus
projection keeps the whole ocean in one piece.

- Real Spilhaus projection (Adams World in a Square II, oblique), same math
  as the original [Pilina](https://github.com/sabertoothlyon/pilina)
- Vector coastlines from Natural Earth (world-atlas 50m), generated into SVG
  paths at build time — no raster map image, no runtime dependencies
- Ocean, continent, and country labels typed on top
- Four themes: Deep Ocean, Parchment, Lagoon, Midnight
- Country lookup data embedded (Natural Earth 110m), works offline
- Zoom, pan, and pinch, like the original

Live: https://sabertoothlyon.github.io/PilinaKualoa/
