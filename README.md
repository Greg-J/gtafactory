# GTA Factory: the free GTA VI map tiles

This is all of Leonida from straight above, at 25 cm per pixel, cut into tiles you can put on your own site. There's a satellite map, a topographic map and the height of everything. It's free, and the only thing we ask for is a link back to [gtafactory.com](https://gtafactory.com).

## Who we are

[GTA Factory](https://gtafactory.com) is a fan site for Grand Theft Auto VI. We built the things we wanted open on a second screen while playing:

- [ViceMap](https://gtafactory.com/gta6/map/), an interactive map where you can find places, tick them off and keep your own notes
- [The Garage](https://gtafactory.com/gta6/garage/), with 323 vehicles you can spin around, compare and track down
- [A walkthrough](https://gtafactory.com/gta6/walkthrough/) that starts with hints, so you choose when to see the spoilers
- [Mission Flow](https://gtafactory.com/gta6/mission-flow/), which shows what unlocks what and how to reach each ending
- [A forum](https://gtafactory.com/forum/), if you'd rather just talk about it

ViceMap needed a good satellite picture of the state, so we made our own. It's 41,238 pictures looking straight down, joined into one. Plenty of other people are building GTA VI maps, guides and tools too, and nobody should have to do that part twice. So here's a version for everyone else.

## What's in here

| Folder | What it is | Size |
| --- | --- | --- |
| `levels` | The satellite map | 5.2 GB |
| `topo` | The topographic map: contour lines, hill shading, water depth and place names | 1.9 GB |
| `height` | The height of every pixel, as data | 0.4 GB |

All three use the same grid, so tile 20/30 is the same place in each of them. The tiles are 1024 x 1024 lossless WebP. The satellite and topographic maps come in five zoom levels:

| Level | Size of one pixel | Columns x rows |
| --- | --- | --- |
| `0` | 25 cm | 54 x 74 |
| `1` | 50 cm | 27 x 37 |
| `2` | 1 m | 14 x 19 |
| `3` | 2 m | 7 x 10 |
| `4` | 4 m | 4 x 5 |

A tile's path is `levels/{level}/{column}/{row}.webp`, or `topo/levels/{level}/{column}/{row}.webp`. Columns count from the west and rows from the north, both starting at 0. Each map also has an `overview.webp`, the whole state in one picture at 8 m per pixel, and a `map.json` with these numbers in a form your code can read.

You don't have to take everything. The whole repo is about 7.5 GB, and level 0 is most of it. This gets you only the folders you name, here the satellite map at 1, 2 and 4 m per pixel:

```
git clone --depth 1 --filter=blob:none --sparse https://github.com/Greg-J/gtafactory.git
cd gtafactory
git sparse-checkout set levels/2 levels/3 levels/4
```

The topographic map has no roads on it. We draw those on top, and you can do the same with your own. Its heights and depths are in feet.

## Finding a place

The map uses the game's own coordinates in meters, with X going east and Y going north. The top left corner is X -10752, Y 10240. For any pixel, counted from that corner:

```
X = -10752 + pixels from the left * meters per pixel
Y =  10240 - pixels from the top  * meters per pixel
```

So if you already have positions from the game, they'll land in the right spot without any fitting.

## Reading the heights

The height tiles only exist at 25 cm per pixel, at `height/{column}/{row}.webp`. They use the Mapbox Terrain-RGB format, which a lot of map libraries can already read:

```
height in meters = -10000 + (red * 65536 + green * 256 + blue) * 0.1
```

Sea level is about 0. You get the top of whatever is there, so that's roofs and treetops as well as ground, and the surface of the water rather than the bottom. A few pixels have no height. Those are fully transparent.

## Putting it on a page

This is a complete page using [Leaflet](https://leafletjs.com). Save it next to the `levels` folder and open it through any web server. For the topographic map, put `topo/` in front of `levels` in the tile address.

```html
<!doctype html>
<meta charset="utf-8">
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<style>html, body, #map { height: 100%; margin: 0; background: #14222e }</style>
<div id="map"></div>
<script>
  // Game coordinates: [Y, X] in meters. Zoom 4 is 25 cm per pixel.
  const crs = L.extend({}, L.CRS.Simple, {
    transformation: new L.Transformation(0.25, 2688, -0.25, 2560)
  });
  const bounds = [[-8704, -10752], [10240, 3072]];
  const map = L.map('map', { crs, minZoom: -3, maxZoom: 4 });

  L.tileLayer('levels/{z}/{x}/{y}.webp', {
    tileSize: 1024, minZoom: -3, minNativeZoom: 0, maxZoom: 4, zoomReverse: true, bounds,
    attribution: 'Map: <a href="https://gtafactory.com">GTA Factory</a>'
  }).addTo(map);

  map.fitBounds(bounds);
</script>
```

Please host your own copy of the tiles instead of loading them from GitHub on every visit. GitHub limits that kind of traffic, and your map would stop loading for people.

## What you can do with it

Pretty much anything: websites, apps, mods, videos, wallpapers, prints, paid projects included. Cut it up, recolor it, draw all over it. You don't need to ask first.

There are two rules.

1. **Link back to [gtafactory.com](https://gtafactory.com)** somewhere people will see it. The corner of your map is perfect, and the example above already does it. For a video or an app, the description or credits are fine.
2. **Use the tiles from this repo, not the ones on our site.** The map on gtafactory.com has its own tile sets, and those aren't part of this. Please don't scrape them, download them, hotlink them or pull them out of the site some other way.

The full wording is in [LICENSE.md](LICENSE.md). It's short.

## Found something wrong?

Open an issue with the X and Y of the spot, and a screenshot if you have one. If you've built something with the tiles, we'd love to see that too.

---

GTA Factory is a fan project. We're not affiliated with Rockstar Games or Take-Two Interactive. Grand Theft Auto and everything you see in the map's world belong to them.
