# China border and territorial dispute incidents, 2010-2026

An interactive map of border and territorial-dispute incidents involving China, with a source list for every incident.

**Live map: https://avidbrandy.github.io/chinese_border_disputes/**

- Click a point to open a timeline (newest first) of the incidents recorded at that location.
- Search, filter by theater and by year range.
- Each source shows an Internet Archive link where a snapshot was found.
- Every incident carries a review note saying how it was checked. Many sources were readable only through search summaries; the notes say where details are unverified.

## Files

- `index.html`: the whole app (D3 and topojson-client are loaded from cdnjs).
- `incidents.json`: the incident data (id, date, theater, place, summary, sources, review notes).
- `land.json`: land outlines for the base map.
- `photos/`: location and event photos from Wikimedia Commons. Each caption names the author and licence and links to the file page. Reusing them means following those licences.

## Running locally

```
python3 -m http.server 8000
```

then open http://localhost:8000/. Opening `index.html` directly will not work because the page loads its data with `fetch`.
