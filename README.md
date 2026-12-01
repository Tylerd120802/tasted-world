# Tasted World

A spinnable globe of the restaurants I've eaten at, mapped by where the food comes from.

## Updating the list

Everything shown on the site comes from `places.json`. Each place looks like this:

```json
{ "name": "Restaurant name", "origin": "Ethiopia", "status": "eaten",
  "city": "Chicago", "neighborhood": "Edgewater", "address": "1234 N Example St, Chicago, IL",
  "lat": 41.9905, "lng": -87.6603, "date": "2025-09-14", "notes": "What I ordered" }
```

- `name`, `origin` and `status` are required. `status` is `"eaten"` or `"want"`.
- `origin` can be a country ("Ethiopia"), a cuisine word ("Thai", "Korean") or a regional cuisine ("West African", "Levantine").
- `lat` and `lng` put the place on the Map view. Without them it still shows on the globe.
- `city`, `neighborhood`, `address`, `date` (YYYY-MM-DD) and `notes` are optional.

Map pins are coloured by the world region of the cuisine (filled for eaten, hollow for want to try). A regional cuisine takes the colour most of its countries share; add `"group"` to a region to pick one yourself (`africa`, `mena`, `europe`, `sca`, `eastasia`, `sea`, `latam`, `na`).

Add `#map` to the site link to open straight to the map.

Custom regions go in the `regions` array:

```json
{ "id": "hawaiian", "name": "Hawaiian", "aliases": ["Poke"], "countries": ["United States"] }
```

Using the `id` of a built-in region (such as `levantine`) replaces that region's country list.

Commit and push to `main`. GitHub Pages rebuilds the site in about a minute.

## Previewing locally

```
python -m http.server 8765
```

Then open http://localhost:8765. Opening `index.html` directly from disk won't load the map.
