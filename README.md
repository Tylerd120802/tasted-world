# Tasted World

A spinnable globe of the restaurants I've eaten at, mapped by where the food comes from.

## Updating the list

Everything shown on the site comes from `places.json`. Each place looks like this:

```json
{ "name": "Restaurant name", "origin": "Ethiopia", "status": "eaten", "city": "Chicago", "date": "2025-09-14", "notes": "What I ordered" }
```

- `name`, `origin` and `status` are required. `status` is `"eaten"` or `"want"`.
- `origin` can be a country ("Ethiopia"), a cuisine word ("Thai", "Korean") or a regional cuisine ("West African", "Levantine").
- `city`, `date` (YYYY-MM-DD) and `notes` are optional.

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
