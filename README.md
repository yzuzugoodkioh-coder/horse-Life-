# Horse Life Community Guide

An unofficial community guide for Horse Life on Roblox. The **Maps** page is a full-screen, touch-friendly viewer; map images and their point-of-interest data are maintained separately from the page code.

## Maps

The map list and marker data live in `data/maps.json`. Add the image files at the paths configured there:

- `assets/maps/map1.png`
- `assets/maps/map2.png`
- `assets/maps/map3.png`

Each map can have a `pins` list. Pin coordinates use percentages relative to the image, with `(0, 0)` at its top-left corner:

```json
{
  "name": "Daily chest",
  "description": "A short note about this location.",
  "x": 42.5,
  "y": 61.2,
  "icon": "C"
}
```

Each map is displayed at its original aspect ratio on a transparent canvas three times the image's width and height, leaving room around the image to pan without enlarging or cropping it. Visitors can drag or swipe to pan, pinch with two fingers to zoom in or out, scroll or tap the round buttons to zoom, and reset the view to fit the image. A quick pan continues briefly with inertia after release. These behaviors apply to all three maps. Until an image is added, the page shows the expected file path.

## Preview locally

Run a local web server from the repository root, then open its address in a browser. For example:

```sh
python3 -m http.server 8000
```

Opening `index.html` directly as a `file://` URL may prevent the browser from loading `data/maps.json`.

## Contributing

This is an unofficial fan-made project and is not affiliated with or endorsed by Roblox or the Horse Life developers. Please verify guide information and respect the rights of image creators before contributing.
